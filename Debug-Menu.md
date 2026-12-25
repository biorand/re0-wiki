# Debug menu

The loader has an in-game debug menu for testing ([#68](https://github.com/biorand/re0/issues/68)). Source: `src/loader/src/enhanced/debugmenu.cpp` and `debugdraw.cpp`. All addresses are for the **Jan 28 2025** build (image base `0x400000`, no ASLR).

## Using it

The menu is always installed: F5 works in every seed, with or without `<game>\enhanced-debug.ini` (since `c01c353`; before that it needed the debug ini). `enhanced-debug.ini` is only needed for the automated-test options (`warp`, `warp_list`, `give`, spawn log; see [Loader § Debug options](Loader.md#debug-options-enhanced-debugini)), and can still change the key or turn the menu off.

* **F5** opens and closes the menu. **Up/Down** select a row, **Left/Right** change a value (**PgUp/PgDn** by 10), **Enter** confirms, **Esc** or **Backspace** go back.
* On an XInput controller (since 16 Dec 2026): **Select/Back** opens and closes the menu, the **D-pad** or **left stick** selects and changes, **LB/RB** change by 10, **A** confirms, **B** goes back. See [Controller](#controller).
* While the menu is open, the game gets no keyboard, mouse or pad input. The keys that close it stay blocked until they are released.
* `menu=0` in `enhanced-debug.ini` turns the menu off; `menu_key=0x74` sets the key (a virtual-key code).
* Each action writes a `debug menu: ...` line to `enhanced.log`, so the harness can drive it: `Send-Re0Key F5`, then arrows and Enter (see [Workflow](Workflow.md)). The cursor on each page is kept for the rest of the launch.

| Page | Rows |
|------|------|
| Main | room and name, player HP and position; Room jump..., Save game, Invincible ON/OFF, Inventory..., Open item box, Close |
| Room jump | Stage (the game's stage codes), Room (code and [Room IDs](Room-IDs.md) name, plus `-> <variant>` when a `bgchange.bct2` variant is active, or `(base <room> -> <variant>)` for a variant id, which a jump replaces with its base room; only rooms with `id < 175` and `arc\scene\<code>.arc`; the stage row skips the cutscene stages `dt` to `dp`), Entry 0–15 with the active variant/room's entry count (or `UNAVAILABLE` if the active variant has no scene archive), Jump |
| Inventory | Character (Rebecca, Billy), slots 1–6 (name, amount, id), Add item... |
| Item | Item id and name ([Item IDs](Item-IDs.md), 2–179), Amount 0–999, Apply or Add, Remove |

**Open item box** opens the item box screen ([Item Box Screen](Item-Box-Screen.md)) where the player stands, as a typewriter does ([#160](https://github.com/biorand/re0/issues/160)). It needs a seed with an item box and a playable room; otherwise the status line says why not (`Item box not opened: ...`). The bot's debug action 16 does the same.

![](images/item-box-screen/debug-menu.jpg)

## Controller

The menu reads the pad in the loader's `XInputGetState` hook (`Hook_XInputGetState` in `debugmenu.cpp`), from the game's own polls and before the menu zeroes the state for the game. Each button is one of the menu's keys, so repeat and the hold-back until release are the keyboard's. A real pad counts only while the game window has the focus; the bot's injected pad (`InputFlags.Pad`) counts without it.

Select/Back is taken only while the menu is installed: the hook clears it (`0x0020`) from what the game sees. With `menu=0` it reaches the game as before. What it was used for:

* **The game:** nothing in play. Measured with `menu=0`, a new game in `tr07`, default controls: room phase, state and pause unchanged for 3 s after Select; Start set pause `0x40` at once. Other screens and control types weren't measured.
* **Co-op:** Start *or* Back was the pad's skip vote. With the menu installed only Start votes.

Controllers the game reads through DirectInput (no XInput, no Steam Input) don't drive the menu.

## Verified in game

Verified on a new game on Normal with vanilla data, using the harness:

* The menu draws over the game, opens, closes and navigates. With the menu open, holding W left Rebecca's position unchanged; after closing, W moved her.
* **Room jump:** `tr07` → `tr05:0` lands at the door. `tr05:3` (tr05 has one entry) logs `entry 3 out of range for tr05 (1 entries in scene\tr05.bscn); using entry 0` and lands at entry 0. `warp=pl11:1`, the crash in [#71](https://github.com/biorand/re0/issues/71), now loads `pl11:0`. The room is black there, for the reasons given in #71.
* **`pl16:1` crashes** ([#128](https://github.com/biorand/re0/issues/128)): a warp to `pl16:1`, and the door `pl15/1` into it, crash with APPCRASH `0xc0000005` at `re0hd.exe+0x1F78` (fatal routine `0x401F50`, as in #71 and #83) while pl16 loads. Seen 6 times, including `staging` `07f42a4` with door and enemy randomization off (seed 16001, 2 of 2), all with flag 241 (floodgate, `bgchange` `pl16` → `pl1f`) clear. `pl16:0` loads. With flag 241 set, `pl16:1` logs `debug: warp to pl16:1 (variant pl1f)`, loads `pl1f` at entry 1 and does not crash (one attempt). Not yet tried: the unmodded game.
* **Save anywhere** in `tr05`, which has no typewriter: the save screen opened, no Ink Ribbon was needed, and the save went to an empty slot as "Rebecca/01/Cabin". After a restart, Load Game with that slot put Rebecca back in `tr05` at the same position with the same bag.
* **Invincibility** in `tr06` while zombies grab and bite: HP stayed at 150 for 30 s. The same test without invincibility went 150 → 76 → 39 → 2 → 0 (game over).
  * It does **not** stop instant kills: a Hunter's decapitation (`sh14`) and a Plague Crawler's grab (`sh15`) ended the game with HP still at 150 (#60). These deaths do not go through the two HP writers.
* **Inventory:** the following showed up in the game's own inventory screen:
  * a Green Herb added;
  * Handgun Ammo changed from 30 to 99;
  * a Shotgun ×7 added (the game's add function put it in slots 1–2 and shifted the rest down).

  Removing the Shotgun from its filler slot cleared both slots. Edits made with the inventory screen open waited and were applied in order once play resumed.

## How it works

| Part | Where |
|------|-------|
| Menu logic, keys, layout | `sGameTool` vtable `0xCB4CB4` slot `+0x24` (`move`, `__thiscall`, no arguments), called every frame from `sGameMain::frame` at `0x67CD37` on the game thread. The slot holds the shared empty stub `0x9E2AC0`, which the loader checks before replacing it. Keys are read with `GetAsyncKeyState` while the game window has focus. |
| Game-state changes | Queued by the menu and run from the `cRoomPhaseMain::update` hook (see [Loader](Loader.md)) while the room is playable (sub-state 2) and no phase change is pending. That is the same point at which room scripts run. A warp or save is the last action of that frame. |
| Drawing | `IDirect3DDevice9` at `*(*(0xE2D40C)+0x98)`: `Present` (vtable index 17) and `Reset` (16) are replaced in the device vtable. The menu draws alpha-blended quads and text from a font atlas rendered with GDI (Consolas) into a managed `A8R8G8B8` texture. It renders to the back buffer with depth off, and saves and restores the state (`D3DSBT_ALL` state block, render target and depth surface). |
| Input to the game | The `DirectInput8Create` proxy wraps `IDirectInput8::CreateDevice` (index 3), then replaces `GetDeviceState` (9) and `GetDeviceData` (10) in the device vtable. While the menu is open, keyboard and mouse states are zeroed, joystick buttons are released and POV hats centred, and buffered data returns 0 items. `XInputGetState` is imported **by ordinal 2** from `xinput1_3.dll` (IAT `0xCB13B0`); its gamepad state is zeroed. |

### Why not the game's own drawing

* `sGameTool` slot `+0x28` (`draw(cDraw*)`) runs inside the `"SysMenu"` layer of `sRender::draw` (`0x7227E0`), between `sPrimitive` begin (`0x86B310`, vtable `+0x2C`) and end (`0x86B710`, `+0x30`).
* `cPrim` (`0x86B910`) only allocates from a `cPrimBuffer`. The packet and tag format (`cPrimTagList`, `cPrimTexHandle`) and a usable font texture handle would still have to be reversed.
* That is more than the time set aside for it, so the menu uses the Direct3D 9 fallback. The `+0x28` slot is unused.

### Actions

| Action | Implementation |
|--------|----------------|
| Room jump | `RequestRoomWarp` in `room.cpp`, shared with `warp=` / `warp_list`. It refuses a room that can't be loaded and checks the entry (see [Entry points](#entry-points-71)), then calls `sDoorLoad::request` (`0x552AE0`) with door model 0. |
| Save game | `game::save::sSaveManager::m_instance->mSavePoint = savePoint` (`*0xDCC018 + 0x28`), then `game::room::sRoomControl::m_instance->pushPhase(6)` (`0x610E00`, room phase 6, Save). This is what the typewriter opcode `0x57A9D0` does after its Ink Ribbon prompt. Refused, with the reason in the status line and the log, when saving makes no sense ([below](#save-game-refusals)). The save point is the room's own typewriter id if it has one ([Room IDs](Room-IDs.md) § Typewriters), else one per stage: `tr` 1, `sh` 2, `dm` 4, `ch` 5, `bt` 8, `pl` 9. It is used as the slot's location name. Loading the save returns to the room and position where it was made. |
| Invincibility | Each playable frame, `0x512E90(unit, 0x4000)` on `sPlayer+0x2C` and `+0x3C`; when turned off, `0x512050(unit, 0x4000)` once. **The `0x4000` flag alone does not stop damage**: zombie bites took HP to 0 with it set. So, while the menu is installed, the two HP writers are replaced with copies that skip an invincible player (see below). |
| Full health | Turning Invincible **on in the menu** also heals, once, at the next playable frame: `cBaggage::UseRecoveryItem` `0x4DBBE0` with item `0x33` (Green+Red+Blue mix: life to the maximum, poison off; the First-Aid Spray `0x35` doesn't cure poison, and poison alone keeps Caution), then `0x50A710` if the condition changed, as the inventory does. Both players in single-player, only the own one in a co-op session; a dead player stays dead. The bot's `SetInvincible` doesn't heal. |
| Inventory edit | Writes the slot (`id`, `count`) directly. A two-slot item (ids from the table at `0xCE20C8`) needs an even slot index (slot 1, 3 or 5) with the next slot free, and gets filler `180` there. Removing the main slot or its filler clears both. |
| Add item | `int __thiscall 0x4DB4C0(bag*, id, count)` returns the slot or −1. It may reorder the bag to fit two-slot items. Bags are `sItem` (`*0xDCBF44`) `+0x20` (Rebecca) and `+0x60` (Billy); the items are at bag `+4`. |

### Save game refusals

Since 15 Dec 2026 (`t3/enhanced-options-audio`) Save game checks the game first, when the row is chosen and again when the save runs (`SaveRefusal` in `debugmenu.cpp`), and says why not instead of waiting: before, from the title it waited for a playable room for ever, and chosen during a door or an event it opened later, in another room.

| Status line `Save not possible: ...` | When |
|---|---|
| `not in a game` | the first of `aGame`, `aInGameStart`, `aTitle` from the top of the `mt::sArea` stack isn't `aGame` (two system areas sit above `aGame` in game), or no room |
| `game over` | room phase 14 (Dead), current or pending, or the controlled player at 0 HP |
| `during a door or room change` | phase 4 (DoorLoad) or 9 (Change) |
| `during an event` | phase 7 (UpCut), 10 (EventDemo), 12 (Movie), 13 (Event) |
| `the save screen is already open` | phase 6 |
| `close the inventory or map first` | phase 5 or 11 |
| `the room is not playable` | another phase, or a phase change pending |
| `a save or load is running` | `cSaveManager` op or step not 0 |

A save that waits more than 3 s for a playable room (a message, the menu closing) is dropped: `Save cancelled: ...`. Not caught: a scripted scene that plays in the main phase (no phase of its own), as on arrival in some rooms ([Bot Channel](Bot-Channel.md) § Reliability).

The bot's debug action **20 `SaveGame`** runs the same: refused at once with the reason in the ack (`Rejected`), else the save screen opens at the next playable frame.

**Checked in game** (15 Dec 2026, bot-driven): on the title and through a new game's opening `not in a game`; in `tr07` the save screen opened (`Opened the save screen in room 7 (save point 1)`) and saved to the empty slot 1 (op 3, slot 0) with no Ink Ribbon; during a warp's door `during a door or room change`; at 0 HP `game over`. A real game over (phase 14) and an event phase were not reached in that test.

### Player HP

| What | Address |
|------|---------|
| HP | `unit+0x1030`, `int32`. 150 at the start of a game (Rebecca); 0 is death. Found by diffing the unit before and after zombie bites. |
| Lose HP | `0x526880`, `__thiscall(unit, amount)`, `ret 4`: `HP -= abs(amount)`. Called by poison (`0x517C95`, 1 per tick) and some attacks (`0x430583`, `0x438C6D`, `0x442B76`, `0x4532B7`, `0x45AF73`, `0x47543D`, `0x4877A1`). |
| Set HP | `0x529310`, `__thiscall(unit, hp)`, `ret 4`: `HP = hp`. Used by 200+ callers, including the zombie bite and healing. |

The loader checks the original bytes of both functions, then puts a `jmp` at their start to a replacement that does the same. The only difference: while invincibility is on, the HP of `sPlayer+0x2C` or `+0x3C` can go up but not down.

## Entry points (#71, #75, #83)

**Verified in game** ([#76](https://github.com/biorand/re0/pull/76), new game on Normal, flags set in memory):
* Flag 64 set (`tr07` → `tr1f`): `warp_list` `tr07:4` logs `debug: warp to tr07:4 (variant tr1f)`, then `room=tr1f`. Rebecca lands at entry 4 (`(4710, 0, −16)`), not at entry 0 (`(4773, 0, 188)`), and the room renders.
* Flag 242 set and 243/247/282 clear (`bt02` → `bt06`): from `bt06`, `bt02:3` logs `entry 3 out of range for bt02 (variant bt06, 2 entries in scene\bt06.bscn); using entry 0`. There is no crash on the same-room fast path.
* In `tr1f`'s scene table, entries 0 and 4 have the same position for the first player slot, `(4744, 0, 189)` (read from scene `+0x9AA4`), so the position alone doesn't tell them apart there. `sh20` does: entry 0 is at `(3050, 800, 1136)` and entry 5 at `(3156, 600, 616)`.
* A warp to the **variant id itself** used to crash; see [Variant ids](#variant-ids-83).

### Variant ids (#83)

[#83](https://github.com/biorand/re0/issues/83): `warp_list` `tr1f:4` (or `tr1f:0`) with `tr1f` already loaded ended the game in `0x401F50` (`re0hd.exe+0x1F78`). A temporary hook on `0x401F50` that logged its caller showed the failing check: `tsl/array.h` line 50 ("array index out of range") in **`0x618C10`** (`__thiscall(mgr, int cut, bool)`, asserts `cut < 20`), called from the transition at `0x61E7A4` with the index at the player's scene `+0x10` (probably the camera cut; `0x61E0F0` sets it to 0 when it loads a scene).

Why (Jan 28 2025):
* `sRoomControl::changeRoom` (`0x610C60`) passes the room id to the transition `0x61E2C0` as it is. It only converts it with `0x61FF70` afterwards, for its `id <= 0xAE` assert and a call to `0x67D950`.
* `0x61E2C0` takes the same-room path only if the player's scene `+0x08` (the **base** room) equals the target. A variant id never does, so the full path runs. Unless the partner is in that scene, it tears the current scene down with `0x61DDE0(mgr, scene)`.
* `0x61E0F0` resolves the target (`0x61FE90`, which gives `tr1f` for `tr1f` because only base rooms have rules) and looks up a scene by base room with `0x61DFF0`. If the scene it finds already has `+0x0C ==` the resolved room, it is returned as is (`0x61E171` → `0x61E2AA`), without `0x61B8E0` and without resetting `+0x10`. Otherwise it is reloaded in place.
* So `tr1f:N` from `tr07` without flag 64 (scene `+0x0C` = `tr07`) reloaded the scene as `tr1f` and worked. From `tr1f` with flag 64 (scene `+0x0C` = `tr1f`) it got the torn-down scene back, and the cut index check failed. The last two steps are read from the code. The crash site and both outcomes were seen in game.
* Doors target base rooms (all 245 door targets in `data/map.draft.json`; variants run their base room's scripts), so the game doesn't pass a variant id to `0x61E2C0` itself.

`0x61FF70` (`int __cdecl(int room)`) walks the `bgchange.bct2` map (`*(0xDCFFFC)+0x28`, through `0x59FA50`). Each node has the base room at `+0x10` and a vector of 8-byte `{u16 flag, …; int variant}` rules at `+0x14`..`+0x18`. It returns the key of the first rule whose variant (`+4`) is `room`, or `room` itself. It doesn't read flags. No variant id is also a base room (51 variants, from [Room IDs](Room-IDs.md)), so one lookup is enough.

**Fix** ([`RequestRoomWarp`](https://github.com/biorand/re0/blob/staging/src/loader/src/enhanced/room.cpp), shared by `warp=`, `warp_list` and the menu):
1. A variant id is replaced with its base room (`0x61FF70`, under SEH like the `0x61FE90` call) and logged: `debug: tr1f is a bgchange variant of tr07; warping to tr07:4`. The usual checks then run on the active variant, so `tr1f:4` goes to the active variant's entry 4, as a door to `tr07` would.
2. If the base room is the room being played (`sRoomControl+0x114`, mapped with `0x61FF70`) but a flag change since it loaded selects another variant, the warp is refused: `debug: warp to tr07:4 (variant tr1f) skipped (tr07 is loaded as tr07; warp to another room first)`. With the base room, the transition would take the same-room path, keep the old scene and load the other variant's room arcs (the black screen in #83). Warp to another room first.

The Room jump page shows a variant id as `tr1f (base tr07 -> tr1f)`, and the status line says where the jump went (`Jump to tr1f:4 (as tr07, variant tr1f)`).

**Verified in game** (new game on Normal, vanilla data, flags set in memory, positions of the first player slot):

| Start | Flag | Warp | Log | Result |
|-------|------|------|-----|--------|
| `tr07` | 64 off | `tr1f:4` | `... warping to tr07:4`, `entry 4 out of range for tr07 (3 entries ...)`, `warp to tr07:0` | `room=tr07`, entry 0 |
| `tr07` | 64 off | `tr1f:0` | `... warping to tr07:0`, `warp to tr07:0` | `room=tr07` |
| `tr07` | 64 set in the room | `tr1f:4` | `skipped (tr07 is loaded as tr07; ...)` | stays, no warp |
| `tr1e` | 64 on | `tr1f:4` | `warp to tr07:4 (variant tr1f)` | `room=tr1f` |
| `tr1f` | 64 on | `tr1f:0` (the #83 crash) | `warp to tr07:0 (variant tr1f)` | `room=tr1f`, no crash |
| `tr1f` | 64 on | `tr07:4` | `warp to tr07:4 (variant tr1f)` | `room=tr1f` |
| `tr1f` | 64 cleared in the room | `tr1f:4` | `skipped (tr07 is loaded as tr1f; ...)` | stays, no warp |
| `tr1f` | 64 on | F5 Room jump `tr1f:4` | `Jump to tr1f:4 (as tr07, variant tr1f)` | `room=tr1f`, no crash |
| `tr07` | 129 off | `sh20:5` | `... warping to sh07:5`, `entry 5 out of range for sh07 (4 entries ...)` | `room=sh07`, `(3050, 800, 1136)` |
| `sh00` | 129 on | `sh20:5` | `warp to sh07:5 (variant sh20)` | `room=sh20`, entry 5 `(3156, 600, 616)` |
| `sh20` | 129 on | `sh20:0` (the #83 pattern) | `warp to sh07:0 (variant sh20)` | `room=sh20`, entry 0 `(3050, 800, 1136)`, no crash |
| `sh20` | 129 on | `sh07:5` | `warp to sh07:5 (variant sh20)` | entry 5 |
| `sh20` | 129 on | F5 Room jump `sh20:5` | `Jump to sh20:5 (as sh07, variant sh20)` | entry 5 |

Without `enhanced-debug.ini` there are no warps or F9, but F5 and the menu's room jump (with the same checks) still work.

A room's entry points (`mEntry`, see [Door Target Patching § 5](Door-Target-Patching.md#5-destination-spawn-orientation-camera-and-partner-placement-bscn-mentry)) live in three places:

| Where | Layout |
|-------|--------|
| `.bscn` file (`rSceneInfo`, XFS) | Root property `mEntry` is one container object (`mAutoDelete`, `mpArray`). `mpArray`'s element count is the number of entries (1–10 in the shipped rooms). The loose `nativePC\scene\<room>.bscn` files match the ones in `arc\scene\<room>.arc`. |
| `rSceneInfo` resource | `+0xA0` entry count (`0x617AD0`), `+0xAC` pointer array; each entry's data is at `+4`, `0x48` bytes (`0x617AA0`). |
| Scene object (runtime) | `+0x08` canonical room (`0x61FF70`), `+0x0C` room after `bgchange` (`0x61FE90`), `+0x9AA4` entries (16 × `0x48`: for each of 3 slots, a `trans` and a `rot` vec3), `+0x9F24` entry count. It is filled by `0x61B8E0`, which copies at most 16 entries. `0x61E0F0` (`__thiscall(mgr, room, flags)`, `ret 8`) returns the scene for a room and loads it if needed. |
| `bgchange` lookup (`0x61FE90`) | `int __cdecl(int room)`: reads the `bgchange.bct2` map at `*(0xDCFFFC) + 0x28` (RB-tree head, root at `+0x04`) and evaluates each rule's flag with `sFlag::getFlag` (`0x59B8D0`, `*(0xDCC014)`), returning the active variant or `room`. `0x61FF70` performs the reverse lookup (variant → canonical room). |

The room transition is `0x61E2C0`, `__thiscall(mgr, room, entry, flags)`, called only from `changeRoom` (`0x610C99`). For cross-room transitions it gets the scene through the call to `0x61E0F0` at `0x61E576`, then places the players with `0x61ED50` (scene `+0x9AA4 + entry*0x48`) and `0x61E920`. When `flags` omits `0x10000` (as from `sDoorLoad`, `0x20001`) and `cScene+0x08 == room`, `0x61E39C` takes the same-room fast path (`0x61E6C2` → `0x61ED50`) without calling `0x61E0F0` at `0x61E576`. `0x61ED50` checks only `entry < 16`, and an entry past the room's count later ends the game in the fatal routine `0x401F50` ("array index out of range").

The loader checks the target in three places (debug mode only):
1. **The room.** `sRoomControl::changeRoom` (`0x610C60`) converts `room` with `0x61FF70` and asserts `id <= 0xAE`: the 175 slots of `tr`, `sh`, `dm`, `ch`, `bt` and `pl`. The slots after them (`dt`, `ds`, `dd`, `dc`, `dp`) are cutscene stages. 16 of the 175 have no `arc\scene\<room>.arc`, and loading one fails (`0x61B8E0` asserts on the missing scene). `RequestRoomWarp` rejects canonical rooms `>= 175`, then resolves the active `bgchange` variant and checks `WarpRoomProblem` against it (catching stub variants such as `tr03` → `tr14`, which has no `tr14.arc`), logging `debug: warp to <room>:<entry> [(variant <v>)] skipped (...)`. A variant id is first replaced with its base room ([Variant ids](#variant-ids-83)). `warp=` / `warp_list` entries are checked when `enhanced-debug.ini` is read; a bad `warp_list` entry is logged and skipped. The menu lists base rooms that pass so they stay selectable as flags change, and shows when the active variant is unavailable.
2. **Before the request.** `RequestRoomWarp` resolves the active `bgchange` variant via `0x61FE90` under SEH (checking `*0xDCFFFC`, `+0x28` → `+0x04`, and `*0xDCC014` are non-null) and reads the resolved room's count from `nativePC\scene\<resolved>.bscn` in the mods ([Loader § Mods](Loader.md#mods)) or in the game folder (`scene_format.h`, a minimal XFS reader). An entry the resolved room doesn't have is logged and replaced with 0 before calling `sDoorLoad::request` (`0x552AE0`) with the canonical `room`. Using the resolved variant handles expanded variants (`tr07` has 3, `tr1f` 5; `sh07` has 4, `sh20` 6) as well as shrunk variants (`bt02` has 7, `bt06` 2) on `0x61E2C0`'s same-room fast path. The Room jump menu displays and validates against the active variant via `ResolveRoomVariant`.
3. **In the transition.** The call at `0x61E576` goes through a hook. Once the target scene is loaded, if the entry is ≥ `scene+0x9F24`, the hook sets the transition's entry argument to 0 and logs `entry N out of range for <room> (M entries in the loaded scene); using entry 0`. The argument is on the stack at `0x2C` above the stack pointer after the prologue. The hook checks its return address (`0x61E57B`) before writing it, and reads under SEH. This acts as a safety net for cross-room transitions (for example when a mod's `.bscn` differs). It was verified (before #109, through the old `biorand\` overlay) with a fake `biorand\scene\tr05.bscn` that claims 6 entries: `warp=tr05:3` passed the first check and was caught by this one.

## Research: is there a built-in debug menu?

**No.** Nothing is left that can be re-enabled.

| Lead | What it is |
|------|------------|
| `sGameTool` (DTI `0xDCBDF8`, size 0x20, vtable `0xCB4CB4`) | Live. sGameMain init creates it (`0x67B1B7` / `0x401FE0`) and stores it in `sGameMain+0x2823C` (`mpTool`); the instance is also at `*(0xE2D87C)`. **Every virtual is a shared empty stub** (`0x9E2AC0 ret`, `0x727270 ret 4`, `0x415550 ret 8`, `0xAEF2D0 ret 0xC`). The menu body was stripped. |
| `sTool`, `sToolBase`, `sSkeletonTool` | Same empty shells. |
| `DEVELOP` (`0xCB4A4C`) | Memory-allocator category name (list filled at `0x67D300`). |
| `Item::GROUP_DEVELOP` (`0xD1E054`) | No references. |
| `mDebugFlags` / `mDebugView` / `mDebugZview` / `mDebug` / `mDevelopDraw*` | Reflection property names, not menu entries. |
| `MapSelect` / `<BTN MapSelect>` | Map-screen button guide (floor selection, table `0xCE1780`). |
| `cDebugMoviePlayer` | Movie-player helper. |

### `sGameTool` slots the engine still calls every frame

| Slot | Args | Call site | Thread / context |
|------|------|-----------|------------------|
| +0x24 `move()` | none (thiscall) | `sGameMain::frame` `0x67CD00` at `0x67CD37` | game thread; **used by the debug menu** |
| +0x28 `draw(cDraw*)` | 1 stack, `ret 4` | `sRender::draw` `0x7227E0` at `0x722A34` | inside the `"SysMenu"` draw layer, between sPrimitive begin and end; sPrimitive at `*(0xE2E6D0)`. Records into the `cDraw` at `sRender+0x138` |
| +0x18 | none | `0x67CEE8` (late frame) | |
| +0x14 | none | `0x67D0E3` | |
| +0x1C | 1 | `0x67BFCD` | |
| +0x20 | 2 | `0x67BDDB` | |

### Other drawing leads

* **Game UI:** `rGUI` / `uGUI*`, `cGUIObjText` / `cGUIInstText`, font `ui\00_font\font_eng` (`.gfd`), text from `.gmd`. Arbitrary text needs a custom `.gui` layout.
* **Stock messages:** `0x5D5060(this=*(0xE2DAA4), msgId, 0)`. Yes/no prompt: `0x5D4FE0(0x1D, 0x1E|0x22, 0)`.
* **Debug font:** `system\texture\sysfont_AM_NOMIP` is still loaded by sScene (`sScene+0x2E0`, `0x7FF4A0`). No print routine using it was found.
* **Present:** called from `sRender::flip` `0x7201B0` at `0x720301` on the main thread, after waiting on `sRender+0xD4`, so the render thread is idle. A second Present is at `0x722D78`. The render thread (`0x723060`) runs Begin/EndScene in `0x7205C0`; don't hook EndScene.

### Other addresses

* Room phases (`sRoomControl` at `*(0xDCBEB4)`; current `+0xCC`, pending `+0xD0`; push `0x610E00`, pop `0x610DF0`; ids from the table at `0xDAEEE0`): 0 Init, 1 Main, 2 Message, 3 MessageImm, 4 DoorLoad, 5 SubScreen, 6 Save, 7 UpCut, 8 Option, 9 Change, 10 EventDemo, 11 Map, 12 Movie, 13 Event, 14 Dead, …
* Typewriter opcode `save_point` (`0x51`, `0x57A9D0`): it checks for an Ink Ribbon (item `0x37`, `0x4DB130`), shows message `0xC`, then sets `sSaveManager+0x28` and pushes phase 6.
* Muteki opcodes: `PlayerMutekiSet` `0x117`, `PlayerMutekiReset` `0x118`. Unit flags at `unit+0x68C4`, lock at `unit+0x67A0`.
* Character id: `0x522AF0` (`__thiscall` on a unit). `0x4DC8B0 __thiscall(sItem*, charId)` returns the bag: ids 1–3 give `+0x20`, ids 5 and 7 give `+0x60`.
* Two-slot filler: the game's add function wrote `180` with count **1** (not 0), and the editor does the same.
