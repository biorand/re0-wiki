# Co-op

Research into online co-op ([#139](https://github.com/biorand/re0/issues/139)): one PC plays Rebecca, the other plays Billy, and each player controls only their own character.

**Status: static analysis only.** Everything below comes from the Jan 28 2025 `re0hd.exe` (unpacked with Steamless 3.1.0.5, Ghidra 10.3 headless, plus capstone scripts). Nothing has been checked in game yet. Lines marked *(inferred)* are reasoning from the code, not something the code says directly.

## Summary

| Question | Answer from the exe |
|----------|---------------------|
| Can PC B have Billy as the controlled character? | Yes. Zapping (`sPlayer::swapPlayer`) only swaps the two `sPlayer` slots and the two characters' think objects. [Controlled character and partner](#controlled-character-and-partner) |
| How is the partner driven? | By a `cPlayerSubThink` (partner AI). The controlled character has a `cPlayerThink` (pad input). Each think reads one of the two input channels in `sGamePad`. [Input channels](#input-channels) |
| Are two rooms loaded at once? | Yes. `sSceneInfo` holds up to 4 scenes, and keeps the old room when the partner stays in it. [Two loaded rooms](#two-loaded-rooms) |
| Is the room the controlled player isn't in simulated? | Both characters are always updated. Every other character in a scene that isn't the current one is frozen (`uCharaBase` move returns early). So only one room's enemies run per PC. |
| Why does the inventory pause? | Room phases switch on "pause modes" in `sGameUnit`, which turn off unit move lines. The inventory turns on modes 7 and 8, which stop move line 9, the line of every character. [Pausing](#pausing-inventory-map-messages) |
| Can a save be taken and sent without the disk? | Yes. A save slot is filled by six per-system serialisers into a `0x1C850`-byte record in memory. [Snapshots](#snapshots-save-record) |
| Is the game deterministic enough for lockstep? | No. Variable frame time, one global RNG shared by game and engine code. [Determinism](#determinism) |
| Steam networking | `steam_api.dll` is an old SDK (`SteamClient014`, `SteamNetworking005`, `SteamMatchMaking009`). The exe already uses `ISteamMatchmaking`. [Steam](#steam) |

These findings support the design in #139: **host-authoritative state sync with one owner per room.** Each PC makes its own character the controlled one, and only the PC whose player is in a room runs that room's enemies.

## Controlled character and partner

`sPlayer` (`*0xDCBF3C`, vtable `0xCC98BC`, `prog\game\chara\player\sPlayer.cpp`) has `mCharPlayer[2]`: two 0x10-byte slots at `+0x20` and `+0x30`. Slot 0's unit (`+0x2C`) is the controlled character, slot 1's unit (`+0x3C`) is the partner. Getters: `0x4EC780` controlled, `0x96CD30` partner.

| Address | Name (ours) | What |
|---------|-------------|------|
| `0x4ECC30` | `sPlayer::swapPlayer(mode)` | `mode` 0 toggle, 1 Rebecca, 2 Billy (char id `< 5` is Rebecca). Calls `swapSlots` (`0x4EB980`), then `uPlayer::swapThink(partner, 1)` |
| `0x5177E0` | `uPlayer::swapThink(this, other, attach)` | Swaps the `unique_ptr<cPlayerThinkBase>` at **unit `+0x67B8`** between the two units. `0x4FC7A0` then swaps the think objects' state fields `+0x08..+0xA0` back, so only the think *type* moves. `0x4FB290` sets `think+0x04` (`mOwner`) |
| `0x533930` | `uPlayer::getThink` | Returns unit `+0x67B8` |
| `0x5697D0` | `CharChange2` (opcode `0x80`) | `swapPlayer(0)`. If the new controlled character is in another scene, it makes that scene current without reloading it (`0x61D7F0`, `0x61DBE0`), changes the area (`sArea` vtable `+0x28`), and updates the camera cut. This is the instant zap between rooms |
| `0x5696C0` | `CharChange` (opcode `0x7E`) | Requests room phase 9 (`Change`) |

Think classes (MT DTI):

| Class | DTI | vtable | Size | Parent |
|-------|-----|--------|------|--------|
| `cPlayerThink` | `0xDCEBAC` | `0xCCBBE8` | `0xD0` | `MtObject_Game<UNIT>` |
| `cPlayerSubThink` | `0xDCEB7C` | `0xCC99B8` | `0x1A0` | `cPlayerThink` |

Both assert `( mOwner ) && ( mOwner->getThink() == this )` (`prog\game\chara\player\think\cPlayerThink.cpp`).

For co-op *(inferred)*:
* On PC B, call `swapPlayer(2)` once a game starts or loads, so Billy is the controlled character with the `cPlayerThink`. This is the same code path as zapping.
* Turn off zapping and `CharChange2` while connected. Each player keeps their own character, and every story split needs a co-op version (see [[Billy and Rebecca Splits]]).
* The remote character on each PC needs a third kind of think: either a network puppet, or a `cPlayerThink` clone whose input getter (vtable `+0x50`) returns a network-fed input object.

## Input channels

`sGamePad` (`*0xE2D7C8`, DTI `0xDD11DC`, vtable `0xCE5950`, size `0xC68`, ctor `0x5FFC60`, `prog\game\pad\sGamePad.cpp`) builds two input channels:

| Offset | What |
|--------|------|
| `+0xBA0 u32[2]` | Control type per channel (`0..4`), set by `0x600AB0(channel, type)` |
| `+0xBA8`, `+0xBB0` | Control-scheme object per channel (`0x5FD0E0` channel 0, `0x5FD140` channel 1) |
| `+0xBB8` | Key config mode, set by `0x600C50(mode)` (0 default table `0xCE5468`, 1 custom at `+0xBD0`) |
| `+0xBBC`, `+0xBC4` | Key-binding map per channel (`0x5FE400`, `0x5FE430`) |
| `+0xC24`, `+0xC2C` | **Composed input per channel** (`0x5FE3E0(scheme, keymap)`) |
| `+0xC34` | Dummy input (vtable `0xCE58B8`), returned while input is off |

`0x600630` `sGamePad::getPlayerInput(channel)` returns `+0xC24 + channel*8`, or the dummy at `+0xC34` while `sMain` is paused (`+0x64` set and `+0x60` zero), `+0xC64`/`+0xC65` are both 0, or game-state flags bit 13 or `& 0x102` are set.

The think's vtable `+0x50` is the input getter: `cPlayerThink` → `0x4F9F10` = `getPlayerInput(0)`, `cPlayerSubThink` → `0x4F4BE0` = `getPlayerInput(1)`. So channel 1 is the partner's direct control (right stick, or the arrow keys on keyboard, see [[Bot Channel]]).

## Two loaded rooms

`sSceneInfo` (`*0xDCBF40`, vtable `0xCE83A4`, size `0x2DCB0`) holds `cScene* [4]` at `+0x2DC70`, plus a special scene inline at `+0x16E50` for ids above `0xAE`. The current scene is `+0x20`, and each unit's scene is at unit `+0xFF4` (`0x526490`).

| Address | Name (ours) | What |
|---------|-------------|------|
| `0x61E2C0` | `sSceneInfo::transition(room, entry, flags)` | When the controlled character leaves a room, `teardownScene` runs only if the partner is not in that scene. If they're in different rooms, the partner's scene stays loaded. Both units move when `(flags & 3) == 2`, or when `(flags & 3) == 1`, the partner is in the same scene and `0x5FB240` returns true (follow mode). With `(flags & 3) == 1` and `0x61E880` false it calls `setTeamMode(0)`. |
| `0x61DDE0` | `teardownScene` | Hides the scene's charas (`0x61D2C0`), removes them (`sGameChara 0x51F4B0`), deletes the scene |
| `0x61E0F0` | `getOrLoadScene` | Reuses a loaded scene for the same base room |
| `0x61DFF0` | `findSceneByRoom` | Searches the 4 slots |
| `0x61D7F0` | `setCurrentScene(scene)` | Old scene: unit attribute bit 2 off (`0x6534F0`, hidden) and vtable `+0xA0(0)`. New scene: the reverse. Sets `+0x20` |
| `0x61A2B0` | `getCurrentScene` | `+0x20` |
| `0x6534F0` | `uGameModel::setHideReason(bit, visible)` | `uGameModel+0xFC8` hide-reason mask. With no reasons left (bit 0 ignored) it sets `cUnit+0x0C` bit `0x4000` |

**Which characters update** (`0x526B30`, `uCharaBase` vtable `+0x20`, shared by players and enemies): unless the room phase is `0x11`, a chara that is **neither the controlled character nor the partner** returns without updating when game-state flags bit 14 is set and its scene's room (`+0x08`) is not the current scene's. Both players always update.

So a PC runs only one room's enemies, the room of its controlled character. The partner's room stays loaded with its enemies frozen. In co-op, PC A runs Rebecca's room and PC B runs Billy's. When both are in the same room, both PCs would run it, so one of them (the host) must own it and the other shows puppets.

## Pausing (inventory, map, messages)

The game doesn't stop the main loop for menus. `sGameUnit` (`*0xE2D434`, vtable `0xCF3BE0`) updates 32 move lines. `0x652BE0` (vtable `+0x24`) skips a line while its flag word (`+0x28 + line*0x18`) has bit `0x2` set.

`0x652CE0` `sGameUnit::setPauseMode(mode, on)` keeps a 14-bit mode mask at `+0x33D8D0`. For each enabled mode it ORs two 32-bit line masks from the table at `0xDB5EF0` (8 bytes per mode). The first mask sets bit `0x2` (no update), and the second clears bit `0x4` on each line. `0x652BC0` reads a mode.

| Mode | Lines without update (mask 1) | Mask 2 | Set by |
|------|---------------------------------|--------|--------|
| 0 | `0x1381BE00` | 0 | `0x60D492`, `0x6100AE` (room control) |
| 1 | `0x02003E00` | `0x02003E00` | `0x60824E` |
| 2 | `0x0000BE00` | 0 | `0x608272`, `0x608481`, `0x6086CD` |
| 3 | `0xBFFFFFFF` | 0 | `sGamePause` (`0x601610`, pause menu) |
| 4, 5 | `0x1180BE00` / 0 | 0 / `0x1180BE00` | `0x5AD562`, `0x60C8BD` |
| 6 | `0x9FEFFF7E` | 0 | `0x600F3C`, `0x601044`, `0x601147` |
| **7** | `0x0000BE00` | 0 | inventory, map, message and event phases, and inside `cRoomPhaseMain` update (`0x6090D6`..`0x6098B0`) |
| **8** | `0x13800000` | 0 | inventory, map and event phases, `cRoomPhaseMain` update |
| 9 | `0x1880BE80` | 0 | `0x60A9FA` |
| 10 | `0x1380BE00` | `0x07BBBE00` | movie phase (`0x60AB3A`) |
| 12 | `0x10800000` | 0 | message phase (with 7) |
| 13 | `0x60400000` | `0x60400100` | `0x625357` |

**Every chara is on move line 9**: `uCharaBase` vtable `+0xD8` is `0x8FB300` (`return 9`), not overridden by players, enemies or `uEnemy3bRebecca`. `sGameChara::create` (`0x51FA40`) adds the unit with `sUnit::add` (`0x726EC0`) on that line. Mode 7's mask includes line 9, so opening the inventory freezes every character.

Room phases (vtable slot `+0x1C` = update, `+0x18` = enter, `+0x10` = leave; `cRoomPhaseManager` vtable `0xCE6BDC`):

| Phase | vtable | Enter → pause modes | Update |
|-------|--------|---------------------|--------|
| `cRoomPhaseMain` | `0xCE6B90` | — | `0x608AD0` (sub-state switch, triggers, scripts) |
| `cRoomPhaseSubScreen` (inventory) | `0xCE726C` | `0x60BF20`: 7, 8 on; off at `0x60C5B4` | `0x60C030` |
| `cRoomPhaseMessage` | `0xCE6DA4` | `0x60A8A0`: 7, 12 | `0x60A910` (message + `0x61D5B0`) |
| `cRoomPhaseMap` | `0xCE6D30` | `0x60A530`: 7, 8 | `0x60A680` |
| `cRoomPhaseEvent` | `0xCE69A0` | | `0x607AE0` |
| `cRoomPhaseEventDemo` | `0xCE6A20` | | `0x6081C0` |
| `cRoomPhaseMovie` | `0xCE6EA0` | `0x60AB30`: 10 | `0x60AB90` |

For a non-pausing inventory *(inferred)*: skip the mode 7 and 8 calls in `cRoomPhaseSubScreen` enter and leave (`0x60BF30`, `0x60BF3F`, `0x60C5B4`, `0x60C5C3`). Characters, and so enemies and the remote player, keep moving. `cRoomPhaseMain`'s update still doesn't run while the inventory is open, so room triggers, scripts and phase changes (death, events) wait until it closes. The local player's think still reads channel 0, which the menu is also using, so the local character must be kept idle. Messages (modes 7 and 12) are the same case.

## Enemies (puppeting)

* Update: `uCharaBase` move (`0x526B30`) ends with a jump to vtable `+0xA4`, the per-type update. `uEnemyBase` `+0xA4` is `0x4CBFD0`. `uEnemy10` (zombie, `+0xA4` = `0x420F70`) runs the shared steps, then **the AI state routine** `table_0xD7AB60[unit+0x67A4]` (5 routines), then `+0x7C` (`0x5286C0` → `0x73E990`, probably the MT motion advance *(inferred)*), then model updates `+0x48`/`+0x4C`.
* So **one hook covers every chara**: the `+0xA4` dispatch at the end of `0x526B30`. For a puppet: apply the network position, rotation and motion, run `+0x7C`, `+0x48` and `+0x4C`, and skip the per-type update *(inferred)*.
* Motion setters *(inferred from player code)*: `0x521AC0(motion, ...)` and `0x521B00(layer, packedMotion, motionList, interpFrames, startFrame)` on `uCharaBase`. `0x509730` is the player's `setMotion`, which calls them.
* Enemy DTIs and sizes: `uEnemyBase` `0xDCE4A0` / vtable `0xCC3A60` / `0x6A10`. 37 `uEnemyXX` classes (`10`..`6b`, with `40`..`42` under `uLeechBase`), plus `uEnemy3bRebecca` (a `uPlayerBase`). The largest are `uEnemy3c` `0x141D0` and `uEnemy46` `0x90D0`.

## Snapshots (save record)

`cSaveManager` (`sSaveManager+0x20`; DTI `0xDD1B18`, size `0x474EC0`) holds 20 slot records of `0x1C850` bytes at `+0xC8`, and a file mirror of them at `+0x23A7C8`.

| Record offset | Serialiser (save / load) | What |
|---------------|--------------------------|------|
| `+0x04..+0x09` | — | save point and mode bytes |
| `+0x0C` | `0x59D4A0` / `0x59D400` | `sGameState` |
| `+0x38` | `0x59BA30` / `0x59B9A0` | `sFlag` |
| `+0x154` | `0x4115D0` / `0x4103E0` | `sArrange` (1000 nodes, room lists) |
| `+0x1C78C` | `0x4DDDD0` / `0x4DDCE0` | `sItem` (bags) |
| `+0x1C808` | `0x4ECBB0` / `0x4ECA20` | `sPlayer` |
| `+0x1C824` | `0x404340` / `0x403430` | `*0xDCBF38` (unknown system) |

* `0x6136D0(slot)` **captures** the game into the slot record. It first calls `0x61D460(1)` and `0x4124A0` (store the current room into `sArrange`), then the six serialisers, then copies the record to the file mirror. It doesn't touch the disk: writing happens later in `cSaveManager_opSave` (`0x613080`) through `0x8B3280`.
* `0x6127D0(slot)` **applies** a record from the file mirror. This is what `applySlot` (`0x613C90`) and the load op use.

For co-op *(inferred)*: the host calls `0x6136D0` on a spare slot and sends the record (~114 KB). The guest writes it into its file mirror and loads it the way the title screen does (`sGameState` mode 1). The same per-system serialisers can resend just one block when hashes differ, for example flags (`0x11C` bytes of bitset) or bags.

## Determinism

* **Frame time is variable.** `sMain_updateTiming` (`0x759C70`) sets `mDeltaTime` (`sMain+0x68`) to the elapsed time in target frames (fps `+0x38`), capped by `+0x70`. Think code scales by `DAT_00CB49DC / mFps`.
* **One global RNG**: xorshift128 `MtRandom::next` `0x684D90` on the state at **`0xE2CCB0`**, seeded once at startup by `0x684CF0` from `0x706B20` (call at `0x67AFD3`). 138 instructions load `0xE2CCB0`. About 80 calls pass it directly, and about 20 of those are in engine code at `0x700000+`, which sits next to effects, sound and render by address (not checked one by one). If render or effect code draws from the same RNG, two PCs that draw different things diverge.
* Plus the frozen-room rule and the single controlled character above.

Lockstep would need a fixed frame time, the RNG split or seeded per frame, both rooms ticking on both PCs, and triggers reworked for two controlled characters. State sync needs none of that.

## Built-in MT Framework network code

The exe contains MT Framework's network layer: `sNetwork` (DTI `0xE2D92C`, vtable `0xD1E7B8`, move `0x75AFE0`) and `sGameNetwork` (DTI `0xDD10C8`, vtable `0xCE5100`, size `0x3D0`, mode at `+0x3A8`), plus `nNetwork::{Session, SessionDriver, Match, Route, Transport, Protocol*, Connect, VoiceChat, nSharedMemory2::*}`, `cRemoteProcedureAsync` and `MtNetRanking`.

* `0x708D40` reads Steam lobby data (`ISteamMatchmaking` vtable `+0x44` `GetNumLobbyMembers`, `+0x4C` `GetLobbyData` with keys `SlotPublicMax/Open`, `SlotPrivateMax/Open`, `SearchKeyNum`, `SearchKey%d`, `BinarySize`, `+0x80` `GetLobbyMemberLimit`). `0x6826C0` calls `RequestLobbyData` (`+0x70`).
* There is **no P2P transport**: the exe doesn't import `SteamNetworking`, and its only `ws2_32` imports are `WSAStartup/Cleanup/CreateEvent/GetLastError` (no `socket`/`sendto`/`recvfrom`). *(inferred)* It looks like MT Framework library code that is linked in but has no transport in this game. Reusing it would mean writing the transport and finding its game-side users, so it isn't worth it.

## Steam

`steam_api.dll` next to the game: FileVersion `02.19.34.93`. Its interface strings are `SteamClient014`, `SteamUser017`, `SteamFriends014`, `SteamUtils007`, `SteamMatchMaking009`, `SteamMatchMakingServers002`, `SteamNetworking005`, `SteamGameServer012`. It has no `SteamNetworkingSockets`/`SteamNetworkingMessages`.

* The exe imports `SteamMatchmaking` (IAT `0xCB142C`), `SteamClient`, `SteamFriends`, `SteamUser`, `SteamUserStats`, `SteamUtils`, `SteamApps`, `SteamRemoteStorage` and the callback functions. The DLL also exports `SteamNetworking` (`ISteamNetworking005`: P2P with relay fallback, deprecated but still served by the client) and `SteamAPI_GetHSteamUser`/`GetHSteamPipe`.
* For `ISteamNetworkingMessages`, try `SteamClient()->GetISteamGenericInterface(user, pipe, "SteamNetworkingMessages002")`, since the client provides interfaces whatever the `steam_api.dll` version. **Not tested.** Fallback: `ISteamNetworking005`.

## Hook points for replication

| What | Address |
|------|---------|
| Flag writes | `sFlag::setFlag` `0x59BD50` |
| Bag changes | `Bag_addItem` `0x4DB4C0`, `Bag_equipSlot` `0x4DB2F0`, `item_get` opcode `0x5792B0`, `item_sub` `0x579520` |
| Floor items | `sItemPut::put` `0x4DE500`, `ItemPut` opcode `0x56F080` |
| HP | `uUnit::setLife` `0x529310`, `0x526880` |
| Chara update / puppet | `+0xA4` dispatch at the end of `0x526B30` |
| Room triggers | `evalRoomTriggers` `0x568270` |
| Cutscenes | `Demo_Start` `0x571890`, `PlayMovie` `0x56E180`, `PlayMovieOldBG` `0x575980`, `EventExec` `0x5714C0`, `AfterDemo` `0x5722D0` |
| Partner script ops | `CharChange` `0x5696C0`, `CharChange2` `0x5697D0`, `TraceOff` `0x569E80`, `TraceOn` `0x569F00`, `SubMove` `0x56AE20`, `SubDelete` `0x56FDD0`, `CharPoint` `0x56B020`, `SubPause` `0x5750F0`, `SubContinue` `0x575170` |
| Game over | `GameOver` opcode `0x56F180` |
| Doors | `door` `0x579010`, `sDoorLoad::request` `0x552AE0`, `sSceneInfo::transition` `0x61E2C0` |
| Save | capture `0x6136D0`, apply `0x6127D0` |
| Swap | `sPlayer::swapPlayer` `0x4ECC30` |

Script opcode table: `0xCD57D8`, 12-byte entries `{handler, argFormat*, name*}`.

## Open questions (need the game)

1. Is game-state flags bit 14 (the frozen-room check in `0x526B30`) set in a normal campaign? `0xA885B0` returns the flags.
2. After `swapPlayer(2)` at game start, do the camera, HUD and sub-screen follow Billy correctly?
3. With the mode 7 and 8 calls skipped, does the inventory work, and what happens if the player is hit while it's open?
4. Can a `cPlayerThink` be put on the partner with its input getter on a network-fed channel 1, and can it shoot?
5. Does a snapshot captured with `0x6136D0` and loaded on another PC reproduce the state, including the partner in another room?
6. Can `GetISteamGenericInterface` return `SteamNetworkingMessages002` with this `steam_api.dll`?
