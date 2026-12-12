# Bot Channel

The loader provides an opt-in named-pipe automation channel (`\\.\pipe\biorand-re0-bot`) implemented in `src/loader/src/bot.cpp` and `src/loader/src/bot_format.h` with a typed .NET client in `tools/bot/Channel/` (`BioRand.RE0.BotChannel`) and PowerShell helpers in `tools/Re0Harness.psm1` (#95, Step 3 of [[Room Data and Bot Plan]]).

## Security Gating (`biorand-debug.ini`)

Everything in the bot channel is strictly **off by default**:

- `<game>\biorand-debug.ini` (or the file the `BIORAND_DEBUG_INI` environment variable names) must explicitly contain `bot=1`. The loader never reads this file from a mod (`mods\` or its cache, see [Loader § Mods](Loader#mods)), so no seed or other mod can enable the channel. Before [#109](https://github.com/biorand/re0/issues/109) the file was `<game>\biorand\debug.ini`. Accepted values: case-insensitive `1`, `true`, `yes`.
- When `bot=1`, the loader claims `\\.\pipe\biorand-re0-bot` exclusively (`FILE_FLAG_FIRST_PIPE_INSTANCE`), rejects remote SMB clients (`PIPE_REJECT_REMOTE_CLIENTS`), and applies an explicit `SECURITY_ATTRIBUTES` DACL granting access only to the current process token user's SID (`D:P(A;;GA;;;<user SID>)`). If creating the restricted pipe or first instance fails, the server logs an error and refuses to start.
- When `biorand-debug.ini` is missing or `bot=0`:
  - `InstallBotChannel()` is never called.
  - `\\.\pipe\biorand-re0-bot` is never created.
  - No extra runtime hooks (`0x610C99` room transition entry capture, `0xCE4600` `sGameKeyboard::move`, DirectInput `Acquire`/`Poll`) or background keep-alive writes (`sApp+0x20`) are installed.
  - Normal loader features and the `F5` [[Debug Menu]] continue working unchanged.
- `ModBuilder` (`AddFile`, `BuildFiles`, `ModBuilder.IsDebugIni`) refuses any file named `biorand-debug.ini` (any folder, any case, trailing dots or spaces), so seed zips never carry it either.
- `bot_pipe=<name>` (1–63 characters from `A-Z a-z 0-9 . _ -`) changes the pipe name from `biorand-re0-bot` to `\\.\pipe\<name>`, so several game instances on one PC each have a channel ([[Workflow#two-instances-co-op]]). An invalid name keeps the default. The harness reads it with `Use-Re0Instance`.
- Optional game-speed multiplier (`bot_speed=1` or floating-point `0.25`–`8.0`) also defaults to **off** (`1.0x`), and `SetSpeedMultiplier` requests are rejected unless `bot_speed` is enabled in `biorand-debug.ini`.

## Wire Protocol (`RBOT` v1)

Every message on `\\.\pipe\biorand-re0-bot` starts with a 16-byte `MessageHeader` followed immediately by `payloadSize` little-endian packed bytes (`#pragma pack(push, 1)` in `src/loader/src/bot_format.h`, `[StructLayout(LayoutKind.Sequential, Pack = 1)]` in `tools/bot/Channel/BotProtocol.cs`):

| Offset | Type | Field | Notes |
|---|---|---|---|
| `0` | `u32` | `magic` | `0x544F4252` (`"RBOT"`) |
| `4` | `u16` | `version` | `1` |
| `6` | `u16` | `type` | Request or reply message type |
| `8` | `u32` | `seq` | Client sequence number (echoed if needed) |
| `12` | `u32` | `payloadSize` | Byte length of following payload |

### Message Types

| Value | Name | Payload | Reply |
|---|---|---|---|
| `1` | `Ping` | `0` bytes | `AckReply` (80 B) |
| `2` | `GetSnapshot` | `0` or `8` bytes (`SnapshotRequest`) | `SnapshotReply` (3564 B) |
| `3` | `WaitNextFrame` | `8` bytes (`afterFrame`, `timeoutMs`) | `SnapshotReply` (3564 B) or `AckReply` (`Status.Timeout = 1`) |
| `4` | `SetInput` | `280` bytes (`InputCommand`) | `AckReply` (80 B) |
| `5` | `ClearInput` | `0` bytes | `AckReply` (80 B) |
| `6` | `DebugAction` | `48` bytes (`DebugAction`) | `AckReply` (80 B, includes queued `actionId`) |
| `0x8001` | `AckReply` | `80` bytes (`Ack`) | — |
| `0x8002` | `SnapshotReply` | `3564` bytes (`Snapshot`) | — |
| `0x80FF` | `ErrorReply` | `80` bytes (`Ack` with `status < 0`) | — |

### Wire Struct Sizes & Snapshot Offsets

| Struct | Size (bytes) | Notes |
|---|---|---|
| `MessageHeader` | `16` | Framing header |
| `SnapshotRequest` | `8` | `afterFrame`, `timeoutMs` (default `1000`, max `30000`) |
| `Ack` | `80` | `status`, `frameNumber`, `actionId`, `reserved`, `message[64]` |
| `InputCommand` | `280` | `flags`, `ttlFrames`, `keys[256]`, XInput pad state |
| `DebugAction` | `48` | `kind`, `flags`, `i0..i3`, `f0..f3`, `reserved0..1` |
| `ItemSlot` | `8` | `itemId`, `count` |
| `BagState` | `68` | `ownerCharId`, `slots[6]`, `personalId`, `personalCount`, `equippedSlot`, `valid` |
| `PlayerUnit` | `56` | `present`, `controlled`, `poisoned`, `dying`, `charId`, `hp`, `maxHp`, `arrangeSlot`, `unitFlags`, `posX/Y/Z`, `yaw`, `roomId`, `cameraCut`, `statusMask` |
| `UiState` | `64` | Sub-menu mode, message/choice cursor & IDs, inventory/partner cursors, save state, file/map/pause/door/movie/event/skippable/dead/fade flags |
| `CharaUnit` | `36` | Live `sGameChara` slot (`slotIndex`, `valid`, `isPlayer`, `charId`/`arrangeType`, `state`, `hp`, `posX/Y/Z`, `yaw`, `flags`) |
| `PickupItem` | `36` | Active `sItemPut` slot (`slotIndex`, `valid`, `hasWorldPos`, `itemId`, `amount`, `roomId`, `cameraCut`, `putFlags`, `posX/Y/Z`) |
| `Snapshot` | `3564` | Full frame snapshot: scalar header (`0..79`), `sceneCode[8]` (`80`), `units[2]` (`88`), `bags[2]` (`200`), `ui` (`336`), `flagWords[71]` (`400`, `0x11C` bytes = 2,272 flags), `charas[48]` (`684`), `pickups[32]` (`2412`) |

## Snapshot Capture & Phases

Snapshots are captured under POD-only SEH guards (`biorand::Guarded` in `src/loader/src/guard.h`: `__try / __except` under MSVC, a hand-registered x86 SEH frame under MinGW; see [Loader § Building](Loader#building)) from **both**:

1. `cRoomPhaseMain::update` (`0xCE6BAC` / `0x608AD0`): drains room-playable queued debug setup actions, refreshes invincibility, and publishes the room snapshot.
2. `sGameTool::move` (`0xCB4CB4 + 0x24 = 0xCB4CD8`, called late every frame at `0x67CF09`): runs across **every** game area and phase (startup, logos, title, menus, doors, loading, events, movies, pause, game over). When `cRoomPhaseMain` did not already publish in the current frame, `BotOnLateFrame()` advances `frameNumber` and wakes any `WaitNextFrame` caller; when `cRoomPhaseMain` already ran, `BotOnLateFrame()` refreshes UI/phase fields without double-incrementing `frameNumber`.

### Reliability of the UI fields (measured, Jan 28 2025 exe)

Measured live by Bot v0's frame traces ([#96](https://github.com/biorand/re0/issues/96), [[Bot]]):

* **Not usable to detect a message:** the in-game message fields read from `cGUIMessage` (`uiMsg + 0x278..0x2AC`, `msgObj + 0x184/0x188`) read the same with or without a message on screen: `messageVisible = 1`, `requestChoice = 1` (except a live yes/no choice, below), `choiceType = -1` or `0`, and `messageGroup` reads like a float (`0x41000000`, `0x40000000`, `0x3F2AAAAB`). `messagePhase` is `7` in normal play. Bot v0 tells a message by the snapshot flags (a paused room loop, [[Bot]]) and control by whether a held turn key changes the yaw.
* **`messagePhase` while a plain message is up:** it does change. Live trace of "It is locked" at the sealed door `sh04/2`, seed 21249 ([#141](https://github.com/biorand/re0/issues/141); flags `0x10D` = paused room loop, `0x10B` = the room ran a frame):

  ```
  f15790 flags 0x10D  messagePhase 4  messageId 0  messageGroup 0x3F2AAAAB   page waits for a press
  (Interact)
  f15793 flags 0x10D  messagePhase 7  messageId 0                            message closing
  (Interact, during the close: reaches the room loop and presses the door again)
  f15796 flags 0x10B  messagePhase 0  messageId 1  messageGroup 0x40000000   new message, page types
  f15797 flags 0x10D  messagePhase 0  messageId 1
  ```

  So `0` while the page types, `4` while it waits, `7` for the frames it closes, then `7` in play again. A snapshot taken with the message left open read `messagePhase = 4`, `requestChoice = 1`, `choiceCount = 0`, `choiceType = 3`, `subMenuMode = 13`. This was one single-page message; a multi-page plain message has not been traced. Bot v0 presses F on a paused message only at `messagePhase` 2 or 4, and after 60 frames in any other phase. An earlier version of this section said `messagePhase` stays 7 with a message on screen; that was wrong for plain messages (corrected in the #124 review).
* **Messages inside an event:** `messagePhase` and `messageId` change the same way while an event shows text. Measured on the `ch04/2` examine event ("This door is decorated with a bust of Marcus"; `eventActive = 1`, `eventSkippable = 0`): `7` during the fade and close-up, `0` while a page types (`messageId = 1`), `2` while page 1 waits for a press (`messageId = 4`), `4` while the last page waits (`messageId = 0`), then `7` again for the fade out; about 40 frames later `eventActive = 0`. Confirm and Cancel both advance a page; this event needs two presses. `choiceCount` stays `0`, and `messageVisible` / `requestChoice` stay `1`. Bot v0 presses Interact in a non-skippable event only when `messagePhase` is 2 or 4 and the page is not a live choice (`requestChoice = 0` with `choiceCount > 0`; `choiceCount` keeps its value after a yes/no prompt closes, so it alone does not mark one) ([#124](https://github.com/biorand/re0/pull/124)).
* **Reliable:** `doorActive`, `RoomPlayable` and `RoomLoading` (they follow door transitions and warps), `movieActive` (set during the `tr0c` → `tr06` movie), the snapshot room/entry/position, and `eventActive` + `eventSkippable` during event rooms such as `0xB1` / `0xB2` in `tr08`. A standing scene that fires on arrival (for example after walking `tr01` → `tr00` in a new game) sets none of them; only the missing yaw response shows it.
* `snapshotFlags` bit `0x80` (`kSnapshotInputActive`) is set while bot input is held, as designed.

`Snapshot.entryIndex` is recorded by hooking the room transition call site at `0x00610C99` (`sRoomControl::changeRoom` calling `0x0061E2C0(sSceneInfo*, room, entry, flags)`), with `sDoorLoad+0x24` (`0x00DCBEB8`) as fallback.

## Unfocused Input Injection & Tank Controls

Resident Evil 0 HD normally pauses the engine when unfocused (`sApp+0x20 == 0 && sApp+0x2551 == 0` at `0x00755D94`), uses `DISCL_FOREGROUND` (`0x16`) DirectInput keyboard cooperative level (`0x00807691`), and skips DirectInput polling (`0x00807E10`) whenever `sApp+0x2551 == 0` (`0x00807A76`).

When `bot=1`:
- While a bot client is connected or an input TTL is active, `sApp+0x20` is set to `1` (restored on disconnect/unload) so frames continue ticking in the background. Note: `UpdateAppBackgroundKeepAlive` intentionally writes `sApp+0x20` on client connect/disconnect from the pipe thread (the sole off-thread write) because the main loop skips frames while backgrounded and unfocused.
- `sGameKeyboard::move` (`0xCE4600` -> `0x005F5CF0`) is hooked to temporarily set `sApp+0x2551 = 1` across keyboard polling while bot input is active. **DirectInput keyboard (`BotInputFlags.Keyboard`) is the primary recommended input path.**
- DirectInput device hooks wrap `Acquire` (`vtable+7`), `Poll` (`vtable+25`), `GetDeviceState` (`vtable+9`), and `GetDeviceData` (`vtable+10`), returning `S_OK` and writing bot key state even when unfocused (and emitting one-shot key-up transitions on deactivation/disconnect for any buffered `GetDeviceData` listeners).
- XInput hooks (`XInputGetState` ord `2`, `XInputSetState` ord `3`, `XInputGetCapabilities` ord `4`) + `sPad` slot 0 hotplug nudge (`0x00E2D7C8 + 0xB8C = -1024`) let virtual XInput controller `0` attach when `kInputPad` is sent even without a physical gamepad attached; when disconnected or cleared without a physical controller, controller `0` returns neutral/disconnected cleanly.
- **Anti-stick safety**: `ttlFrames` defaults to `4` (max `300`) and decrements once per late frame; reaching `0`, sending `ClearInput` / `kInputClear`, disconnecting the pipe, or unloading `dinput8.dll` immediately clears all injected keys and pad inputs.

### Tank Controls Configuration for Bots

Pick **Control Type: Original** in Game Setup (`boot-new-game.ps1 -TankControls`). The default, Alternate, moves relative to the camera. With Original, measured in game ([#96](https://github.com/biorand/re0/issues/96), see [[Room Data Format]] § 8):

- **W** (`0x11`) walks along the facing `(sin yaw, cos yaw)`, **S** (`0x1F`) backs up, **A** (`0x1E`) turns left (yaw rises) and **D** (`0x20`) turns right, at 2.25° per frame. Walking reaches about 1.6 units per frame.
- **F** (`0x21`) is interact (doors, examine) and closes messages; it answers a Yes/No prompt with the default (Yes). **Esc** (`0x01`) skips movies and skippable events and closes menus; it does not close an in-game message. **Space** (`0x39`) is run: held with W it runs (4.443 units/frame against 1.567 walking), and S + Space from a standstill is the 180° quick turn (46 frames, a 4-frame tap is enough; not while running). **Shift** is aim; **Enter** confirms in menus. Measured with `bot measure`; see [[Bot#movement-model]].
- The DirectInput arrow codes (`Up = 0xC8`, `Left = 0xCB`, `Right = 0xCD`, `Down = 0xD0`) did **not** move Rebecca: with the default bindings the arrow keys move the partner (see [[Workflow]]). `BotDikKeys.Up/Left/Right/Down` are still the right codes for the menu cursor.
- On XInput gamepad (`InputFlags.Pad`), the D-pad is `BotXInputButtons.DPadUp / DPadDown / DPadLeft / DPadRight` (`0x0001..0x0008`), interact `A` (`0x1000`), cancel/run `B` (`0x2000`) / `X` (`0x4000`), map/status `Y` (`0x8000`) / `Back` (`0x0020`). Not measured.
- Positions in the snapshot and in `Teleport` are stage coordinates (room-local `pos + translation`), and `yaw` equals `data/rooms` `headingDeg` after a warp.

[[Bot]] (Bot v0, `tools/bot/Bot`) drives the game this way.

## Input-Only Gameplay vs Debug Test Setup

`tools/bot/Channel/` enforces the same boundary described in [[Room Data and Bot Plan]]:

- **`IBotGameplayContext` / `BotGameplayClient`**: exposes `PingAsync`, `GetSnapshotAsync`, `WaitNextFrameAsync`, `SendInputAsync`, `ClearInputAsync`, and disposal only. Unit test `BotGameplayClient_HasNoStateChangingMethodExceptInput` verifies via reflection that no debug/state-mutation method can leak onto the gameplay API.
- **`BotDebugSetupClient`**: separate test-setup client for automated scenario fixtures (`WarpRoomAsync`, `TeleportAsync`, `GiveItemAsync`, `SetBagSlotAsync`, `EquipSlotAsync`, `ClearBagAsync`, `SetFlagAsync`, `SaveSlotAsync`, `LoadSlotAsync`, `SwitchCharacterAsync`, `SetHpAsync`, `SetInvincibleAsync`, `SetTeamModeAsync`, `SetSpeedMultiplierAsync`). Debug action kind **16 `OpenItemBox`** (no arguments) opens the item box screen in a seed with an item box, room playable ([[Item Box Screen]] § Testing; `Send-Re0DebugAction OpenItemBox`, `BotDebugSetupClient.OpenItemBoxAsync`). Debug action kind **15 `CoopTest`** (co-op test, also outside a room): `i0 = 1` drops the other player's story trigger replays for `i1` ms (0–60000), so this PC plays the next synced event directly (`Send-Re0DebugAction -Action CoopTest -I0 1 -I1 20000`).
  - **Teleport caveat**: `Teleport` writes raw world `(x, y, z)` coordinates directly to `cUnit + 0x40` with no collision or floor-height snapping; callers must pass a valid walkable floor position so the unit does not fall below room geometry.

### SaveSlot / LoadSlot (Jan 28 2025)

`SaveSlot N` (in a playable room) sets `sSaveManager+0x28` (savePoint) from the room and calls `0x00613CB0(slot, 0)`: `cSaveManager` op 3. Handler `0x00613080` writes slot N to the save file; on success `sSaveManager+0x24 = N`.

`LoadSlot N` ([#127](https://github.com/biorand/re0/pull/127)) does what the title's Load Game does:
1. `0x00613C40(slot)` (op 5, `ret 4`, one argument). Handler `0x00612E30` reads and validates the file, applies slot N and sets `sSaveManager+0x24 = N`.
2. Once the save manager is idle with result 0, and `sSaveManager+0x24 == N`, and the slot is not a clear save (record `+0x04 == 0x0C`): `0x0059D530(sGameState, record[+0x08] != 0)`.
3. `sGameState::setMode(1)` (`0x00A891F0`), then `sArea::changeArea(aInGameStart = 0x00DCBFE4)`. Mode 1 (`0x00405460`) applies the slot again and continues the game.

`LoadSlot` is accepted only on the title screen and one at a time; otherwise the channel replies `Rejected` (-4) with "LoadSlot is only allowed on the title screen" or "a LoadSlot is already in progress". The `Ok` ack means the load was queued. A failed read, a clear save, leaving the title, or the 15 s timeout logs one loader line and leaves the game on the title. Loading a never-used slot is untested.

Before #127, `LoadSlot` called `0x00613CC0` (op 4, a copy-save that overwrites slot N with slot `[+0x24]`) and mode 2 (New Game from a clear save), so it started a new game and could overwrite a save (#95).

## PowerShell Harness (`tools/Re0Harness.psm1`)

Because the loader clears injected bot input as soon as the pipe client disconnects, keep a persistent session open with `Connect-Re0Bot` (reused by `Get-Re0Snapshot`, `Send-Re0Input`, and `Send-Re0DebugAction`), or pass `-HoldMs` to `Send-Re0Input`:

```powershell
Import-Module ./tools/Re0Harness.psm1
Set-Re0Debug -Bot                 # writes <game>\biorand-debug.ini with bot=1
# ... launch RE0 with Start-Re0 ...
Connect-Re0Bot                    # keeps the pipe session open across commands
$snap = Get-Re0Snapshot           # immediate snapshot read
Send-Re0Input -Keys @('W') -TtlFrames 90
$next = Get-Re0Snapshot -AfterFrame $snap.FrameNumber -TimeoutMs 1000
Send-Re0Input -Clear
Send-Re0DebugAction -Action WarpRoom -I0 5 -I1 0
Send-Re0DebugAction -Action SetFlag -I0 48 -I1 1
Disconnect-Re0Bot                 # closes session and clears any active input
Clear-Re0Debug                    # removes biorand-debug.ini when finished

# Or hold a single one-shot input without an explicit Connect-Re0Bot session:
Send-Re0Input -Keys @('W') -HoldMs 1500
```
