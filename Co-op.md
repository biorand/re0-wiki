# Co-op

Research into online co-op ([#139](https://github.com/biorand/re0/issues/139)): one PC plays Rebecca, the other plays Billy, and each player controls only their own character.

**Status:** static analysis, plus the in-game checks in [In-game results](#in-game-results-jan-28-2025). Everything outside that section comes from the Jan 28 2025 `re0hd.exe` (unpacked with Steamless 3.1.0.5, Ghidra 10.3 headless, plus capstone scripts). Nothing has been checked in game yet. Lines marked *(inferred)* are reasoning from the code, not something the code says directly.

## Summary

| Question | Answer from the exe |
|----------|---------------------|
| Can PC B have Billy as the controlled character? | Yes. Zapping (`sPlayer::swapPlayer`) only swaps the two `sPlayer` slots and the two characters' think objects. [Controlled character and partner](#controlled-character-and-partner) |
| How is the partner driven? | By a `cPlayerSubThink` (partner AI). The controlled character has a `cPlayerThink` (pad input). Each think reads one of the two input channels in `sGamePad`. [Input channels](#input-channels) |
| Are two rooms loaded at once? | Yes. `sSceneInfo` holds up to 4 scenes, and keeps the old room when the partner stays in it. [Two loaded rooms](#two-loaded-rooms) |
| Is the room the controlled player isn't in simulated? | Both characters are always updated. Other characters in a scene that isn't the current one are frozen only while game-state flags bit 14 is set, and **in game bit 14 was never set** ([In-game results](#in-game-results-jan-28-2025)). |
| Why does the inventory pause? | Room phases switch on "pause modes" in `sGameUnit`, which turn off unit move lines. The inventory turns on modes 7 and 8, which stop move line 9, the line of every character. [Pausing](#pausing-inventory-map-messages). In game, turning 7 and 8 off on the inventory's enter gives a non-pausing inventory: enemies keep attacking and death still happens ([In-game results](#in-game-results-jan-28-2025)). |
| Can a save be taken and sent without the disk? | Yes. A save slot is filled by six per-system serialisers into a `0x1C850`-byte record in memory. [Snapshots](#snapshots-save-record) |
| Is the game deterministic enough for lockstep? | No. Variable frame time, one global RNG shared by game and engine code. [Determinism](#determinism) |
| How to puppet the partner? | Replace its per-type update (vtable `+0xA4`, `0xCCFDB4` / `0xCCF644`) with one that writes position, rotation and motion and runs only the motion and model steps. [Puppeting the player](#puppeting-the-player-static) |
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

For a non-pausing inventory *(inferred, corrected in game)*: ~~skip the mode 7 and 8 calls in `cRoomPhaseSubScreen` enter and leave (`0x60BF30`, `0x60BF3F`, `0x60C5B4`, `0x60C5C3`)~~. `cRoomPhaseMain` has already turned 7 and 8 on when it requests the inventory, so the enter calls must turn them **off**, and the leave calls stay as they are ([In-game results](#in-game-results-jan-28-2025), question 3). Characters, and so enemies and the remote player, keep moving. `cRoomPhaseMain`'s update still doesn't run while the inventory is open, so room triggers, scripts and the phase changes they make (events) wait until it closes. Death doesn't wait: in game it went from the open inventory straight to phase 14. The local player's think still reads channel 0, which the menu is also using, so the local character must be kept idle. Messages (modes 7 and 12) are the same case.

## Enemies (puppeting)

* Update: `uCharaBase` move (`0x526B30`) ends with a jump to vtable `+0xA4`, the per-type update. `uEnemyBase` `+0xA4` is `0x4CBFD0`. `uEnemy10` (zombie, `+0xA4` = `0x420F70`) runs the shared steps, then **the AI state routine** `table_0xD7AB60[unit+0x67A4]` (5 routines), then `+0x7C` (`0x5286C0` → `0x73E990`, probably the MT motion advance *(inferred)*), then model updates `+0x48`/`+0x4C`.
* So **one hook covers every chara**: the `+0xA4` dispatch at the end of `0x526B30`. For a puppet: apply the network position, rotation and motion, run `+0x7C`, `+0x48` and `+0x4C`, and skip the per-type update *(inferred)*.
* Motion setters *(inferred from player code)*: `0x521AC0(motion, ...)` and `0x521B00(layer, packedMotion, motionList, interpFrames, startFrame)` on `uCharaBase`. `0x509730` is the player's `setMotion`, which calls them.
* Enemy DTIs and sizes: `uEnemyBase` `0xDCE4A0` / vtable `0xCC3A60` / `0x6A10`. 37 `uEnemyXX` classes (`10`..`6b`, with `40`..`42` under `uLeechBase`), plus `uEnemy3bRebecca` (a `uPlayerBase`). The largest are `uEnemy3c` `0x141D0` and `uEnemy46` `0x90D0`.

## Puppeting the player (static)

How to make the partner character a network puppet and how to read the local character's state. **Static analysis only** of the Jan 28 2025 `re0hd.exe` (unpacked, Ghidra 12.2 + capstone). Nothing here has been run in game. *(inferred)* marks reasoning from the code. Names are ours. "Unit" means the `uPlayerBase` object (`uPlayerRebecca` DTI `0xDCF2B8` size `0x6AD0`, `uPlayerBilly` DTI `0xDCF194` size `0x6B10`). Calling conventions: `__thiscall` = `this` in `ecx`, callee pops the stack arguments (`ret N`).

### Recommendation

**Use a state puppet, not an input puppet.** Replace the remote unit's per-type update with a puppet update that writes position, rotation and motion, then runs only the motion and model steps. The game already has this code path: `uPlayerBase::update` (`0x513190`) begins with exactly this sequence when game-state flags bit 1 is set (motion advance, model updates, no think). Bit 1 is the global "player pause" of the script opcodes `PlayerPause` `0x9E` / `PlayerContinue` `0x9F`, `PlayerPause2` `0x11D` / `PlayerContinue2` `0x11E`, `EventPhaseIn` `0xA5` / `EventPhaseOut` `0xA6`, `Demo_Start`, `PlayMovie`, `OmakeStart`/`OmakeEnd` and `UpCutEffectLoad`. It applies to both players, so it can't be used per unit, but it shows the path runs safely during events.

| Step | Where |
|------|-------|
| Hook | Vtable slot `+0xA4` of the two playable vtables: **`0xCCFDB4`** (Rebecca, holds `0x513190`) and **`0xCCF644`** (Billy, holds `0x51B680`). Called once per frame per unit by the tail jump `jmp [eax+0xA4]` at **`0x526D4E`** in `uCharaBase::move` (`0x526B30`), `ecx` = unit. Wrapper: `if (unit == puppet) PuppetUpdate(unit); else original(unit);` |
| `PuppetUpdate(unit)` | 1. write `pos` (`+0x40`) and `quat` (`+0x50`), or call `setYaw` `0x71AC90`. 2. when the remote motion changed, or the frame drifted, call `setMotion` `0x509730` (below). 3. weapon changed: `setWeapon` `0x50D870`. 4. run the model steps in the order `0x513190` uses: `vtable[+0x7C]()` (motion advance; vanilla then subtracts the root delta `+0xED0` from `pos` unless byte `+0x6A70` is set, so write `pos` again here), `vtable[+0x48]()`, `vtable[+0x64](2)`, `0x71ACE0()` (matrix from pos and quat), `vtable[+0x4C]()`. 5. set byte `+0x6A50 = 1` (the update sets it to 0 at the start and 1 at the end). |
| Skipped | The think (`+0x67B8` `+0x14`, `+0x18`, `+0x40`), collision (`0x526DB0`), the camera and room checks, footsteps and the rest of `0x513190`. |
| Send from the local unit | `pos`, `quat` (or yaw), layer 0 motion (`+0x4A4` u16), frame (`+0x4EC`), weapon (`+0x6950`), aim direction (`+0x6954`), HP (`+0x1030`), status (`+0x68C4`), think state and sub state (`think+0x08`, `+0x0C`). Plus events for discrete actions (shot, damage taken, item use). |

Why not an input puppet *(inferred)*:
* The game isn't deterministic (variable `mDeltaTime`, shared RNG, see [Determinism](#determinism)), so input replay drifts and needs state correction anyway.
* In the default control type (Alternate) the move vector (input slot `+0x38`) is **camera-relative**: it is built from the local camera (`0x5FEAF0`, `0x5FD480`). The same stick input means a different world direction on the other PC.
* A puppet needs to stay out of the partner AI. The input path needs a `cPlayerThink` on the remote unit. That's only possible with `swapPlayer`, and the partner slot's code calls `cPlayerSubThink`-only functions on the partner think without virtual dispatch: `0x4F52C0` in the damage handler (`0x512570`), `0x4F4540` in `0x512080`, `0x4F5460` in the team toggle (`0x4EBD50`). All three write `think+0xE0` (`aiFlags`), past the end of a `0xD0`-byte `cPlayerThink`, so a different think type in the partner slot would corrupt the heap. Keep the partner think a `cPlayerSubThink` and skip it.
* What the state puppet doesn't give for free: the effects that the weapon think spawns itself (bullets and muzzle effects in `0x505900`, `0x5050C0`). The owning PC sends those as events.

### Player unit layout

C-style, offsets from the unit. Verified fields are the ones with a function address next to them.

```c
struct MotionLayer {           // 0x140 bytes, layer n at unit+0x4A0 + n*0x140; written by uModel::setMotion 0x73EC00
    /*+0x04*/ u16   motion;    // packed (bank << 8) | index, 0xFFFF = none. Layer 0: unit+0x4A4 (0x50E0A0 returns & 0xFF)
    /*+0x06*/ u16   state;     // set to 0x20002 / 0x102 by setMotion; bit 2 of byte +0x06 = motion ended (0x73E980) (inferred)
    /*+0x0C*/ u32   attr;      // attribute flags from setMotion (0x10, 0x20000 relative start, 0x30000, 0x40000)
    /*+0x10*/ float startFrame;
    /*+0x40*/ float interp;    // blend length (setMotion argument * 0.5)
    /*+0x44*/ float interpLeft;// layer 0: unit+0x4E4 (0x522A90); 0 = blend finished
    /*+0x4C*/ float frame;     // current frame. Layer 0: unit+0x4EC
    /*+0x50*/ float frame2;    // = start frame at setMotion (inferred: previous frame)
    /*+0x54*/ float lastFrame; // frame count - 1. Layer 0: unit+0x4F4
    /*+0x5C*/ float speed;     // layer 0: unit+0x4FC, rewritten every frame by 0x4146B0
    /*+0x60*/ float blend;     // 0 or 1 at setMotion
};

struct uPlayerBase {           // Jan 28 2025; Rebecca vtable 0xCCFD10, Billy 0xCCF5A0
    /*+0x000*/ void*   vtable;
    /*+0x00C*/ u32     unitFlags;     // 0x4000 = drawn (set by setHideReason 0x6534F0 when no hide reason is left)
    /*+0x01C*/ float   timeScale;     // multiplies (1 / mFps) in every per-frame step (inferred)
    /*+0x038*/ u32     rotOrder;      // euler order for 0x719CC0 (low 16 bits)
    /*+0x040*/ float   pos[4];        // stage coordinates
    /*+0x050*/ float   quat[4];       // x y z w; yaw = 2*atan2(qy, qw); setYaw 0x71AC90 (float, ret 4)
    /*+0x070*/ float   local[4][4];   // from quat + pos, rebuilt by 0x71ACE0
    /*+0x0B0*/ float   world[4][4];   // row +0xD0 = forward, row +0xE0 = translation
    /*+0x494*/ u32     layerCount;
    /*+0x4A0*/ MotionLayer layer[...];// see above
    /*+0xED0*/ float   rootDelta[3];  // root-motion move of the frame, subtracted from pos (inferred)
    /*+0xEF4*/ void*   motionBank[16];// rMotionList*, index = bits 8..11 of a packed motion
    /*+0xFF0*/ i32     arrangeSlot;
    /*+0xFF4*/ cScene* scene;         // get 0x526490, raw set 0x5294E0, vtable +0xD4 0x5175F0 (also re-parents attached units)
    /*+0xFF8*/ cMotionCtrl motCtrl;   // this of 0x4144D0 / 0x4147B0 / 0x4148C0 (+0x04 owner model, +0x0C speed)
    /*+0xFC8*/ u32     hideReasons;   // uGameModel, see 0x6534F0
    /*+0x1030*/ i32    life;          // get 0x522DF0, set 0x529310, subtract |n| 0x526880
    /*+0x1034*/ i32    unk1034;       // set by 0x5292F0 (0 at room enter), meaning unknown
    /*+0x10A0*/ u8     hitShapes[20][0x50]; // 0x522E10(i)
    /*+0x67A0*/ CRITICAL_SECTION cs;  // guards +0x68C4
    /*+0x67B8*/ cPlayerThinkBase* think; // get 0x533930, set 0x50F980
    /*+0x68BC*/ u32    condition;     // 0 Fine, 1 Caution, 2 Danger: 0x50A810 each frame (life < 40 -> 2; life > 99 and not poisoned -> 0)
    /*+0x68C4*/ u32    status;        // 0x1 poison, 0x2 aim direction changed, 0x4000 invincible; |= 0x512E90, &= ~ 0x512050
    /*+0x68D0*/ float  moveDelta[4];  // movement of the last frame (what was passed to the collision move 0x526DB0)
    /*+0x68E0*/ float  turnRate;      // yaw -= dt * turnRate each frame
    /*+0x68E4*/ u32    motionNo;      // motion index at the last setMotion
    /*+0x68FC*/ uUnit* attacker;      // get 0x50E400, set 0x5176F0, clear 0x516620
    /*+0x6950*/ u32    weapon;        // equipped weapon item id (0x50F740); class 0x50E010: 0 none/knife, 1 one-handed, 2 two-handed
    /*+0x6954*/ u32    aimDir;        // set 0x517250; reload motions 0xA1/0xA2/0xA3 by value (inferred: 0 level, 1 up, 2 down)
    /*+0x6958*/ u32    prevAimDir;
    /*+0x695C*/ float  aimTurn;       // 0x517680
    /*+0x69C4*/ u32    dmgGroup;      // damage table row group (0x50DD30)
    /*+0x69C8*/ u32    dmgIndex;      // row in that group (0x50DC60)
    /*+0x69CC*/ u32    grabPhase;     // written by the grabbing enemy (0x517340), read by the damage states (0x50DFC0)
    /*+0x6A50*/ u8     updated;       // 0 at the start of 0x513190, 1 at the end of the early-out path
};
```

Character id: `uPlayer_getCharId` (`0x522AF0`) = `vtable[+0x10]()` (DTI) `+0x1C & 0xFF`. The code tests `1..3` for Rebecca and `5`/`7` for Billy. Bot code tells them apart by vtable (see [[Executable]]).

### Per-frame update

* `uCharaBase::move` (`0x526B30`, vtable `+0x20`) returns at once when `scene` (`+0xFF4`) is NULL. Otherwise it ends with `jmp [vtable+0xA4]` at `0x526D4E`.
* Vtable `+0xA4`: Rebecca `0x513190`, Billy `0x51B680` (calls `0x513190`, then Billy-only steps when `0x50FA80` is true).
* `0x513190` order: early-out path when game-state flags bit 1 is set (see the recommendation). Otherwise: `vtable[+0xBC]`, poison tick `0x517C20`, `condition = 0x50A810()`, **`think->vtable[+0x14](unit)`** at `0x513541`, **`think->vtable[+0x18](unit)`** at `0x51356D`, root motion, move vector from the think and the input (think `+0x54`, input `+0x38`), collision move `0x526DB0(&delta)` → `moveDelta`, `setYaw(yaw - dt*turnRate)`, `0x71ACE0`, `vtable[+0x4C]`, **`think->vtable[+0x40](unit)`**, then sounds, lights and `0x4E54B0`.
* Model steps: `+0x7C` = `0x5286C0` (motion advance `0x73E990`, then `0x4146B0` rewrites the layer speeds), `+0x48` = `0x517A60` (room light set at `+0xF98`), `+0x4C` = `0x76FA30` (model/joint update), `+0x64` = `0x76FA90`.

### Motions

`uPlayerBase::setMotion` **`0x509730`**: `void __thiscall(unit, u32 motion, u32 flags, float interp, float startFrame)`, `ret 0x10`.

* `motion` is a motion index (`0..0xFF`). The bank is found by `0x509CD0`: the first of the 16 banks at `+0xEF4` that has the index (only banks 0..4 for indices `>= 0xA0` unless `0x4FA470`). Pass `0x500 | index` to force bank 5. Billy remaps `0x5FF` to `0x590` (vtable `+0x140` `0x51AD10`).
* It plays `(bank << 8) | index` on layer 0 through `0x521AC0`. Layer 1 gets `0x43..0x48` for indices `100..105`, otherwise it's cleared (`0xFFFF`) through `0x521B00`.
* Also: `vtable[+0xCC](1.0)` (motion speed), `motionNo = vtable[+0x10C]()`, status bit `0x4`, and the voice/sound of some motions.
* Callers pass `flags = *0xDCF33C`. That's a BSS global with no direct store in the code, so it's 0 *(inferred)*. Typical `interp` values: 8, 10, 16, 32. `startFrame` is absolute (frames of the motion).

Lower level, layer `n` of any `uCharaBase`:

| Address | Signature | What |
|---------|-----------|------|
| `0x521AC0` | `void __thiscall(unit, u32 packed, u32 flags, float interp, float startFrame)`, `ret 0x10` | Layer 0. `this += 0xFF8`, then `0x4144D0(0, ...)` |
| `0x521B00` | `void __thiscall(unit, u32 layer, u32 packed, u32 flags, float interp, float startFrame)`, `ret 0x14` | Any layer |
| `0x4144D0` | `cMotionCtrl::play(layer, packed, flags, interp, start)` | Converts `flags` (`0x414580`: bit 0 → attr `0x10`, bit 2 → `0x40000`, bit 3 → `0x30000`, bit 1 → don't override speed), speed = `ctrl+0x0C` (or `[ctrl+8]+0x0C`) × 2, then `model->vtable[+0x6C](layer, packed, interp*0.5, start, speed, attr)` |
| `0x73EC00` | `uModel::setMotion(layer, packed, interp, start, speed, attr)`, `ret 0x18` | Fills the `MotionLayer`. `attr & 0x20000`: start is relative to the current frame |
| `0x73E990` | `uModel::updateMotion` | Advances all layers (through vtable `+0x7C`) |
| `0x521B90` → `0x4148C0` | vtable `+0xCC` | Motion speed |

So an outside caller plays motion `m` at frame `f`: `0x509730(unit, m, 0, 0.0f, f)` (no blend). To copy a remote unit exactly, use the remote's packed `+0x4A4` with `0x521AC0(unit, packed, 0, 0.0f, frame)`. That skips the bank search and layer 1. Both PCs load the same banks for the same character *(inferred)*, so packed ids match.

### Weapon and aim

| Address | What |
|---------|------|
| `0x50D870` | `uPlayerBase::setWeapon(u32 itemId)`, `ret 4`: sets `+0x6950`, loads the weapon model (chara type `0x74` via `sGameChara 0x51FA20`), resets with vtable `+0x98` if needed. Called after every room change for both players (`0x61E70E`, `0x61E73B`) |
| `0x517750` | sets `+0x6950` only |
| `0x517250` | `setAimDir(u32)`, `ret 4` |
| `0x50E010` | weapon class |
| think state 1 | aiming and shooting (`cPlayerThinkWeapon.inl` asserts in `0x505900`) |

### Think objects

Both think classes share one state machine: `+0x08` state, `+0x0C` sub state, `+0x10` step. `0x4FB2A0` `changeState(state, sub, step)` (`ret 0xC`) runs the leave (`0x4FA7F0`) and transition (`0x4FA5B0`) code. The table at **`0xD8A6F0`** has one pointer per state, to rows of `{fn0, fn1}` per sub state: vtable `+0x14` calls `fn0`, `+0x18` calls `fn1` (`0x5077E0`, `0x5077C0`).

| State | Rows | What |
|-------|------|------|
| 0 | `0xD8AC18`, 16 | Move: idle, walk, run, turn, pick up, events |
| 1 | `0xD8AC98`, 9 | Weapon: aim, fire, reload |
| 2 | `0xD8ACE0`, 20 | Damage. Sub = reaction kind from the damage table. Subs 17..19 run `0x4F82C7` = `think->vtable[+0x70]()` (die) |
| 3 | `0xD8AD80`, 5 | Death: `0x5036F0`, `0x503840`, `0x503A90`, `0x5036A0`. They start the game over |

Vtables (`cPlayerThink` `0xCCBBE8`, `cPlayerSubThink` `0xCC99B8`):

| Slot | `cPlayerThink` | `cPlayerSubThink` | What |
|------|----------------|-------------------|------|
| `+0x00` | `0x4F82D0` | `0x4F37F0` | Destructor |
| `+0x10` | `0x4F9C20` | `0x4F4690` | `getDTI` |
| **`+0x14`** | `0x5077E0` (state `fn0`) | **`0x4F7E30`** (AI routine) | Per-frame, first. Only caller: `0x513541`. The sub think runs `SubThinkTable[+0xD0]` (`0xD89988`, 21 routines) unless the state is 2 or 3 |
| **`+0x18`** | `0x5077C0` (state `fn1`) | `0x5077C0` | Per-frame, the state machine. Callers: `0x51356D` (update), `0x51218D` (`0x512080`, room enter), `0x512A8A` (damage) |
| `+0x1C`, `+0x20` | return 0 / return 1 | `0x4F41D0`, `0x4F43E0` | Partner checks (target, distance) |
| `+0x24` | none | `0x4F5610` | Reset the AI (from `0x516440`, the reset-to-idle) |
| `+0x2C` | `0x4FAA70` | `0x4F54D0` | Attach to owner |
| `+0x40` | none | `0x4F44A0` | After the move, at the end of `0x513190` |
| `+0x48` | `0x4F9A20` | `0x4F4550` | Event and command (motions `0x71`, `0x73`, `0x78` / AI types `0xC`, `0xE`, `0x12`) |
| `+0x4C` | none | `0x4F52D0` | Damaged (from `0x512570`) |
| **`+0x50`** | `0x4F9F10` | `0x4F4BE0` | Input: `sGamePad::getPlayerInput(0)` / `(1)` |
| `+0x54` | `0x4FA420` | `0x4F5280` | Alternate control (input `+0x24 == 1`) |
| `+0x58`, `+0x5C` | `0x4FC690`, `0x4FC730` | none, `0x4FC730` | Aim turn |
| `+0x64`..`+0x6C` | `0x5028B0`, `0x505900`, `0x5050C0` | `0x4F7CA0`, `0x4F7DC0`, `0x4F7D90` | Weapon steps |
| **`+0x70`** | `0x4FCEA0` | `0x4F7BB0` | Die: state 3 (`0x4FD010` instead for an instant kill: life 0, state 3 sub 4) |

Layout:

```c
struct cPlayerThink {               // 0xD0; alloc 0x4F81E0(0xD0, 0x10), ctor 0x4F8010
    /*+0x00*/ void* vtable;         // 0xCCBBE8
    /*+0x04*/ uPlayerBase* mOwner;  // 0x4FB290
    /*+0x08*/ i32   state;          // 0x8FBD10
    /*+0x0C*/ i32   sub;            // 0x4F9BE0
    /*+0x10*/ i32   step;
    /*+0x1C*/ float timer;          // damage and death timers
    /*+0x9C*/ float timer2;         // weapon
};
struct cPlayerSubThink : cPlayerThink { // 0x1A0; alloc 0x4F3760(0x1A0, 0x10), ctor 0x4F3540
    /*+0xD0*/ i32   aiType;         // SubThinkTable index (0..20)
    /*+0xD4*/ i32   aiStep;
    /*+0xE0*/ u32   aiFlags;        // 0x4, 0x20 ...
    /*+0xE4*/ i32   aiMode;
    /*+0xE8*/ u8    follow;         // copy of sPlayer team mode
    /*+0x164*/ float cooldown;
};
```

`sPlayer::setControlled(unit)` `0x4ECDA0` creates a new `cPlayerThink`; `sPlayer::setPartner(unit)` `0x4ECE00` a new `cPlayerSubThink`. Both use `uPlayerBase::setThink` `0x50F980` (deletes the old one). The `uPlayerBase` ctor (`0x508780`) starts with a `cPlayerSubThink`.

**Stopping the partner AI for one unit:** hook vtable `+0xA4` as above. That skips `+0x14`, `+0x18` and `+0x40` in one place, and the model still updates. Stubbing the think's `+0x14` alone isn't enough: `+0x18` runs the player state machine, which moves and animates the unit itself.

### Pad input object

`sGamePad::getPlayerInput(channel)` (`0x600630`, `ret 4`) returns the pointer stored at `sGamePad+0xC24 + channel*8`. The object it points to is **an interface, not a struct of bits**: vtable `0xCE55E0`, `+0x04` pad scheme, `+0x08` keyboard keymap (ctor `0x5FE3E0`). Each slot asks the pad scheme (vtable `0xCE52F8` channel 0, `0xCE5388` channel 1) and the keymap (vtable `0xCE54C0`) and ORs the answers. The movement slots pick one source (`0x5FE490`, `sPad+0xBCD`). The dummy at `+0xC34` (vtable `0xCE58B8`) answers false for almost every slot. The slot names below are inferred from the keys and the callers.

Sources: `sPad` (`*0xE2D7C8`) slot `n` at `+n*0x2CC`: `+0x198` held, `+0x1A0` pressed this frame, `+0x1A4` released, stick ints `+0x1B8`/`+0x1BC`, dead zone `+0x52` (short). Per-control-type button masks at `0xDD10E8 + type*0x2C` (BSS, filled at run time). Keyboard (`*0xE2E148`): `+0x120` held, `+0x160` pressed, `+0x180` released, 256-bit sets by virtual-key. Mouse (`*0xE2E16C`): `+0x38` held, `+0x40` pressed. The keymap holds 21 virtual keys at `+0x04`; defaults at `0xCE5468`: `W S A D Space Space Shift W S Space F ↑ ↓ ← → E V R Q Q C` (keys 0..20).

| Slot | Returns | Keyboard (key index) | Read by |
|------|---------|----------------------|---------|
| `+0x14` | any input held | all keys | |
| `+0x18` | any input pressed | all keys | think `+0x34` |
| `+0x1C` | has move input | `+0x28..+0x34` or `|+0x38| > 1` | |
| `+0x20` | analog stick in use *(inferred)* | false | think `+0x3C` |
| `+0x24` | Alternate control type (`*0xDCC06C + 0x38 == 0`) | same | think `+0x54` |
| `+0x28`..`+0x34` | tank up, down, left, right (only in Original) | W, S, A, D | |
| `+0x38` | `vec4* (vec4* out)`: camera-relative move vector (zero in Original) | WASD | `0x513190` |
| `+0x3C` | run held (inverted in Alternate) | 4 Space / mouse 4 | |
| `+0x40` | quick turn (Original): back held + 5 pressed | S + Space | |
| `+0x44` / `+0x48` | action held / pressed | 10 F / mouse 1 | |
| `+0x4C` | **change character** pressed | 16 V | `cRoomPhaseMain` `0x60935B` |
| `+0x50` | **partner command** pressed | 15 E | `cRoomPhaseMain` `0x609523` |
| `+0x54` / `+0x58` | 4 held / pressed | Space | |
| `+0x5C` | **aim** held | 6 Shift / mouse 2 | weapon think |
| `+0x60`, `+0x64` | aim up, aim down held | 7 W, 8 S | |
| `+0x68`, `+0x6C` | turn left, right held | 2 A, 3 D | think `+0x58` |
| `+0x70` / `+0x74` | fire pressed / held | 9 Space / mouse 1 | |
| `+0x78`, `+0x7C` | pressed | 18 Q, 17 R | |
| `+0x80`, `+0x84` | C held, released while aiming | 20 C | |
| `+0x88` | **map** pressed | 19 Q | `cRoomPhaseMain` (phase `0xB`) |
| `+0x8C` | **inventory** pressed (not aiming) | 20 C | `cRoomPhaseMain` (phase 5) |

For an input puppet anyway: build a 0x90-byte vtable (copy `0xCE55E0`, replace the slots) whose functions answer from network state, and return it from a think `+0x50`. The `+0x38` vector must be sent in world space, because it is camera-relative.

### Remote character in another room

| Address | What |
|---------|------|
| `0x5294E0` | `setSceneRaw(cScene*)`: `+0xFF4` only |
| `0x5175F0` | vtable `+0xD4` `setScene(cScene*)`: also the attached units (7 slots of `0x20` at `+0x67D8`) |
| `0x619E30` | `sSceneInfo::addChara(cScene*, unit)`, `ret 8`: when the unit's scene changes: vtable `+0x9C` (leave), `+0xD4(0)`, `+0xD4(scene)`, `+0x98` (room-enter reset `0x512080`: think to state 0, velocity zero, ground check *(inferred)*). Then `+0xA0(1)` (show) if `scene` is current and the controlled character is in it |
| `0x61ED50` | `cScene::placeAtEntry(unit, u32 entry, u32 slot)`, `ret 0xC`, `this` = scene: `pos` and `setYaw(-yaw)` from `scene+0x9AA4 + (entry*3 + slot)*0x18` (`entry < 16`). Slot 0 = alone, 1 = controlled when both move, 2 = partner. Then `0x529120` clears `+0x1040..+0x105C` |
| `0x61E920` | `sSceneInfo::placePartner(scene, entry)`: both at the entry when they arrive together and the partner AI is idle |
| `0x6534F0` | `uGameModel::setHideReason(u32 bit, bool visible)`, `ret 8`. Bits seen: 1 (`0x517AC0`, game over `0x65DD58`), 2 (`setCurrentScene` `0x61D7F0` for every chara of the old/new scene) |
| `0x4EC100` | `sPlayer::together`: both in the same scene |

The door transition (`0x61E2C0`, see [Two loaded rooms](#two-loaded-rooms)): the controlled character always moves (`+0x9C`, `+0xD4(0)`, `addChara`, `placeAtEntry`). The partner moves along only when `(flags & 3) == 2`, or `(flags & 3) == 1` with the partner in the same scene and team mode on. A partner that stays keeps its scene, and that scene isn't torn down. `setCurrentScene` hides it (hide reason 2) and it keeps updating every frame. Both players are exempt from the frozen-room rule. `TraceOff` (`0x569E80`) only sets team mode 0 (`TraceOn` `0x569F00`: 1).

Vanilla never leaves the partner in an unloaded room: its scene stays in one of the 4 slots. A unit with `scene == NULL` is skipped entirely by `0x526B30`. The transition and `addChara` both null-check the partner's scene *(inferred: NULL is an expected state)*.

For co-op *(inferred, to test)*: when the remote player is in a room this PC doesn't show, **park** the puppet: `vtable[+0x9C]()`, `vtable[+0xD4](NULL)`, plus a hide reason of our own (`0x6534F0(unit, 8, false)`). Then:
* nothing updates it;
* enemies that check the scene don't target it;
* the old room is torn down normally on the next door, because the partner isn't in it.

To un-park, use `0x619E30(sSceneInfo, currentScene, unit)`, write `pos`/`quat`, and clear the hide reason. A door with `(flags & 3) == 2` moves both characters and un-parks the puppet, so park it again after the transition.

### Zapping and partner commands

The change-character and partner-command keys are read in `cRoomPhaseMain::update` (`0x608AD0`) from channel 0:

| What | Site | Block *(patch, inferred)* |
|------|------|------------------|
| Change character (V / pad) | `0x609347`: input `+0x4C`. If flag `0x36` is clear → `push 9` / `call 0x60A340` at **`0x6093DA`** (phase 9 `cRoomPhaseChange`, pause modes 7, 8). Otherwise message `0x1C`, phase 3 | **`0x60935F`** `0F 84 C3 00 00 00` → `E9 C4 00 00 00 90` |
| Partner command (E) | `0x60950F`: partner present, input `+0x50`, flag `0x36` clear → **`0x609587`** `call 0x4EBD50` (`sPlayer::toggleTeamMode`: flips `sPlayer+0x40` directly, tells the partner AI `0x4F5460(0x20)`) | **`0x609527`** `74 63` → `EB 63` |
| `cRoomPhaseChange` | vtable `0xCE6854` (DTI `0xDD1534`), update `0x607100`: `swapPlayer(0)` at **`0x607304`**. Also requested by the `CharChange` opcode `0x7E` (`0x5696F7`, `0x56977C`) | block the requests above |
| `CharChange2` (opcode `0x80`) | `0x5697D0`, `swapPlayer(0)` at `0x569869` | needs a co-op version |
| Inventory: switch character | `0x5E6000` (`__thiscall(uGUISubMenu*, bool)`, `ret 4`): `swapPlayer(0)` at `0x5E6162` and toggles `+0x2C7`. Called from `0x5DCF86`, `0x5DCF9C`, `0x5E1C33`, `0x5E2F35` | `0x5E6000` → `C2 04 00` |
| Inventory: Stay/Follow buttons | `0x5E17E0` (`setTeamMode` at `0x5E1BB3`) and `0x5E9000` (`0x5E9255`) | hook `setTeamMode` |
| `setTeamMode` | `0x4ECDF0` (`sPlayer+0x40 = u8`, `ret 4`). Other callers: `TraceOn`/`TraceOff`, the transition (`0x61E43B`), the player death path (`0x512BFB`), new game (`0x59D084`), room init (`0x60FCCB`), `OmakeStart` (`0x5737DA`) | hook it to always write 0 while connected, so the partner never follows |
| Other `swapPlayer` callers | `0x60F115`, `0x60FC71` (room init: by the arrange record type), `0x58242B`.. `0x5840CD` (room objects, swap and swap back in the same call) | leave them |

`0x5FB240` is `sPlayer::getTeamMode` (returns `sPlayer+0x40`).

### Damage, grabs and death

* **HP** is changed by the attacker, not by the damage handler: `setLife` `0x529310`, `subLife` `0x526880`.
* **Damage entry**: vtable `+0x88` **`0x512570`** `uPlayerBase::damage(uUnit* attacker, float* hitPos, u32 group, u32 index, u32)`, `ret 0x14`. Vtable `+0x8C` `0x528EF0` is the `uCharaBase` wrapper `(a, b, HitInfo*)` that calls `+0x88`. It ignores the hit when game-state flags bit 1 is set. Otherwise: tells the partner AI, stores `attacker` (`+0x68FC`), `dmgGroup` and `dmgIndex`, faces the hit, calls `think+0x4C`, then **`changeState(2, reaction.kind, 0)`**, `think+0x18`, and `setMotion` with the row's front or back motion (by the side of the hit, `0x50CF00`) and an interp from the table at `0xD8B330` *(inferred)*.
* Reaction table **`0xD8D6F8`**: `{row* begin, row* end}` per group (4 groups). Row = `{i32 kind, i32 motionFront, i32 motionBack (-1 none), float speed}`. Kinds 1, 2, 5..9 are reactions and grabs. **Kinds 17..19 are fatal** (damage sub 17..19 → die). Kinds 4 and `0x10..0x13` skip the status `0x100` check; for other kinds, status `0x100` set means `0x50FB30` handles the hit instead and nothing else happens.
* **Grabs** *(inferred from the damage states 6..14, `0x4FD160`..`0x4FFBB0`)*: the enemy calls `damage` with a grab row, then drives the paired animation by writing **`grabPhase`** with `0x517340(u32)` (`ret 4`, about 40 callers in enemy code `0x419FD5`..`0x478B05`). It also removes HP itself. The player's damage state picks motions from `grabPhase`, the attacker (`+0x68FC`) and its HP (`0x50E410`).
* **Death**: `think->die()` (vtable `+0x70`) → state 3 → `0x5036F0`/`0x503840`/`0x503A90` → **`0x5ADCA0`** `startGameOver(uUnit*, u32 reason)` (`ret 8`, `this = *0xDCE11C`) → `requestPhase(0xE)` (`cRoomPhaseDead`). Reasons: 0 the unit died, 2 stores the partner, 5 plays motion `0xD3`; 1, 3 and 6 are not identified. Other callers: `GameOver` opcode `0x56F264`, `0x57FD50`, `0x48278E`, `0x65DD58` (a timer reaching 0, reason 1).

For co-op *(inferred)*:
* The PC that runs an enemy owns its attacks. When it hits the remote player's puppet, it should not run the reaction locally. It should send `(attacker id, group, index, hp after)` to the owner of that player, who calls `0x512570` on its own unit.
* Grabs need `grabPhase` updates every frame. Either the grab plays on the owner PC (enemy puppeted there for the grab), or the host keeps the puppet in a damage state and sends the result.
* Block `0x5ADCA0` for a puppet unit. Only a player's own PC should start its game over.

### Open questions for the puppet (need the game)

1. Does the `+0xA4` puppet update keep the partner drawn and animated correctly (weapon model, shadow, lights) while its think never runs?
2. Do enemies still target or collide with a puppet that has `scene == NULL`, and does anything dereference the NULL scene?
3. Do `0x509730` and `0x521AC0` give the same packed motion on both PCs for the same character and costume?
4. Which enemy calls set `grabPhase`, and in which order, during a zombie bite? (Set a breakpoint on `0x517340`.)
5. Does the early-out path of `0x513190` (game-state flags bit 1, set by `PlayerPause` and event opcodes) look right on the partner during an event? It is the model for `PuppetUpdate`.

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

## Network protocol

The transport (UDP to a direct IP, a reliable ordered and an unreliable channel), the handshake and `biorand-coop.ini` are on [Co-op Network](Co-op-Network).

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

## In-game results (Jan 28 2025)

Checked in game on Windows with two `re0hd.exe` instances on one PC (Steam client, Jan 28 2025 exe), with the loader from branch `t3/coop-two-instance-spike`. Every experiment is a key in `<game>\biorand-coop.ini` (table [below](#co-op-settings-biorand-coopini)). Without the file, the loader behaves as before. Log lines start with `coop:`.

**Saves used** (the user's Steam save, only loaded, never written): slot 4 *Billy/08/Hall* and slot 5 *Rebecca/09/Hall* have both characters together in `sh00` (slot 4 with the team on follow). Slot 3 *Rebecca/07/Hall* has them in different rooms (Rebecca in `sh00`, Billy in `sh0e`). Enemies were tested in `sh14` (four zombies; reached with the bot's `WarpRoom`).

### Answers to the open questions

| # | Answer | How it was checked |
|---|--------|--------------------|
| 1 | **Bit 14 was never set.** Game-state flags (`sGameState+0x50`, getter `0xA885B0`) only took the values `0`, `0x300` (while a save or a door loads, room phase 4) and `0x200` (room phase 9, zapping). So in normal play the frozen-room check in `0x526B30` does not return early. *(inferred)* Characters in every loaded scene are updated, not only the current room's. Not seen directly: no loaded room other than the current one had live enemies. | `flag_watch=1`: a thread reads the flags every 5 ms and logs each change. It ran through a save load, play, a door load, a zap into the partner's room (slot 3, `sh00` → `sh0e`), the inventory and a death. |
| 2 | **Yes.** After `swapPlayer(2)` the camera, HUD, status screen and WASD all belong to Billy: the status screen shows Billy's bag on the right and Rebecca in the partner panel, and W moves Billy (120 units in 1.2 s). | `character=billy`. Two routes, both work: (a) in the room (`character_on_load=0`): the loader calls `swapPlayer(2)` (`0x4ECC30`), then `0x4ECCF0` (both units' vtable `+0x104`), then the camera follow `0x53F7A0(*0xDCE9DC, scene, &unit->pos)` the way `CharChange2` does. (b) While a save loads, the room init calls `swapPlayer(1)` at `0x60F115` (by the arrange record type); the loader turns that call into `swapPlayer(2)`, so the game starts as Billy with no visible swap. ![](images/coop/billy-controlled.jpg) |
| 3 | **Skipping the four calls is wrong, but a non-pausing inventory works.** `cRoomPhaseMain::update` turns modes 7 and 8 on itself before it requests the inventory, map and other phases (`0x6090D6`/`0x6090E5`, `0x609120`, `0x60924A`, `0x6092D9`, `0x6093E9`, `0x609837`). The next phase's leave turns them off. Skipping the leave calls therefore left move line 9 off after the menu closed: frames ran but no character moved. **What works:** in the sub-screen's enter, turn modes 7 and 8 **off** (calls at `0x60BF30`/`0x60BF3F` with `on = 0`) and leave the leave calls alone. **Hit while the menu is open:** in `sh14` the zombies kept walking with the inventory open, and one grabbed Billy. HP went 75 → 38 → 1 → 0 in about 4 s, and the ECG on the status screen updated live (Caution). One second after HP 0 the room phase went to 14 (`cRoomPhaseDead`) and *You Are Dead* showed, without the menu being closed: death does not wait for `cRoomPhaseMain` (`think->die` → `0x5ADCA0` → `requestPhase(0xE)`). | `inventory_pause=0`, with the pause mask (`*0xE2D434 + 0x33D8D0`) in the state log. Positions and HP were read every second through the bot channel while the menu was open. ![](images/coop/inventory-no-pause.jpg) |
| 4 | **Different approach, works for position and motion.** Instead of a `cPlayerThink` on the partner, `partner=puppet` skips the partner's AI think. That's `cPlayerSubThink` vtable `+0x14` (slot `0xCC99CC`, `0x4F7E30`), the call `think->vtbl[+0x14](unit)` in `0x513190`, skipped only when the unit is `sPlayer+0x3C`. The loader then writes `pos` and calls `setYaw` `0x71AC90`. The partner stays drawn and animated, never moves by itself, and stands exactly where it's written: the logged partner position equals the target to within 0.5 units, every frame. **Motion copy works across characters.** `0x521AC0(unit, packed, 0, 4.0f, frame)` with Rebecca's packed motions (`0x0300` walk, `0x0309` idle, `0x035D`/`0x0264` turns, `0x0306`) plays the same action on Billy. **Collision stays on:** in trail mode, while Rebecca stood still the puppet was placed on her and she couldn't walk any more; turning still worked. Shooting wasn't tested. | `partner=puppet`: `puppet_source=offset` (120 units to the local player's right) and `puppet_source=trail puppet_delay=45 puppet_motion=copy` (replays the local player's position, yaw and motion 45 frames late: a stand-in for network data). ![](images/coop/puppet-trail.jpg) |
| 5, 6 | Not tested here (networking work). | |

### Enemies and the puppet

With `partner=puppet` (AI think skipped, offset placement) in `sh14`, a zombie walked to the **puppet** Billy, not to Rebecca, and grabbed him. Billy's HP went from 75 to 0 in about a second, and the puppet played the damage motions (`0x00BF`, `0x00C3`) although its think never ran. The damage handler sets motions itself (`0x512570`). The partner's death then started the game over (room phase 14) on this PC. So a puppet is a full target for local enemies: it collides, takes damage and can end the game. For co-op *(inferred)*: hits on the puppet must go to its owner's PC instead of being applied locally, and `startGameOver` (`0x5ADCA0`) must be blocked for the puppet, as [Damage, grabs and death](#damage-grabs-and-death) suggests.

**`puppet_damage=0`** (checked in game): the loader replaces vtable slot `+0x88` (`uPlayerBase::damage` `0x512570`, `ret 0x14`) of the four player vtables (`0xCCFD10`, `0xCCF900`, `0xCCF5A0`, `0xCCFA50`). A hit on the partner unit is logged and dropped (returns 0); hits on the local player go through. The puppet's HP is also set back every frame. In the same `sh14` test, the zombies surrounded the puppet and lunged at it twice (`puppet hit dropped: attacker vtable 0x00CC5508 group 0 index 0`), backed off after each one and tried again. The puppet kept 75 HP and there was no game over. No grab started, so HP never had to be set back. Those logged hits are what the enemy owner's PC would send to the puppet's owner.

### Zapping off (`zap=0`)

| Path | What the loader does | Result |
|------|----------------------|--------|
| Change-character key (V) | Patch **`0x60935F`** `0F 84 C3 00 00 00` → `90 E9 C3 00 00 00` (skip the branch in `cRoomPhaseMain::update`) | V does nothing: no phase 9, no swap call. Before the patch, V went to `cRoomPhaseChange` and called `swapPlayer(0)` from **`0x607304`**, which the call-site hook dropped. There was a phase 9 fade, but no swap. |
| Partner-command key (E) | Patch **`0x609527`** `74 63` → `EB 63` | Team mode stays 0 |
| Inventory → Partner → Team | Hook on the 9 `setTeamMode` (`0x4ECDF0`) call sites: `follow` becomes 0 | `blocked setTeamMode(follow) from 0x005E1BB3`; Solo stays selected |
| Inventory → Partner → Change | Hook on the 11 `swapPlayer` call sites: mode 0 is dropped. Patch **`0x5E6000`** → `31 C0 C2 04 00` (`xor eax, eax; ret 4`) | With only the call-site hook, `swapPlayer(0)` from **`0x5E6162`** was dropped (Billy stays controlled), but the menu still swapped the two portraits. ![](images/coop/menu-change-blocked.jpg) With the `0x5E6000` patch, Change does nothing: no swap call and the portraits stay where they are. |
| Loads and room init | `swapPlayer(1\|2)` becomes the configured character; team mode is set to 0 every playable frame | A slot saved on follow comes up as `team mode was follow; set to stay` |
| `CharChange` / `CharChange2` script ops | Phase 9 requests at `0x5696F7`, `0x56977C` and the `swapPlayer(0)` at `0x569869` are dropped | Not hit during the tests (they need a story event). `CharChange2` may wait for phase 9 in its second call, and dropping that could stall the script. |

### Two instances on one PC

* Each instance folder has its own `biorand-debug.ini` with `bot=1` and `bot_pipe=biorand-re0-bot-A` (or `-B`), so both bot channels run at once. The harness keeps one session per pipe (`Use-Re0Instance`, see [[Workflow]]).
* **An unfocused instance pauses** (`sApp+0x20 == 0`, `0x755D94`) unless something sets `sApp+0x20`. A connected bot client does that. `background=1` sets it from a loader thread every 250 ms. With either one, the unfocused instance ran at 60 fps: 123 bot frames in 2 s, and the state log kept coming.
* **Bot input reaches an unfocused instance.** A's Rebecca turned 112° from bot keys while B had the focus.
* The windows sit side by side on two monitors (`Set-Re0WindowPosition`: A at x 0, B at x 3840 in physical pixels).
* Windows Firewall prompts (*Do you want to allow public and private networks to access this app?*, `PickerHost.exe`) take the foreground, and `Set-Re0Focus` then fails. A test program that listens on all interfaces triggers one each time it is rebuilt. Listen on `127.0.0.1` for local tests.

### Local player state (what the network sends)

`state_log=<n>` logs this every n playable frames:

```
coop: state f=1440 pause=0x0000 rebecca sh00 pos=(3111.4,300.0,3596.8) yaw=157.7 motion=0x0300 m+4=1.000 hp=132 team=0 partner=billy pos=(3000.4,300.0,3555.0) motion=0x010A
```

Fields: room (from unit `+0xFF4` scene `+0x0C`), `pos` `+0x40`, yaw from the quaternion `+0x50`, packed motion `+0x4A4` (u16, `(bank << 8) | index`), frame `+0x4EC` (shown as `m+4`), HP `+0x1030`, team mode `sPlayer+0x40`, and the pause-mode mask. Motions seen on Rebecca with the handgun: `0x0309` idle, `0x0300` walk, `0x035A`/`0x035D` turns, `0x0264`, `0x0306` (against a door). Billy: `0x0209`, `0x020C`, `0x020F` (other weapon banks), `0x010A`.

### Co-op settings (`biorand-coop.ini`)

| Key | Effect |
|-----|--------|
| *(file present)* | Several instances on one PC (renamed `sGameMain` mutex, `FindWindowW` sees no other window) |
| `character=billy\|rebecca` | The controlled character on this PC (see question 2) |
| `character_on_load=0` | Don't rewrite the game's `swapPlayer(1\|2)` during loads; swap in the room instead |
| `zap=0` | No zapping, partner commands or follow (table above) |
| `partner=puppet` | Partner AI think off; the partner is placed by `puppet_source=offset\|trail\|none`, `puppet_offset=<x>,<z>`, `puppet_delay=<frames>`, `puppet_motion=copy\|index\|off` |
| `puppet_damage=0` | Hits on the puppet are logged and dropped; its HP is pinned |
| `inventory_pause=0` | Non-pausing inventory (question 3) |
| `background=1` | Keep running while unfocused |
| `state_log=<n>`, `flag_watch=1` | The state log and the game-state flag watcher |

Source: `src/loader/src/coop/coop.cpp`.

## Open questions (need the game)

Questions 1 to 4 were answered in game: see [In-game results](#in-game-results-jan-28-2025).


1. Is game-state flags bit 14 (the frozen-room check in `0x526B30`) set in a normal campaign? `0xA885B0` returns the flags.
2. After `swapPlayer(2)` at game start, do the camera, HUD and sub-screen follow Billy correctly?
3. With the mode 7 and 8 calls skipped, does the inventory work, and what happens if the player is hit while it's open?
4. Can a `cPlayerThink` be put on the partner with its input getter on a network-fed channel 1, and can it shoot?
5. Does a snapshot captured with `0x6136D0` and loaded on another PC reproduce the state, including the partner in another room?
6. Can `GetISteamGenericInterface` return `SteamNetworkingMessages002` with this `steam_api.dll`?
