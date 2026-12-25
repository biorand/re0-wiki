# Bot Channel

The loader provides an opt-in named-pipe automation channel (`\\.\pipe\re0-enhanced-bot`) implemented in `src/loader/src/enhanced/bot.cpp` and `src/loader/src/enhanced/bot_format.h` with a typed .NET client in `tools/bot/Channel/` (`BioRand.RE0.BotChannel`) and PowerShell helpers in `tools/Re0Harness.psm1` (#95, Step 3 of [Room Data and Bot Plan](Room-Data-and-Bot-Plan.md)).

## Security Gating (`enhanced-debug.ini`)

Everything in the bot channel is strictly **off by default**:

- `<game>\enhanced-debug.ini` (or the file the `RE0_ENHANCED_DEBUG_INI` environment variable names) must explicitly contain `bot=1`. The loader never reads this file from a mod (`mods\`, see [Loader § Mods](Loader.md#mods)), so no seed or other mod can enable the channel. Accepted values: case-insensitive `1`, `true`, `yes`.
- When `bot=1`, the loader claims `\\.\pipe\re0-enhanced-bot` exclusively (`FILE_FLAG_FIRST_PIPE_INSTANCE`), rejects remote SMB clients (`PIPE_REJECT_REMOTE_CLIENTS`), and applies an explicit `SECURITY_ATTRIBUTES` DACL granting access only to the current process token user's SID (`D:P(A;;GA;;;<user SID>)`). If creating the restricted pipe or first instance fails, the server logs an error and refuses to start.
- When `enhanced-debug.ini` is missing or `bot=0`:
  - `InstallBotChannel()` is never called.
  - `\\.\pipe\re0-enhanced-bot` is never created.
  - No extra runtime hooks (`0x610C99` room transition entry capture, `0xCE4600` `sGameKeyboard::move`, DirectInput `Acquire`/`Poll`) or background keep-alive writes (`sApp+0x20`) are installed.
  - Normal loader features and the `F5` [Debug Menu](Debug-Menu.md) continue working unchanged.
- `ModBuilder` (`AddFile`, `BuildFiles`, `ModBuilder.IsDebugIni`) refuses any file named `enhanced-debug.ini` (any folder, any case, trailing dots or spaces), so seed zips never carry it either.
- `bot_pipe=<name>` (co-op branches only; `staging` logs `unknown option 'bot_pipe'` and keeps the default) (1–63 characters from `A-Z a-z 0-9 . _ -`) changes the pipe name from `re0-enhanced-bot` to `\\.\pipe\<name>`, so several game instances on one PC each have a channel ([Workflow#two-instances-co-op](Workflow.md#two-instances-co-op)). An invalid name keeps the default. The harness reads it with `Use-Re0Instance`.
- Optional game-speed multiplier (`bot_speed=1` or floating-point `0.25`–`8.0`) also defaults to **off** (`1.0x`), and `SetSpeedMultiplier` requests are rejected unless `bot_speed` is enabled in `enhanced-debug.ini`.

## Wire Protocol (`RBOT` v1)

Every message on `\\.\pipe\re0-enhanced-bot` starts with a 16-byte `MessageHeader` followed immediately by `payloadSize` little-endian packed bytes (`#pragma pack(push, 1)` in `src/loader/src/enhanced/bot_format.h`, `[StructLayout(LayoutKind.Sequential, Pack = 1)]` in `tools/bot/Channel/BotProtocol.cs`):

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
| `2` | `GetSnapshot` | `0` or `8` bytes (`SnapshotRequest`) | `SnapshotReply` (3584 B) |
| `3` | `WaitNextFrame` | `8` bytes (`afterFrame`, `timeoutMs`) | `SnapshotReply` (3584 B) or `AckReply` (`Status.Timeout = 1`) |
| `4` | `SetInput` | `280` bytes (`InputCommand`) | `AckReply` (80 B) |
| `5` | `ClearInput` | `0` bytes | `AckReply` (80 B) |
| `6` | `DebugAction` | `48` bytes (`DebugAction`) | `AckReply` (80 B, includes queued `actionId`) |
| `0x8001` | `AckReply` | `80` bytes (`Ack`) | — |
| `0x8002` | `SnapshotReply` | `3584` bytes (`Snapshot`; `3564` from loaders before [#171](https://github.com/biorand/re0/issues/171)) | — |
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
| `TitleInfo` | `20` | `screen` (`0`), `state` (`4`), `cursor` (`8`), `difficulty` (`12`), `newGameResult` (`16`, u8), `reserved[3]`. See [Title Screen, NewGame and SkipMovie](#title-screen-newgame-and-skipmovie-171) |
| `BagExtra` | `20` | An 8-slot bag's rest ([Inventory Size](Inventory-Size.md)): `slotCount` (`0`, 6 or 8: the game's bag size), `slots[2]` (`4`: slot indices 8 and 9, empty with 6 slots) |
| `Snapshot` | `3584` | Full frame snapshot: scalar header (`0..79`), `sceneCode[8]` (`80`), `units[2]` (`88`), `bags[2]` (`200`), `ui` (`336`), `flagWords[71]` (`400`, `0x11C` bytes = 2,272 flags), `charas[48]` (`684`), `pickups[32]` (`2412`), `title` (`3564`), `bagExtras[2]` (`3584`: Rebecca's, Billy's; 3624 bytes with them, from the `inventory-size-poc` branch) |

Snapshot fields are only appended; the protocol version stays `1`. Clients accept any `SnapshotReply` of at least 3564 bytes: a shorter (older) payload reads as zeros past its end (the C# client zero-pads; the PowerShell harness sets `Title.Present = $false`), a longer one is read up to the size the client knows.

## Snapshot Capture & Phases

Snapshots are captured under POD-only SEH guards (`enhanced::Guarded` in `src/loader/src/enhanced/guard.h`: `__try / __except` under MSVC, a hand-registered x86 SEH frame under MinGW; see [Loader § Building](Loader.md#building)) from **both**:

1. `cRoomPhaseMain::update` (`0xCE6BAC` / `0x608AD0`): drains room-playable queued debug setup actions, refreshes invincibility, and publishes the room snapshot.
2. `sGameTool::move` (`0xCB4CB4 + 0x24 = 0xCB4CD8`, called late every frame at `0x67CF09`): runs across **every** game area and phase (startup, logos, title, menus, doors, loading, events, movies, pause, game over). When `cRoomPhaseMain` did not already publish in the current frame, `BotOnLateFrame()` advances `frameNumber` and wakes any `WaitNextFrame` caller; when `cRoomPhaseMain` already ran, `BotOnLateFrame()` refreshes UI/phase fields without double-incrementing `frameNumber`.

### Reliability of the UI fields (measured, Jan 28 2025 exe)

Measured live by Bot v0's frame traces ([#96](https://github.com/biorand/re0/issues/96), [Bot](Bot.md)):

* **Not usable to detect a message:** the in-game message fields read from `cGUIMessage` (`uiMsg + 0x278..0x2AC`, `msgObj + 0x184/0x188`) read the same with or without a message on screen: `messageVisible = 1`, `requestChoice = 1` (except a live yes/no choice, below), `choiceType = -1` or `0`, and `messageGroup` reads like a float (`0x41000000`, `0x40000000`, `0x3F2AAAAB`). `messagePhase` is `7` in normal play. Bot v0 tells a message by the snapshot flags (a paused room loop, [Bot](Bot.md)) and control by whether a held turn key changes the yaw.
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

Pick **Control Type: Original** in Game Setup (`boot-new-game.ps1 -TankControls`, [#124](https://github.com/biorand/re0/pull/124)). The `NewGame` action ([below](#title-screen-newgame-and-skipmovie-171)) never shows Game Setup, so a pipe boot keeps whatever control type the profile already has; whether Game Setup's choice is kept in the profile across launches is not checked yet. The default, Alternate, moves relative to the camera. With Original, measured in game ([#96](https://github.com/biorand/re0/issues/96), see [Room Data Format](Room-Data-Format.md) § 8):

- **W** (`0x11`) walks along the facing `(sin yaw, cos yaw)`, **S** (`0x1F`) backs up, **A** (`0x1E`) turns left (yaw rises) and **D** (`0x20`) turns right, at 2.25° per frame. Walking reaches about 1.6 units per frame.
- **F** (`0x21`) is interact (doors, examine) and closes messages; it answers a Yes/No prompt with the default (Yes). **Esc** (`0x01`) skips movies and skippable events and closes menus; it does not close an in-game message. **Space** (`0x39`) is run: held with W it runs (4.443 units/frame against 1.567 walking), and S + Space from a standstill is the 180° quick turn (46 frames, a 4-frame tap is enough; not while running). **Shift** is aim; **Enter** confirms in menus. Measured with `bot measure`; see [Bot#movement-model](Bot.md#movement-model).
- The DirectInput arrow codes (`Up = 0xC8`, `Left = 0xCB`, `Right = 0xCD`, `Down = 0xD0`) did **not** move Rebecca: with the default bindings the arrow keys move the partner (see [Workflow](Workflow.md)). `BotDikKeys.Up/Left/Right/Down` are still the right codes for the menu cursor.
- On XInput gamepad (`InputFlags.Pad`), the D-pad is `BotXInputButtons.DPadUp / DPadDown / DPadLeft / DPadRight` (`0x0001..0x0008`), interact `A` (`0x1000`), cancel/run `B` (`0x2000`) / `X` (`0x4000`), `Start` (`0x0010`) opens the pause menu (measured, unfocused). `Back` (`0x0020`) is the debug menu's button and doesn't reach the game while the menu is installed; with `menu=0` it did nothing in play ([Debug Menu#controller](Debug-Menu.md#controller)). The other buttons' game actions are not measured. To use the pad, first send a neutral `Send-Re0Input -UsePad -TtlFrames 90` so the game attaches it.
- Positions in the snapshot and in `Teleport` are stage coordinates (room-local `pos + translation`), and `yaw` equals `data/rooms` `headingDeg` after a warp.

[Bot](Bot.md) (Bot v0, `tools/bot/Bot`) drives the game this way.

## Input-Only Gameplay vs Debug Test Setup

`tools/bot/Channel/` enforces the same boundary described in [Room Data and Bot Plan](Room-Data-and-Bot-Plan.md):

- **`IBotGameplayContext` / `BotGameplayClient`**: exposes `PingAsync`, `GetSnapshotAsync`, `WaitNextFrameAsync`, `SendInputAsync`, `ClearInputAsync`, and disposal only. Unit test `BotGameplayClient_HasNoStateChangingMethodExceptInput` verifies via reflection that no debug/state-mutation method can leak onto the gameplay API.
- **`BotDebugSetupClient`**: separate test-setup client for automated scenario fixtures (`WarpRoomAsync`, `TeleportAsync`, `GiveItemAsync`, `SetBagSlotAsync`, `EquipSlotAsync`, `ClearBagAsync`, `SetFlagAsync`, `SaveSlotAsync`, `LoadSlotAsync`, `SwitchCharacterAsync`, `SetHpAsync`, `SetInvincibleAsync`, `SetTeamModeAsync`, `SetSpeedMultiplierAsync`, `NewGameAsync`, `SkipMovieAsync`). Debug action kind **16 `OpenItemBox`** (no arguments) opens the item box screen in a seed with an item box, room playable ([Item Box Screen](Item-Box-Screen.md) § Testing; `Send-Re0DebugAction OpenItemBox`, `BotDebugSetupClient.OpenItemBoxAsync`). Debug action kind **15 `CoopTest`** (co-op test, also outside a room): `i0 = 1` drops the other player's story trigger replays for `i1` ms (0–60000), so this PC plays the next synced event directly (`Send-Re0DebugAction -Action CoopTest -I0 1 -I1 20000`). `i0 = 15` sets the door skip mode from the next door on, as `door_skip=` would (`i1`: 0 off, 1 always, 2 press, −1 back to the start-up mode; `Set-DoorSkip` in `tools/coop-test.ps1`). `i0 = 48` sends this game to the title screen, as Quit Game (`SyncGoToTitle`): the guest's Quit to title and rejoin on the same connection (`Quit-Rejoin` in `tools/coop-test.ps1`; [Co-op#restart-markers-a-session-made-anew-on-one-pc-on-the-same-connection-branch-t3coop-restart-markers](Co-op.md#restart-markers-a-session-made-anew-on-one-pc-on-the-same-connection-branch-t3coop-restart-markers)). `i0 = 61` starts (`i1 = 1`) or stops (`i1 = 0`) spectating the other player from code, as `coop::SpectateStart` / `SpectateStop` (`i2 = 1`: the label "Waiting for %s to reunite", else "Spectating"; `Spectate` in `tools/coop-test.ps1`; [Co-op#spectating-across-rooms-the-swaps-camera-a-swap-that-waits-the-changes-veil-branch-t3coop-a1-spectate-swap](Co-op.md#spectating-across-rooms-the-swaps-camera-a-swap-that-waits-the-changes-veil-branch-t3coop-a1-spectate-swap)). `i0 = 49` makes the host's record capture count as busy for `i1` ms (0–300000), as when its save manager is busy: it tests the retry of the guest's ask (since 16 Dec 2026, [Co-op#review-fixes-a-the-f5-test-rows-a-barrier-stuck-in-playing-a-direct-playback-after-the-drop-the-asked-record-the-death-after-a-hand-back-the-join-hold-and-a-late-leave-branch-t3coop-review-fixes-a](Co-op.md#review-fixes-a-the-f5-test-rows-a-barrier-stuck-in-playing-a-direct-playback-after-the-drop-the-asked-record-the-death-after-a-hand-back-the-join-hold-and-a-late-leave-branch-t3coop-review-fixes-a)).
  - **Teleport caveat**: `Teleport` writes raw world `(x, y, z)` coordinates directly to `cUnit + 0x40` with no collision or floor-height snapping; callers must pass a valid walkable floor position so the unit does not fall below room geometry.

### SaveSlot / LoadSlot (Jan 28 2025)

`SaveSlot N` (in a playable room) sets `sSaveManager+0x28` (savePoint) from the room and calls `0x00613CB0(slot, 0)`: `cSaveManager` op 3. Handler `0x00613080` writes slot N to the save file; on success `sSaveManager+0x24 = N`.

`LoadSlot N` ([#127](https://github.com/biorand/re0/pull/127)) does what the title's Load Game does:
1. `0x00613C40(slot)` (op 5, `ret 4`, one argument). Handler `0x00612E30` reads and validates the file, applies slot N and sets `sSaveManager+0x24 = N`.
2. Once the save manager is idle with result 0, and `sSaveManager+0x24 == N`, and the slot is not a clear save (record `+0x04 == 0x0C`): `0x0059D530(sGameState, record[+0x08] != 0)`.
3. `sGameState::setMode(1)` (`0x00A891F0`), then `sArea::changeArea(aInGameStart = 0x00DCBFE4)`. Mode 1 (`0x00405460`) applies the slot again and continues the game.

`LoadSlot` is accepted only on the title screen and one at a time; otherwise the channel replies `Rejected` (-4) with "LoadSlot is only allowed on the title screen" or "a LoadSlot is already in progress". Since #171 it is also refused with "a NewGame is queued" or "an area change is in progress" (a `NewGame` or an earlier `LoadSlot` already asked for `aInGameStart` and no snapshot has left the title yet; 10 s at most). The `Ok` ack means the load was queued. A failed read, a clear save, leaving the title, or the 15 s timeout logs one loader line and leaves the game on the title. Loading a never-used slot is untested.

Before #127, `LoadSlot` called `0x00613CC0` (op 4, a copy-save that overwrites slot N with slot `[+0x24]`) and mode 2 (New Game from a clear save), so it started a new game and could overwrite a save (#95).

## AudioTest and SaveGame (19, 20)

Since 15 Dec 2026 (`t3/enhanced-options-audio`). Kinds 17 and 18 stay with NewGame and SkipMovie (#171).

* **19 `AudioTest`**: answered on the pipe thread, the ack's message is the sound output's state. `i0 = 0` reports, `1` makes the output again on Windows' default device (as a device change would), `2` on XAudio2 device `i1` (0–63). Message: `on dev 0/1 rebinds 1 fail 0 src 1/1 cyc y`. See [Audio](Audio.md).
* **20 `SaveGame`**: the debug menu's Save game (save screen, no Ink Ribbon). Checked on the pipe thread first: `Rejected` with the reason as the message (`not in a game`, `game over`, `during a door or room change`, `during an event`, ...), else queued and run at the next playable frame (checked again there). See [Debug Menu#save-game-refusals](Debug-Menu.md#save-game-refusals).

## LoaderTest (21)

Since 16 Dec 2026 (`t3/enhanced-pause-death`), for the [Pause Menu](Pause-Menu.md) features. `i0`:

* **0** report, answered on the pipe thread: `slot 1 step 0 pause 1 gui 3 row 1/3 opt 0 mgr 0 phase 1` (the tracked last slot counted from 1, the reload's step, `sGamePause` state, `uGUIPause` state, the cursor's row / rows, Options open, the Options manager's state, the room phase).
* **1** starts the game over for the controlled player (`sGameOver::initGameOver(unit, 0)`, without the death's motion). Queued and run at a playable room frame; `Ok` means queued.
* **2** loads slot `i1` (0–19) from the title through the reload's path (op 5, then `aInGameStart` in mode 1, as Load Game). Refused later (log `death: test load of slot N refused: not on the title screen`) elsewhere.
* **3** forgets the tracked slot, as a new game would.

Note: `UiState.pauseOpen` is `sSubMenu` mode 9, which is the status screen's Options, not the pause menu; the pause menu is `*0xDCBEA8 +0x24 == 1`.

## DisplayTest (22)

Since 17 Dec 2026 (`t3/enhanced-c1-fullscreen`), for [Loader#full-screen-and-alt-1617-dec-2026](Loader.md#full-screen-and-alt-1617-dec-2026). Answered on the pipe thread; `Rejected` with `not installed` / `no window`. Nothing here takes the focus or makes real key presses: it posts the messages the window would get. `i0`:

* **0** the window: `fs1 borderless st94000000 0,0 3840x2160 cl3840x2160 t1` (`sRender::mFullScreen`, the device's mode: `windowed`, `borderless` or `exclusive`, the window's style, rect and client size in real pixels, Alt+Enter toggles applied).
* **1** posts Alt+Enter (`WM_SYSKEYDOWN VK_RETURN` with Alt, `WM_SYSCHAR`, `WM_SYSKEYUP`).
* **2** posts Alt alone (`WM_SYSKEYDOWN`/`WM_SYSKEYUP VK_MENU`).
* **3** posts `WM_SYSCOMMAND SC_KEYMENU` with key `i1` (0 = Alt alone, 32 = Alt+Space).
* **4** the Full screen mode setting: `i1` 0 Borderless, 1 Exclusive; saved to `[ENHANCED]` as the page does, and applied at once while full screen.
* **5** `mon 0,0 3840x2160 bb 1024x768 fit 480,0 2880x2160 menu0`: the borderless monitor rect, the back buffer, the picture's rect in the client area, and whether the window's thread is in menu mode (`GetGUIThreadInfo`, `GUI_INMENUMODE | GUI_SYSTEMMENUMODE | GUI_POPUPMENUMODE`).
* **6** the screen point `i1 = x | y << 16` through the game's (hooked) `ScreenToClient`: `stc 1920,1080 -> 1280,720` (the mouse in the back buffer's pixels). The game reads the cursor only while its window is active, so this checks the mapping without the focus.

Harness: `Act A DisplayTest -I0 0`; the keys `Alt`/`LAlt` were added to `Send-Re0Input`.
## Title Screen, NewGame and SkipMovie (#171)

[#171](https://github.com/biorand/re0/issues/171) lets a client boot to the first room without reading the screen: the snapshot reports the title screen state, `NewGame` starts a game from the title main menu, and `SkipMovie` skips the logos, the title movie and in-game movies. Everything below comes from static analysis of the Jan 28 2025 exe (decrypted SteamStub `.text`); none of it has been run in the game yet.

### Title GUI (uGUITitle)

The title area `aTitle` (vtable `0xCB5DA0`) builds its GUI in its init (vtable `+0x18` = `0x004082E0`): it allocates `0x370` bytes, calls the constructor `0x005EA530` (writes vtable `0x00CE2A08`) and stores the object at `aTitle+0x38`. `aTitle::move` (`0x004085C0`) reads it there. The loader finds `aTitle` on the area stack (`*0xE2D8C0`, count `+0x3824`, array `+0x382C`) by its vtable, then checks the GUI's vtable.

| Field | Offset | Evidence |
|---|---|---|
| state (`0..0x3A`) | `+0x27C` | uGUITitle vtable `+0x20` (`0x005EBAD0`) dispatches on it at `0x005EBB2B`: `jmp [eax*4+0x005EBD18]`. The constructor sets `4`, `6` if byte `0xDCC130 == 1`, `0x1F` if byte `0xDCC131 == 1`. |
| main menu cursor | `+0x288` | State `0x20` handler (`0x005ED690`) switches on it at `0x005ED8A0` through the table `0x005ED8FC`: **`0` Load Game → `0x23`, `1` New Game → `0x21`**, `2` Options → `0x26`, `3` Extras → `0x29`, `4` Exit → `0x2B` (corrected 15 Dec 2026: this row said 0 New Game, 1 Load Game; checked in game, Enter on cursor 0 goes to `0x23`). The value lags a key tap by several frames; writing `+0x288` and then pressing Enter is reliable. |
| difficulty cursor | `+0x2A0` | State `0x22` handler (`0x005EC810`) reads it at `0x005EC9BA`: `0` Easy, `1` Normal, `2` Hard. |
| Start Game / Quit list | `+0x300` | State `0x07` handler (`0x005ECEC0`): `mov ecx,[edi+0x300]; call 0x0087D640` at `0x005ECF62`. `0x0087D640` returns `**(*(list+0xEC)+0x94)`, the selected item id. Up/Down toggle it between `0xF4245` and `0xF4246` (`0x005ECF73..0x005ECF84`). Confirm (`0x005ED00F`) goes on for `0xF4245` = **Start Game** and calls sMain quit `0x00759460` otherwise, so `0xF4246` = **Quit**. |

### Title states

`TitleInfo.screen` groups the states (`ClassifyTitleState` in `bot_format.h`):

| State | Screen | What happens |
|---|---|---|
| `0x00..0x05` | `Intro` (2) | `4` fades and plays sEventMovie `0x2C` (title movie); `5` waits for the movie (`0x005FC740`). |
| `0x06..0x07` | `PressStart` (3) | `6` fades in and goes to `7` by itself; `7` waits on Start Game / Quit (`cursor` 0 / 1). |
| `0x08..0x12` (not `0x0A`) | `Notice` (4) | Save notice: `0x0D` opens the dialog (`0x005A7730`), `0x0F` shows message `0x10`, `0x10` waits on a timer (`+0x2BC`) and on the save manager (`*0xDCF6F0`) before it takes OK, `0x12` goes to `0x1F` or `0x13` (`+0x279`). |
| `0x13..0x1E` | `LoadDialog` (5) | Reading the save file: `0x13` starts op 6 (`0x00613BD0` → `0x00612A10`), `0x14` reads the result (`0x00613C10`): 0 → `0x19` (op 5, `0x00613C40`), 3 → `0x15`, else an error dialog and `0x1B`. `0x1A` shows "Load successful" (`0x005A77F0(0x12, 0xA, …)`) and goes to `0x1F`. The other states are the no-save-data and error dialogs. |
| `0x1F..0x20` | `MainMenu` (6) | `0x1F` opens the main menu and waits for the player to close "Load successful" (it lasts a single frame when the title is re-entered from a menu, with no dialog; an Enter there would confirm the menu item under the cursor); `0x20` takes input (`cursor` = `+0x288`). Cancel → `6`. |
| `0x21..0x22` | `Difficulty` (7) | `0x22` takes input (`cursor` = `+0x2A0`). Confirm writes the difficulty (below) and goes to `0x2E`; cancel → `0x1F`. |
| `0x23..0x25` | `LoadGame` (9) | `0x25` covers three cases: `setMode(1)` + `changeArea(0x00DCBFE4)`, `setMode(2)` + `changeArea(0x00DCBFE4)`, and `changeArea(0x00DCC024)` with no `setMode`. |
| `0x26..0x28` | `Options` (10) | |
| `0x29..0x2A`, `0x32..0x37` | `Extras` (11) | Four items → `0x32` / `0x34` / `0x36` / `0x38`. |
| `0x2B..0x2C` | `Exit` (12) | |
| `0x2E..0x31` | `GameSetup` (8) | `0x30` opens Game Setup (`0x005CC220`, uOptionManager `0x188` bytes, ctor `0x005CAFE0`); `0x31` waits: `0x005CB320` done, `0x005CB350` cancelled → `0x21`. |
| `0x38..0x3A` | `Starting` (13) | Extras start: fade, `+0x34 = 1`, setMode(0), `0x0059D530(1)`, changeArea, `0x3A` (`+0x278 = 0`). Probably Wesker Mode; not confirmed. |
| `0x0A`, `0x2D`, out of range | `Unknown` (1) | No writer found for `0x0A` / `0x2D`; their handlers go to `6` / `0x1F`. |

`screen = None` (0) with `state = -1` means no title GUI (another area). `cursor` is `-1` outside states `0x07`, `0x1F..0x20` and `0x21..0x22`. `difficulty` is `sGameState+0x34` in any area (`-1` without sGameState).

### NewGame (debug action kind 17)

`i0` = difficulty (`0` Easy, `1` Normal, `2` Hard), `i1` = flags (bit 0 = dry run; other bits → `InvalidRequest`). Accepted only when the last snapshot is in the title area at state `0x20` or `0x22`, i.e. after the save file was read: starting during `0x13..0x1E` could leave the save manager's slots unread. The game thread checks the title GUI, its state and sGameState again before acting, then does what the difficulty confirm and the Game Setup confirm do, without the menus:

1. `sGameState+0x34 = difficulty`. The difficulty confirm stores its cursor there at `0x005EC9ED` / `0x005ECA20` / `0x005ECA53` through `0x004024C0` (`*0xDCBE9C`) → `0x00404FE0` → `0x0059CEC0` (`+0x2C`) → `[+8]`; the enemy tables read it (switch at `0x004CA889`).
2. `0x0059D530(sGameState, 0)`: `void __thiscall(sGameState*, bool)`, `ret 4`, sets `sGameState+0x60 = arg != 0`. The Game Setup confirm calls it with 0 (`0x005ED203`), the Extras start with 1 (`0x005ED9CE`), Load Game with `record[+0x08] != 0`.
3. `sGameState::setMode(0)` (`0x00A891F0`: `mov [ecx+0x74],eax; ret 4`), as at `0x005ED22F`.
4. `sArea::changeArea(aInGameStart = 0x00DCBFE4)` (sArea vtable `+0x28`), as at `0x005ED241`.
5. `uGUITitle+0x27C = 0x3A`, after the area change, so a held Enter/Esc or a key press cannot move the title GUI on before the area change lands. The Extras start (`0x38..0x3A`, around `0x005ED9CE`) ends in the same state.

Game Setup itself only edits profile options (display, control type, subtitles); its confirm passes nothing else to the steps above.

What `NewGame` skips: the `0x2F` transition (so no fade-out and no `0x00661040` / sSound `0x0064A960` calls; the title music may carry into the opening) and Game Setup (so `-TankControls` cannot apply on this path).

State race: the pipe thread admits `NewGame` from the last published snapshot, which can be a frame old. If the title moved `0x20` → `0x21` before the game thread ran, the game thread refuses with "title is not at the main menu or difficulty menu" (`newGameResult` = `4`). `boot-new-game.ps1` waits for `0x20`/`0x22` and retries once.

`TitleInfo.newGameResult`: `1` Queued (on the ack), then `2` Started, `3` DryRunOk (dry run: checks only, nothing written) or `4` Failed (with a `bot: action #N NewGame ...` log line giving the reason). It keeps the last result until the next `NewGame`. The snapshot published just before the request can still hold the previous result; wait for a frame after the ack's `frameNumber + 1`.

`Rejected` (-4) messages: "not at the title main menu (area A, state S)", "a NewGame is already queued", "a LoadSlot is in progress", "an area change is in progress". The proof that the game's own new-game init ran is the loader's `itembox: new game, box emptied` log line.

### SkipMovie (debug action kind 18)

No arguments. The movie player update (`0x005FAB90`) skips only on a fresh skip input: keyboard trigger bits `[*0xE2E148+0x160] & 0x8050000`, a pad button (`sPad 0xE2D7C8`, `+0x1A0 & 8` / `+0xB70` mask) or a mouse button (`[*0xE2E16C+0x40] & 2`), and then asks canSkip (`0x005FB2D0`). There is no skip function to call, so `SkipMovie` taps **Esc** (DIK `0x01`) through the bot input for 4 polled frames, and releases it as soon as nothing is left to skip (so the rest of the tap cannot open the pause menu or reach the title menu).

Accepted (`CanSkipMovie` in `bot_format.h`) in the Logo area; in the title area only on the `Intro` screen; in game (aInGameStart / aGame) during movie phase `12` or an event sEventDemo marks skippable. Otherwise `Rejected` "nothing to skip (area A, phase P)", or "client input active" while a client's own input is held. The `Ok` ack means queued; the game thread checks again and logs `bot: action #N SkipMovie: Esc tapped` or the reason it did not.

Related movie objects: sEventMovie `*0xDCBEB0` (assert string `sEventMovie.cpp`; player at `+0x24`, done flag `player+0x11`, id `player+0x18`); cRoomPhaseMovie vtable `0x00CE6EA0` (DTI `0x00DD1794`, update `0x0060AB90`); cRoomPhaseOpening vtable `0x00CE6FF4` (enter `0x0060B440`, plays movie 1 and requests phases 0 and 12).

### Boot script

`tools/boot-new-game.ps1` merges `bot=1` into `enhanced-debug.ini`, launches, and drives the title from `Title.State` (`Get-Re0TitleBootStep` in the harness): SkipMovie on the logos and the title movie, Up if Quit is highlighted, Enter on Start Game, the save notice (`0x08..0x10`) and "Load successful" (`0x1F`, once per state), Wait while the file is read, and a stop with a message on any other dialog. At `0x20` / `0x22` it sends `NewGame -Difficulty`, retries on `Rejected`, waits for `Started`, then sends SkipMovie in movie phase 12 or a skippable event until the room has been playable and unpaused for 30 frames. It falls back to the screen-pixel path only when `dinput8.dll` is missing, the pipe does not open, or the snapshot has no TitleInfo. `-DryRun` stops at the main menu after a dry-run `NewGame`; `-Pixel` forces the old path. `tools/tests/BootNewGame.Tests.ps1` (Pester) runs the script against a fake title screen.

## PowerShell Harness (`tools/Re0Harness.psm1`)

Because the loader clears injected bot input as soon as the pipe client disconnects, keep a persistent session open with `Connect-Re0Bot` (reused by `Get-Re0Snapshot`, `Send-Re0Input`, and `Send-Re0DebugAction`), or pass `-HoldMs` to `Send-Re0Input`:

```powershell
Import-Module ./tools/Re0Harness.psm1
Set-Re0Debug -Bot                 # writes <game>\enhanced-debug.ini with bot=1
# ... launch RE0 with Start-Re0 ...
Connect-Re0Bot                    # keeps the pipe session open across commands
$snap = Get-Re0Snapshot           # immediate snapshot read
Send-Re0Input -Keys @('W') -TtlFrames 90
$next = Get-Re0Snapshot -AfterFrame $snap.FrameNumber -TimeoutMs 1000
Send-Re0Input -Clear
Send-Re0DebugAction -Action WarpRoom -I0 5 -I1 0
Send-Re0DebugAction -Action SetFlag -I0 48 -I1 1
Disconnect-Re0Bot                 # closes session and clears any active input
Clear-Re0Debug                    # removes enhanced-debug.ini when finished

# Or hold a single one-shot input without an explicit Connect-Re0Bot session:
Send-Re0Input -Keys @('W') -HoldMs 1500
```

Title and boot helpers (#171):

```powershell
Set-Re0DebugOption -Name bot -Value 1          # merge one key into enhanced-debug.ini (Set-Re0Debug rewrites it)
$s = Get-Re0Snapshot; $s.Title                  # Present, Screen, State, Cursor, Difficulty, NewGameResult
Format-Re0Snapshot $s                           # one line: area, phase, room, flags, title state, UI
Get-Re0TitleBootStep $s                         # SkipMovie / Enter / Up / Wait / NewGame / Fail, with a reason
Send-Re0DebugAction NewGame -I0 1 -I1 1 -NoThrow   # Normal, dry run; .Status -4 = Rejected
Send-Re0DebugAction SkipMovie -NoThrow
Wait-Re0Snapshot -Name 'a playable room' -Until { param($s) $s.SnapshotFlags -band 0x10 } -TimeoutSec 60
```

`Wait-Re0Snapshot` throws on timeout with the last snapshot line and the last 8 loader log lines.
