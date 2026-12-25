# Door Target Patching

> [!NOTE]
> **Verification status (Jan 28 2025 build, `MasterRelease Jan 28 2025 16:45:59`, base `0x400000`, no ASLR)**: All script opcodes, `.arc` duplications, `.bds2`/`.bscn`/`bgchange.bct2` formats, and byte-clean `.arc` rebuilds are verified statically against the shipped game files and `IntelOrca.Biohazard.Mt.EventScript` ([biohazard-utils#13](https://github.com/biorand/biohazard-utils/pull/13), follow-up [biohazard-utils#16](https://github.com/biorand/biohazard-utils/pull/16)). **In-game:** the door randomizers patched scripts were verified in game ([#32](https://github.com/biorand/re0/issues/32)): within and across stages, `bgchange` variants, paired returns, coop partner, solo, save/load. See [Graph Design § Verified in game](Graph-Design.md#verified-in-game). **Sealing a door** (§ 10) is checked statically only and still needs an in-game check.

---

## 1. Which `.bes2` copy the engine loads

The engine loads `.bes2` room scripts (`rEventScript`, type hash `0x714EC77C`) **exclusively from `nativePC/arc/scene/<room>.arc`** (`event\<canonicalStem>`), **never** from loose `nativePC/event/*.bes2`:

* As established in [Game Data Layout § Loose files vs arc contents](Game-Data-Layout.md#loose-files-vs-arc-contents-answered-biorandre07) (`biorand/re0#7`), `sResource::create` (`0x74D5E0`) registers every `.arc` entry via `sResource::getOrCreate` (`0x74F620`) when `arc\scene\<room>.arc` loads, and returns the already-registered resource without ever probing loose `nativePC/event/*.bes2`.
* Across all **2,903** `.arc` archives in `nativePC/` (**2,728** under `nativePC/arc/` and **175** under `nativePC/sa/`), `.bes2` files exist **only** inside `nativePC/arc/scene/*.arc` (**218** entries across **159** gameplay scene archives: **159** main-game + **59** Leech Hunter `*b.bes2`). All **152** unique `.bes2` scripts (`109` main-game + `43` Leech Hunter) are byte-identical between `nativePC/event/*.bes2` and `nativePC/arc/scene/*.arc`.
* **Overlay delivery ([Loader](Loader.md))**: Patch the `.bes2` entry inside the scene `.arc` via `ArcFile.Builder` (keeping all untouched entries' compressed streams byte-identical) and write the rebuilt archive to `nativePC/arc/scene/<room>.arc` in the mod (`mods/biorand.zip`, see [Loader § Mods](Loader.md#mods)). Loose `nativePC\event\*.bes2` files are ignored.

---

## 2. Engine door transition call chain (`re0hd.exe`)

1. **Trigger evaluation (`0x568270`, `cRoomPhaseMain` `0x608AD0`)**: Scans `.bes2` triggers against the condition table (`0xD97368`). Interaction triggers (`cond=31` `DoorInteract` `0x566790`, `cond=2` `ExamineZone` `0x564070`, `cond=8` `UseItemInZone` `0x564840`) check `*b.evc2` against the focused player (`sPlayer +0x2C`), whereas `cond=30` `HookshotZone` (`0x566600`) checks `*c.evc2` (camera zone slot `1` via `0x53FAA0(scene, pos, 1)`), walk-through `cond=4` (`0x564200`) checks `*b.evc2` with `p2 = 0x20000` (controlled) or `0x30000` (partner), and `cond=6` (`0x564620`) fires on room entry (`mEntry` index). See [Room Script Format](Room-Script-Format.md) §7 and [biohazard-utils#19](https://github.com/biorand/biohazard-utils/pull/19).
2. **Door opcode handlers (`0xCD57D8`)**:
   * `0x038 door` (`0x579010`, `U2U1U2U2`, 9 bytes) — **245** main-game + **93** Leech Hunter instances
   * `0x039 door_camera` (`0x5790D0`, `U2U1U2U2U2`, 11 bytes) — **3** main-game instances (all in `tr0f.bes2`)
   * `0x0CD door_no_fade_out` (`0x56FD10`, `U2U1U2U2`, 9 bytes) — **1** main-game instance (`tr06.bes2` `0x022F` Hookshot → `tr0e:1`)
   * `0x061 UpCutDoor` (`0x57BA40`, 12 bytes) / `0x062 UpCutDoor_Camera` (`0x57BCE0`, 14 bytes) — **0** shipped instances
   * `0x12B DoorCancel` (`0x575660`, 2 bytes)
3. **`sDoorLoad::request` (`0x552AE0`) → `sDoorLoad::start` (`0x552B50`)**: Stores `targetRoomId` (`+0x20`), `targetEntry` (`+0x24`), `doorModelId` (`+0x34`), `doorDir` (`+0x38`), and fade flag (`+0x41`), clears transition phase (`+0x44`), and switches `sRoomControl` (`0xDCBEB4`) to room phase `4` (`DoorLoad`).
4. **Door cutscene & room commit**: `sDoorLoad` (`0xDCBEB8`, update `0x552300`) plays `door\scene\d%02x%d` (`0xCD31A8`) from `nativePC/arc/game/d/d%02x.arc`, then calls the door thunk `0x552720` (the sole caller of `changeRoom`), which invokes `sRoomControl::changeRoom(room, entry, flags)` (`0x610C60`, `flags = 0x20001`).
5. **`sSceneInfo` transition (`0x61E2C0`, `0xDCBF40`)**: Resolves any `bgchange.bct2` variant for `room`, loads the destination stage/scene/room arcs via `g_StageBaseRoomIndex` (`0xDB0B70`) and `g_SceneScriptNames` (`0xD98720`), places the entering player at `mEntry[entry]` (`0x61ED50`, asserts `entry < 16`), and automatically carries a following partner (`sPlayer +0x40` follow flag) to the entry's partner spot.
   * **Cross-stage transitions need no extra opcodes**: Vanilla pure-`door` opcodes cross stage boundaries directly (`sh06 ↔ dm04`, `sh07 ↔ ch00`, `sh1e ↔ pl19`).

---

## 3. `.bes2` door operand encoding and relocation

All `.bes2` fields are **big-endian**:

| Byte offset | Type | Field | Notes |
|---|---|---|---|
| `+0x00` | `u16` | `opcode` | `0x0038` (`door`), `0x0039` (`door_camera`), `0x00CD` (`door_no_fade_out`) |
| `+0x02` | `u16` | `targetRoomId` | Canonical base room ID (`0..174`); never a variant ID |
| `+0x04` | `u8` | `targetEntry` | Destination `mEntry` index (`0..9` in shipped rooms; engine asserts `< 16`) |
| `+0x05` | `u16` | `doorModelId` | `0..121` (`d%02x.arc`); `0` = no door model (fades, vents, gondolas, crash) |
| `+0x07` | `u16` | `doorDir` | `0` or `1` (`door\scene\d%02x%d`) |
| `+0x09` | `u16` | `cameraCut` | `door_camera` (`0x039`) only; initial camera cut in destination room |

* **In-place target patching**: Modifying only `targetRoomId` (`+0x02..+0x03`) and `targetEntry` (`+0x04`) edits at most **3 bytes** and preserves instruction length, trigger offsets, and branch offsets.
* **Opcode conversion (`door` ↔ `door_camera`)**: Changes instruction size by `±2` bytes, shifting all subsequent trigger `codeOffset`s (`+0x10` table) and `jmp`/`je`/`jl`/`jg`/`loop`/`loopReg`/`gosub`/`SubItemJp`/`wait_movie`/`wait_cancel`/`EventExec` targets. Always use `EventScriptFile.Builder.PatchDoor` / `ReplaceInstruction` so all trigger and branch references relocate automatically.

---

## 4. `.bds2` door scenes and model/direction rules

* All **179** `.bds2` (`rDoorScene`, `0x01F28535`) files live inside the **90** `nativePC/arc/game/d/d*.arc` archives (`door\scene\d%02x%d`, `0` loose files). Every `.bds2` file is **2,536 bytes** (XFS v15.0) and stores camera, lighting, fog, and SE timing — **no room IDs or door links**.
* **Preserve the source door's `(doorModelId, doorDir)`**: Keeping the original `(doorModelId, doorDir)` when rewiring ensures the door-opening animation matches the physical door mesh the player just interacted with.
* **`doorModelId == 0` has only `dir == 0`**: `d00.arc` contains only `door\scene\d000` (no `d001`). Every other `d*.arc` (89 archives) contains both `dXX0` and `dXX1`. Five main-game door opcodes use `model = 0, dir = 0`: `tr00` `0x01F2`, `dm0b` `0x023B`, `pl0b` `0x0575` & `0x05DF`, and `pl20` `0x0114`.

---

## 5. Destination spawn, orientation, camera, and partner placement (`.bscn` `mEntry`)

Each room's `.bscn` (`rSceneInfo`, `0x0B2FACE7`) contains an `mEntry` array (XFS class `0x42890DA7`) of **1 to 10** spawn records (max `10` in `sh00`; engine `0x61ED50` asserts `entry < 16`). Each `mEntry[i]` stores three `(trans, rot)` pairs:

* **Slot `0` (`trans0`, `rot0`)**: Entering / controlled character position and facing.
* **Slot `1` (`trans1`, `rot1`)**: Alternate/side offset (used when another character already stands on slot 0/2).
* **Slot `2` (`trans2`, `rot2`)**: Following partner offset (matches `trans0` in 215 of 456 shipped `mEntry` records; shifted beside/behind in the remaining 241).

At runtime the game copies the entries into the room's scene object: count at `scene+0x9F24` (from `rSceneInfo+0xA0`), entries at `+0x9AA4`. An index past the count crashes the game in a later bounds check. See [Debug Menu § Entry points](Debug-Menu.md#entry-points-71).

**Placement rules for rewiring:**

1. **Always target a real door `mEntry` index** (never demo-only indices where `trans0 == (0, 0, -0.0)`, such as `tr02:5`, `tr06:3`, `tr07:2`, `tr0f:3..4`, or `sh00:9`).
2. **Partner/co-op follow works automatically**: When `sPlayer +0x40` is set (TEAM mode, no `TraceOff`), `sSceneInfo` (`0x61E2C0`) moves the partner along to the destination `mEntry` automatically.
3. **`bt02` variant `mEntry` truncation hazard**: `bt02.bscn` has 7 entries (`0..6`), while its `bgchange.bct2` variants have fewer: `bt08` (`flag 247`) has 4 (`0..3`), `bt07` (`flag 243`) has 3 (`0..2`), and `bt06` (`flag 242`) has only **2 (`0..1`)**. Rewiring a door to `bt02:2` when `bt06` is active (or `bt02:3` when `bt06`/`bt07` is active) exceeds the variant's `mEntry` count.

---

## 6. `bgchange.bct2` variant `.arc` duplication (which `.arc`s to replace)

`scene\bgchange` (`0x405FF76E`, 376 bytes, in `nativePC/arc/game_systems/resident.arc`, byte-identical to loose `nativePC/scene/bgchange.bct2`) defines dynamic variant rooms for 38 base rooms (53 flag rules; 4 empty entries `ch02`, `ch04`, `ch07`, `pl0b`; 1 shadow-only stub `tr03 -> tr14` without a `scene/tr14.arc`).

Each variant's `nativePC/arc/scene/<variant>.arc` packs **its own duplicate copy** of `event\<canonicalBase>`. Therefore, patching any of the **33** main-game canonical scripts below **must** patch and deploy **all** scene `.arc`s that contain it (**50** extra main-game `.arc`s; Leech Hunter has **10** `*b.bes2` scripts duplicated across **16** extra `.arc`s):

| Canonical script | All `nativePC/arc/scene/*.arc` files containing `event\<stem>.bes2` |
|---|---|
| `bt00` | `bt00.arc`, `bt05.arc` |
| `bt02` | `bt02.arc`, `bt06.arc`, `bt07.arc`, `bt08.arc` |
| `ch00` | `ch00.arc`, `ch10.arc` |
| `ch01` | `ch01.arc`, `ch11.arc`, `ch1f.arc` |
| `ch03` | `ch03.arc`, `ch13.arc`, `ch14.arc`, `ch15.arc` |
| `ch05` | `ch05.arc`, `ch17.arc`, `ch18.arc`, `ch19.arc` |
| `ch0b` | `ch0b.arc`, `ch1b.arc` |
| `ch0c` | `ch0c.arc`, `ch1c.arc`, `ch1d.arc` |
| `dm02` | `dm02.arc`, `dm0c.arc` (+ `dm02b`) |
| `pl01` | `pl01.arc`, `pl1a.arc` |
| `pl0d` | `pl0d.arc`, `pl1b.arc` |
| `pl11` | `pl11.arc`, `pl1d.arc` |
| `pl14` | `pl14.arc`, `pl1e.arc` |
| `pl16` | `pl16.arc`, `pl1f.arc` |
| `sh00` | `sh00.arc`, `sh0a.arc`, `sh29.arc` (+ `sh00b`) |
| `sh07` | `sh07.arc`, `sh20.arc` (+ `sh07b`) |
| `sh0b` | `sh0b.arc`, `sh22.arc`, `sh23.arc`, `sh24.arc` (+ `sh0bb`) |
| `sh0e` | `sh0e.arc`, `sh2e.arc`, `sh30.arc`, `sh31.arc` (+ `sh0eb`) |
| `sh0f` | `sh0f.arc`, `sh25.arc` (+ `sh0fb`) |
| `sh13` | `sh13.arc`, `sh26.arc` (+ `sh13b`) |
| `sh1c` | `sh1c.arc`, `sh27.arc` (+ `sh1cb`) |
| `sh1d` | `sh1d.arc`, `sh2a.arc`, `sh2f.arc` (+ `sh1db`) |
| `sh1e` | `sh1e.arc`, `sh28.arc` (+ `sh1eb`) |
| `tr02` | `tr02.arc`, `tr10.arc`, `tr1b.arc` |
| `tr04` | `tr04.arc`, `tr1c.arc` |
| `tr05` | `tr05.arc`, `tr1d.arc` |
| `tr06` | `tr06.arc`, `tr1e.arc` |
| `tr07` | `tr07.arc`, `tr1f.arc` |
| `tr08` | `tr08.arc`, `tr15.arc`, `tr22.arc` |
| `tr0a` | `tr0a.arc`, `tr1a.arc` |
| `tr0b` | `tr0b.arc`, `tr16.arc` |
| `tr0c` | `tr0c.arc`, `tr18.arc`, `tr20.arc` |
| `tr0f` | `tr0f.arc`, `tr21.arc` |

Use `EventScriptSceneArc.PatchScriptInAllSceneArcs(sceneArcDir, stem, ...)` (or `FindSceneArcsContainingScript`) to discover every archive sharing a script, verify byte-identity across all copies, and update every sharing archive in one call.

---

## 7. Script edge cases & whether a `changeRoom` hook is needed

### Edge cases verified across all 249 main-game / 93 Leech Hunter door opcodes

1. **4 multi-opcode logical doors (`249` opcodes vs `245` logical doors)**:
   * `ch00 → ch20:0` (`0x0224`, `0x0253`) — first-use vs already-called elevator branch
   * `ch04 → ch20:0` (`0x01C2`, `0x01DF`) — elevator wait branch vs immediate branch
   * `pl0b → pl11:0` (`0x0575`, `0x05DF`) — normal gondola cutscene vs `wait_movie` skip branch
   * `tr0f → tr11:0` (`0x0193`, `0x01FF`, both `door_camera cut=0`) — post-cutscene vs first-use ladder branch
   * **Rule**: Always patch **all** matching opcodes for a logical door (`Builder.PatchDoorsByTarget`), never just `First()`.
2. **4 multi-destination triggers**:
   * `ch0c T01` (`ch03:1` / `bt00:0`), `ch20 T01` (`cond=6` elevator auto-exit `ch04:0` / `ch00:2`), `pl19 T02` (`sh1e:1` / `bt01:1` / `bt02:3` / `pl00:0`), `sh07 T04` (`sh1d:2` / `sh1c:2`).
   * **Rule**: Identify doors by `(targetRoomId, targetEntry)` or exact instruction offset, never by trigger index alone.
3. **3 intra-room doors**:
   * `ch00 → ch00:4` (`T06`/`T09`, iron gate), `ch05 → ch05:3` (`T03`/`T04`, control cage door), `ch06 → ch06:2` (`T07`, gas chamber door).
4. **`door_camera` camera cut bounds (`tr0f`)**:
   * `tr0f` `0x011C` (`tr0f → tr11:1`, Ice Pick pantry under the roof) uses `door_camera cut=4`. Destination rooms with fewer than 5 cameras (e.g. `tr04`, `tr05`, `tr0d` have 2 cameras; `tr06`, `tr07`, `tr0e` have 4) cannot display cut `4`: clear the camera cut (`door_camera` → `door`, `clearCameraCut: true`) when rewiring `0x011C` to an arbitrary room. Conversely, rewiring another door *to* `tr11:1` may benefit from `cameraCut: 4` (needs in-game check).
5. **Pre-door cutscene/display-off preludes**:
   * 28 door triggers run display, pause, or fade opcodes (`scene_disp_off`, `PlayerPause`, `CharPause`, `ControlPause`, `BgSePause`, `FadeOut_Wait`, `anim_stop`) before executing `door`.
   * Several of them (such as `tr01 T01`, `tr06 T02`, `tr07 T01`, `tr07 T02`, `tr00 T02`, `sh1f T04`, `dm04 T08`, `pl20 T04`, `pl21 T02`) leave `scene_disp_off`, pause, or `BgSePause` active across the `door` opcode; e.g. `tr08 T11` (`cond=6`), `dm05 T05` (`cond=6`), and `sh1e T01` (`cond=11`) run matching `PlayerContinue`/`scene_disp_on`/`ControlContinue` sequences on arrival, while `tr07 T01 → tr06:1` has no `cond=6` trigger on `tr06` entry `1` (relying on room reload). Pending Windows verification, if rewiring a first-visit prelude door leaves the screen black or audio/controls paused in an arbitrary room, bypass the pre-door prelude ops when patching.
6. **Locked doors & partner/co-op scripts**:
   * Lock checks (`ResFlag`, `item_check`, `key_check`, `item_sub`, `UseKey`, `FlagSet`) run before `door` and continue to work when `door` operands are patched (the randomizer's graph/lock planner must reconcile shared flags if locks themselves are moved).
   * 29 door triggers invoke partner/co-op opcodes (`TraceOff`, `TraceOn`, `SubAreaCheck`, `CharChange2`, `SubDelete`, `SubMove`, `InRoomCheck`).
   * **Orphaned Leech Hunter doors**: 4 Leech Hunter scripts (`sh07b` `0x018E`, `sh11b` `0x0160`, `sh1db` `0x01DC`, `sh1eb` `0x0134`) leave unreachable dead-code `door` blocks after deleting their trigger entries for closed-off exits.

### Is a `changeRoom` hook needed?

**No.** Static `.bes2` patching inside overlay `arc/scene/*.arc` files handles **100%** of the 245 main-game logical doors (249 door opcodes) and 93 Leech Hunter doors. A runtime hook on `sDoorLoad::start` (`0x552B50`) or `sRoomControl::changeRoom` (`0x610C60`) is only needed for debug room-warping or altering non-door transitions (such as the hardcoded New Game spawn `tr07:1`).

---

## 8. Library API (`IntelOrca.Biohazard.Mt.EventScript`)

Implemented in [biohazard-utils#13](https://github.com/biorand/biohazard-utils/pull/13) and follow-up [biohazard-utils#16](https://github.com/biorand/biohazard-utils/pull/16):

```csharp
var oldTarget = new EventScriptDoorTarget(5, 0); // tr05:0
var newTarget = new EventScriptDoorTarget(4, 0); // tr04:0

// Finds tr02.arc, tr10.arc, and tr1b.arc, verifies their event\tr02.bes2 copies
// are byte-identical, patches once, stages temp files, and emits rebuilt ARCs
// to a separate overlay folder (rejects overwriting sceneArcDir in place):
EventScriptSceneArc.PatchScriptInAllSceneArcs(sceneArcDir, "tr02", overlaySceneArcDir, builder =>
{
    builder.PatchDoorsByTarget(oldTarget, newTarget);
});
```

* **Batch patching by original offsets (`PatchDoorsAtOffsets`)**: `Builder.PatchDoorAtOffset` resolves `offset` against the builder's current layout (`ComputeInstructionOffsets()`), so sequential `door` ↔ `door_camera` conversions shift subsequent offsets by ±2 bytes. Pass a map of original file offsets to `PatchDoorsAtOffsets` (`EventScriptDoorPatch` or `EventScriptDoorTarget`) so all instructions are resolved before any mutation is applied; set `EventScriptDoorPatch.ExpectedTarget` so stale offsets fail atomically with offset plus expected and actual targets before any door is modified.
* **Per-target camera-cut control (`EventScriptDoorPatch` + `PatchDoors`)**: Remapping a `door_camera` without clearing or overriding `CameraCut` keeps its old camera cut index (notably `tr0f.bes2` `0x011C` `tr0f → tr11:1`, `cut=4`, whereas `0x0193` and `0x01FF` `tr11:0` use `cut=0`). Use `EventScriptDoorPatch` with `PatchDoors(IReadOnlyDictionary<EventScriptDoorTarget, EventScriptDoorPatch>)` for per-target `ClearCameraCut`, `CameraCut`, `DoorModelId`, or `DoorDirection` overrides, or pass `clearCameraCut: true` to clear globally.

---

## 9. Windows in-game overlay verification

> [!IMPORTANT]
> The checks below must be run on Windows against a Steam Jan 28 2025 installation with `dinput8.dll` installed in the game folder ([Loader](Loader.md)).

**Result ([#32](https://github.com/biorand/re0/issues/32)):** done with door randomizer seeds rather than the hand-made patches below. Static `.bes2` patching in overlay `arc/scene/*.arc` is enough: the game loads the overlay copy for the base room and for its `bgchange` variant (`sh00`/`sh29`, `sh0b`/`sh24`, `sh13`/`sh26`), the door animation is the source door's `(doorModelId, doorDir)`, and the player and a following partner are placed at the target `mEntry` (§ 5) with no `changeRoom` hook. Details: [Graph Design § Verified in game](Graph-Design.md#verified-in-game).

**`.bscn` `mEntry` in the file:** each `(trans, rot)` pair is `0x20` bytes: `float trans[3]`, `u32 1`, `float rot[3]`, `u32`. An entry is three pairs (`0x60` bytes). The entries are the last `mpArray` elements in the file; for example `sh00.bscn` entry 0 starts at `0x2849` with `trans0 = (1516, 0, 909)`. `rot.y` is in radians. In game the heading (yaw, see [Loader](Loader.md)) is `-rot0.y`, and the room's world offset is added to `trans` (for `sh00`/`sh29`: `x + 1850`, `y + 300`, `z + 2900`). The door an entry belongs to is behind the player on arrival (heading + 180°).

### Test 1 — Clean zero-prelude door rewire (`tr02 → tr05:0` redirected to `tr04:0` Save Room, or `sh00:0` for cross-stage)

1. Using `EventScriptSceneArc` against vanilla `nativePC\arc\scene\{tr02,tr10,tr1b}.arc`, patch `targetRoomId = 5, targetEntry = 0` (`tr02.bes2` offset `0x03CF`, T05) → `targetRoomId = 4, targetEntry = 0` (Cabin Save Room `tr04:0`, or `36, 0` for cross-stage `sh00:0`).
2. Write the rebuilt archives to a folder mod ([Loader § Mods](Loader.md#mods)), for example `<game>\mods\door-test\`:
   * `<game>\mods\door-test\nativePC\arc\scene\tr02.arc`
   * `<game>\mods\door-test\nativePC\arc\scene\tr10.arc`
   * `<game>\mods\door-test\nativePC\arc\scene\tr1b.arc`
3. Boot `re0hd.exe` with `dinput8.dll` and play/load into `tr02` (Car 101–102 Corridor, two rooms ahead of the `tr07` New Game start).
4. Interact with the **Passenger Cabin 102** door (unlocked second cabin door on the corridor wall, `T05`, zone `4`).
5. **Expected**:
   * `enhanced.log` contains `GetFileAttributesA ...\nativePC\arc\scene\tr02.arc -> overlay ...\mods\door-test\nativePC\arc\scene\tr02.arc` and `redirect ...\nativePC\arc\scene\tr02.arc -> ...\mods\door-test\nativePC\arc\scene\tr02.arc`.
   * The door animation (`d0c.arc` / `d0c0.bds2`) plays normally and Rebecca spawns in `tr04` Save Room at `mEntry[0]` `(229, 0, 188)` (or `sh00` Main Hall at `mEntry[0]` `(1516, 0, 909)`), with working camera, collision, controls, and active doors (`tr04 → tr02:3` back to Car 101–102).

### Test 2 — Immediate New Game first door (`tr07 → tr06:1` redirected to `tr05:0`, validating the `Flag 73` prelude)

1. Patch `targetRoomId = 6, targetEntry = 1` (`tr07.bes2` offset `0x0120`, T01) → `targetRoomId = 5, targetEntry = 0` (`tr05:0`) in `<game>\mods\door-test\nativePC\arc\scene\tr07.arc` and `<game>\mods\door-test\nativePC\arc\scene\tr1f.arc`.
2. Start a **New Game** on Normal, walk directly to the front door of Dining Car 1F (`tr07` zone `0`, leading forward), and open it.
3. **Expected**:
   * `enhanced.log` logs the redirect of `arc\scene\tr07.arc`.
   * The transition loads `tr05` (`mEntry[0]`) instead of `tr06`.
   * Observe whether leaving `tr07` T01's `Flag 73 == 0` prelude (`PlayerPause`, `CharPause`, `FadeOut_Wait 0.5`, `scene_disp_off`) intact produces a clean arrival in `tr05` (confirming `changeRoom` resets display/pause state automatically) or leaves display/controls paused (requiring prelude bypass on unguarded `door` rewiring).

---

## 10. Sealing a door

The door randomizer ([Graph Design](Graph-Design.md) § Door randomization, [#101](https://github.com/biorand/re0/issues/101)) leaves some doors with nowhere to go in a seed. Such a door is **sealed**: examining it shows the game's common "It is locked." message and nothing else.

> [!WARNING]
> **Not verified in game yet.** Everything below is checked statically against the shipped files of the Jan 28 2025 build. What to check in game is listed in [Graph Design § Verified in game](Graph-Design.md#verified-in-game).

### Method

1. The sealed door must be run by **exactly one trigger**, with condition `31` (`DoorInteract`, the player examines the door), and that trigger must reach **no other door** (`EventScriptFile.Builder.FindDoorsReachableFromTrigger`). Every slot the door randomizer can seal satisfies this (game-data test `Slots_RunByOneExaminedTrigger_LockedAsInTheTable`); the patcher throws otherwise.
2. Two instructions are **appended** at the end of the bytecode:

   ```text
   mes_common 14, 0   ; 0x033, U1U1: 00 33 0E 00
   exit               ; 0x005
   ```

3. The trigger's code offset (`+0x04` of its 16-byte entry in the trigger table) is pointed at the `mes_common`.

Nothing else changes: the door's own opcode and every other instruction stay at their offsets (appending moves nothing), the header and the trigger count are unchanged, and only the 4 code-offset bytes of the sealed door's trigger differ in the existing bytes. Key checks, `UseKey`, flag writes and the door animation of the old trigger body no longer run, so a sealed locked door never asks for its key. Retargeted doors in the same script are patched as before (§ 3); the message block is added once per script, whatever the number of sealed doors in it.

### Why `mes_common 14`

* `mes_common` (`0x033`, handler `0x578580`, signature `U1U1`) shows a message from `message_commonmsg` instead of the room's own message file (`mes`, `0x031`, handler `0x5780B0`). The common message file is `message\message_commonmsg_<lang>` (`.gmd`) in `nativePC/arc/message/msg_<lang>.arc`, 153 messages in every language.
* Message **14** is the plain lock message in all 8 languages: `<CNTR>It is locked.` (eng), `C'est fermé.` (fre), `Verschlossen.` (ger), `È chiusa.` (ita), `No se puede abrir.` (spa), `カギが掛かっている` (jpn), `锁住了。` (chS), `鎖住了。` (chT).
* Vanilla scripts only use `mes_common 16, 0` (the "You don't seem to need this key anymore. Throw it away?" prompt after a key's last use), 9 times: `ch04` `0x34D`, `sh01` `0x28A`, `sh0c` `0x289`, `sh15` `0x22A`, `tr02` `0x34C`, `tr07` `0x227`, `tr0c` `0x14C`, and the Leech Hunter `sh01b` `0x1F5`, `sh0cb` `0x204`. So the opcode works from a door trigger, and the second operand is `0` in every use. Message 14 itself is not used by any script; vanilla locked doors show their room's own line with `mesSE`. A generic message that any room can show is what a sealed door needs, since it is in a room whose own text has no line for it.
* A trigger with code offset `0` is disabled ([Room Script Format](Room-Script-Format.md)), which would also make the door do nothing, but silently: the player could not tell a sealed door from scenery. Showing a message keeps the door examinable.

Library: `DoorScriptPatcher.Patch` (`src/BioRand.RE0/Mod/DoorScriptPatcher.cs`) does all of this with `EventScriptFile.Builder` (`EventScriptBuilderInstruction.Create(EventScriptOpcode.mes_common, (byte)14, (byte)0)`, `trigger.Target = message`). Unit test: `DoorScriptPatcherTests.Patch_SealedDoor_PointsItsTriggerAtTheLockedMessage`; game-data test: `DoorGameDataTests.PatchedSceneArcs_OnlyChangeDoorTargetsAndSealedTriggers`.
