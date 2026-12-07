# Room Script Format

All `re0hd.exe` addresses below assume the **Jan 28 2025** Steam build (`MasterRelease Jan 28 2025 16:45:59`, 32-bit x86, image base `0x400000`, no ASLR).

## 1. Where scripts and door data live

Both `nativePC/event/*.bes2` and `nativePC/arc/scene/*.arc` contain the **exact same** 152 unique `.bes2` room scripts (`0` byte differences across all 152 scripts). Room scene archives duplicate 43 shared scripts across variant room IDs (`218` ARC entries for `152` unique scripts).

| Extension | Resource type | Type hash | Inside `.arc` | Loose in `nativePC/` | Unique | Diffs | Role |
|-----------|--------------|-----------|---------------|----------------------|--------|-------|------|
| `.bes2` | `rEventScript` | `0x714EC77C` | 218 (`arc/scene/*.arc`) | 152 (`event/*.bes2`) | 152 | 0 | Room event/door bytecode scripts (109 main game + 43 Leech Hunter `*b.bes2`) |
| `.bds2` | `rDoorScene` | `0x01F28535` | 179 (`arc/game/d/d*.arc`) | 0 | 179 | — | Door transition animation camera, lighting, fog, and SE timing (XFS v15.0) |
| `.evc2` | `rEventCollision` | `0x2B399B97` | 530 (`arc/scene/*.arc`) | 550 (`scene/event/*.evc2`) | 550 | 0 | Trigger volume triangle meshes (`b`/`c`/`d`/`f` suffixes; 20 loose-only unused) |
| `.mloc` | `rMapLocate` | `0x44C8AC26` | 175 (`arc/map/maploc.arc`) | 0 | 175 | — | Per-camera-cut map floor IDs |
| `.bscn` | `rSceneInfo` | `0x0B2FACE7` | 220 (`arc/scene/*.arc`) | 220 (`scene/*.bscn`) | 220 | 0 | Scene cameras, `mEntry` spawn points, shadows, sound tables (XFS v15.1) |
| `.bct2` | `rBgChangeTable` | `0x405FF76E` | 1 (`arc/game_systems/resident.arc`) | 1 (`scene/bgchange.bct2`) | 1 | 0 | Dynamic room variant override table (38 rooms) |

* **109 main-game `.bes2` scripts**: `tr` (17), `sh` (31), `dm` (12), `ch` (17), `bt` (5), `pl` (27). Together they contain **249** door opcode instances representing **245** logical door links across 108 rooms (`pl18` Helipad has 0 outgoing doors).
* **43 Leech Hunter `.bes2` scripts** (`sh*b.bes2` and `dm*b.bes2`): separate scripts packed into the `sh*`/`dm*` scene archives (e.g. `sh00.arc` carries both `event\sh00` and `event\sh00b`), containing 93 door opcode instances.
* **61 demo/cutscene `.arc` files** (`dc*`, `dd*`, `dp*`, `ds*`, `dt*`) contain a `.bscn` scene file and no `.bes2`.

---

## 2. Scene-to-script and stage tables (`re0hd.exe`)

| Address | Layout | Notes |
|---------|--------|-------|
| `0xD98720` | `const char* g_SceneScriptNames[175]` + `NULL` | Maps engine room ID (`0..174`) to script stem (`"tr00"`..`"pl21"`). Variant room IDs point to their canonical base script string (e.g. `16`, `18`, `19`, `27` all point to `"tr02"`). |
| `0xCD7AF4` | `char[8]` NUL-padded entries (`119` room strings) | Backing string pool for `0xD98720`. Followed at `0xCD7EAC` by `"event\\"`. |
| `0xCE83EC` | `char[4]` stage prefix list | `"tr"`, `"sh"`, `"dm"`, `"ch"`, `"bt"`, `"pl"`, `"dt"`, `"ds"`, `"dd"`, `"dc"`, `"dp"`, `"??"`. |
| `0xCD31A8` | `const char[]` format string | `"door\\scene\\d%02x%d"`, used with `(doorModelId, doorDir)`. |

Stage base room IDs: `tr = 0` (36 slots), `sh = 36` (50 slots), `dm = 86` (13 slots), `ch = 99` (33 slots), `bt = 132` (9 slots), `pl = 141` (34 slots).

---

## 3. `.bes2` (`rEventScript`) binary format

All fields in `.bes2` are **big-endian** (inherited from the GameCube original).

```c
struct Bes2File {             // big-endian
    u32        triggerCount;  // 0x00: number of entries in trigger table
    u8         pad[12];       // 0x04: always zero
    Bes2Trigger triggers[triggerCount]; // 0x10
    u8         bytecode[];    // 0x10 + triggerCount * 0x10 .. EOF
};

struct Bes2Trigger {          // 0x10 bytes each, big-endian
    u32 condType;             // 0x00: index into 0xD97368 (0..44)
    u32 codeOffset;           // 0x04: absolute file offset into bytecode (0 = disabled, e.g. pl0b T7)
    u32 param1;               // 0x08: condition-specific (typically zone index in *b.evc2 or entry index)
    u32 param2;               // 0x0C: condition-specific (item ID for cond 8/30; 0x20000/0x30000 for cond 4/5)
};
```

### Bytecode encoding and opcode table (`0xCD57D8`)

Each instruction begins with a big-endian `u16 opcode` indexing the table at `0xCD57D8`. Although earlier public notes (`[[References]]`) listed 312 entries, `0xCD57D8` in the Jan 28 2025 binary has **314 entries** (`0x000..0x139`; `0x138 SetDeltaTimer` and `0x139 CheckDeltaTimer` are used by shipped `.bes2` scripts).

```c
struct OpcodeTableEntry {     // 0x0C bytes each at 0xCD57D8 (314 entries)
    u32 handlerVa;            // 0x00: function VA in re0hd.exe
    u32 signatureVa;          // 0x04: ASCII operand format string VA
    u32 nameVa;               // 0x08: ASCII opcode mnemonic VA
};
```

Operand signature tokens are parsed two characters at a time (all big-endian):

| Token | Size | Type | Meaning |
|-------|------|------|---------|
| `U1` | 1 | `u8` | Unsigned 8-bit integer |
| `S1` | 1 | `i8` | Signed 8-bit integer |
| `Rn` | 1 | `u8` | Script register index |
| `U2` | 2 | `u16` | Unsigned 16-bit integer (also absolute file offset for branches/calls) |
| `S2` | 2 | `i16` | Signed 16-bit integer |
| `Fn` | 2 | `u16` | Flag index (relative to family base) |
| `U4` | 4 | `u32` | Unsigned 32-bit integer (also fork PC for `EventExec`) |
| `S4` | 4 | `i32` | Signed 32-bit integer |
| `F4` | 4 | `f32` | IEEE-754 big-endian float |

* **Branch/call targets**: `jmp` (`0x004`), `je` (`0x006`), `jl` (`0x007`), `jg` (`0x008`), `loop` (`0x009`), `loopReg` (`0x00A`), `gosub` (`0x00D`), `SubItemJp` (`0x041`), `EventExec` (`0x0DD`), and the skip targets of `wait_movie` (`0x003` arg 0) and `wait_cancel` (`0x0FA` arg 0) are all **absolute byte offsets from the start of the `.bes2` file**.
* **CFG reachability caveat**: Several scripts contain unreferenced blocks or leftover subroutines after `exit`/`ret` (for instance `tr0c.bes2` at `0x0144` has an unreferenced `key_check 64`). Always traverse the control-flow graph from active trigger `codeOffset`s (including `wait_movie` / `wait_cancel` skip edges) rather than linearly associating opcodes by byte proximity.
* **Case-sensitive opcode names**: `0x0B6` (`NotOnSomeBody`, `U4U4`) and `0x0BA` (`NotOnSomebody`, `U4`) differ only in casing, so opcode name lookups must be case-sensitive.

---

## 4. Door, key, flag, character, and save opcodes (`0xCD57D8`)

### Door transitions

| Opcode | Handler | Signature | Name | Operands / notes |
|--------|---------|-----------|------|------------------|
| `0x038` | `0x579010` | `U2U1U2U2` | `door` | `(u16 targetRoomId, u8 targetEntry, u16 doorModelId, u16 doorDir)` → `sDoorLoad::request` → `sRoomControl::changeRoom(room, entry, flags)` (`0x610C60`). 245 main-game instances (`93` in Leech Hunter). |
| `0x039` | `0x5790D0` | `U2U1U2U2U2` | `door_camera` | `(targetRoomId, targetEntry, doorModelId, doorDir, u16 cameraCut)`. 3 instances (all in `tr0f.bes2`). |
| `0x0CD` | `0x56FD10` | `U2U1U2U2` | `door_no_fade_out` | Same operands as `door` without fade-out. 1 instance (`tr06.bes2` Hookshot to `tr0e:1`). |
| `0x061` | `0x57BA40` | `U2U1U2U2U1S2` | `UpCutDoor` | Door transition from close-up (`UpCut`); 0 instances in shipped `.bes2`. |
| `0x062` | `0x57BCE0` | `U2U1U2U2U1S2U2` | `UpCutDoor_Camera` | Close-up door with camera cut; 0 instances in shipped `.bes2`. |
| `0x12B` | `0x575660` | `""` | `DoorCancel` | Cancels a pending door request. |

* `targetRoomId` is always a canonical base room ID (`0..174`); dynamic variants are resolved by `bgchange.bct2`.
* `targetEntry` indexes `mEntry` in the target room's `.bscn`.
* `doorModelId` and `doorDir` (`0` or `1`) select `door\scene\d%02x%d` inside `nativePC/arc/game/d/d%02x.arc`. `doorModelId == 0` is used for non-door transitions (fades, lifts, vents, gondolas, cutscenes).
* See [[Door Target Patching]] for rewiring `.bes2` door targets, `bgchange` scene `.arc` duplication, `.bds2`/`mEntry` rules, and pre-door cutscene caveats.

### Control flow, items, flags, co-op, and saves

| Opcode | Handler | Signature | Name | Notes |
|--------|---------|-----------|------|-------|
| `0x003` | `0x5763F0` | `U2U2` | `wait_movie` | `(u16 skipTargetOffset, u16 frame)` — jumps to `skipTargetOffset` on movie skip |
| `0x004` | `0x5764C0` | `U2` | `jmp` | Unconditional jump to absolute file offset |
| `0x005` | `0x5764F0` | `""` | `exit` | End script thread |
| `0x006` | `0x576570` | `U2` | `je` | Jump if comparison equal (`CmpRegImm` / `CmpResult`) |
| `0x00D` | `0x576850` | `U2` | `gosub` | Subroutine call to absolute file offset (`sh0e.bes2` `0x899` has an unused `gosub 0`) |
| `0x00E` | `0x5768A0` | `""` | `ret` | Return from `gosub` |
| `0x014` | `0x576B60` | `Fn` | `ResFlag` | Read story flag (`sFlagManager` bit `0x000 + flag`) |
| `0x015` | `0x576BF0` | `FnU1` | `ResFlagMB` | Read `U1` multi-bit field starting at story flag `Fn` (e.g. `pl19` `[0x109, 4]`) |
| `0x024` | `0x577790` | `FnU1` | `FlagSet` | Write story flag (`0x000 + flag`) |
| `0x025` | `0x577830` | `FnU1U2` | `FlagSetMB` | Multi-bit flag write |
| `0x027` | `0x577970` | `FnU1` | `SetEnemyFlag` | Enemy bitset (`0x312 + flag`) |
| `0x029` | `0x577AC0` | `FnU1` | `SetActFlag` | Act bitset (`0x612 + flag`) |
| `0x02B` | `0x577C00` | `FnU1` | `SetEffectFlag` | Effect bitset (`0x412 + flag`) |
| `0x02D` | `0x577DC0` | `FnU1` | `SetBGMFlag` | BGM bitset (`0x812 + flag`) |
| `0x02F` | `0x577F50` | `U1U1` | `SetLocalFlag` | Per-room local flag (`0`..N, cleared on room unload) |
| `0x030` | `0x578010` | `U1` | `GetLocalFlag` | Read per-room local flag |
| `0x03C` | `0x5792B0` | `U2S2` | `item_get` | Grant item `(itemId, count)` |
| `0x03D` | `0x579390` | `U2` | `item_check` | Check if item is held |
| `0x03F` | `0x579520` | `U2S2` | `item_sub` | Remove item `(itemId, count)` |
| `0x040` | `0x579610` | `U2` | `key_check` | Check key item and prompt discard check |
| `0x041` | `0x579710` | `U2` | `SubItemJp` | Jump target used on item-use probe failure (`0x567E90`) |
| `0x051` | `0x57A9D0` | `U1` | `save_point` | Opens save prompt (`u8 saveLocationId`, 12 main-game rooms) |
| `0x074` | `0x568B80` | `U2S2` | `Sub_ReadyGet` | Grants script item `(itemId, count)` |
| `0x07E..0x080` | `0x5696C0`..`0x5697D0` | `""` | `CharChange*` | Switch active character (`CharChange`, `CharChangeNC`, `CharChange2`) |
| `0x081` | `0x569C30` | `""` | `PlayerCheck` | Returns active character (`0` = Rebecca, `1` = Billy) |
| `0x083` | `0x569DA0` | `""` | `SubAreaCheck` | Check if partner is in the same room / area |
| `0x084` / `0x085` | `0x569E80` / `0x569F00` | `""` | `TraceOff` / `TraceOn` | Disable / enable partner following |
| `0x0DD` | `0x5714C0` | `U4` | `EventExec` | Fork parallel script thread at PC `U4` |
| `0x0E1` | `0x571710` | `FnU1` | `SetDisplayFlag` | Display bitset (`0x712 + flag`) |
| `0x0F1` | `0x572CA0` | `U2U2S4F4F4F4F4` | `ObjPosSetOff` | Reposition entity `(type, subId, index, x, y, z, rotY)`; returns `1` without advancing PC if no arrange record matches, hanging the `0x5835A0` dispatch loop (`do { r = dispatch(); } while (r == 1);`) forever (e.g. `dm0a` `T08` `0x03FA` if `0x2F` Hunters are swapped) |
| `0x0FA` | `0x5733B0` | `U2U2` | `wait_cancel` | `(u16 cancelOffset, u16 frames)` |
| `0x130` | `0x575A40` | `U4` | `UseKey` | Key-item usage feedback / animation (`itemId`) |
| `0x138` / `0x139` | `0x5761D0` / `0x576260` | `F4` | `SetDeltaTimer` / `CheckDeltaTimer` | Frame-delta timer (beyond the 312 entries in earlier notes) |

> **Dual item IDs for unexamined keys**: Scripts for several key-locked doors check both the unexamined and examined item IDs: Train Key / Conductor's Key (`65` / `107`), Train Key / Dining Car Key (`103` / `113`), Facility Key / Fire Key (`68` / `108`), Facility Key / Water Key (`70` / `110`), Factory Key / Up Key (`73` / `111`). Both Shaft Keys (`102`, `127`) are also accepted interchangeably on either keyhole in `pl17`.

---

## 5. Trigger condition table (`0xD97368`)

`0xD97368` holds 45 condition evaluator function pointers (`condType` `0..44`). The condition types encountered in door and lock triggers are:

| `condType` | Handler VA | `param1` | `param2` | Semantics |
|------------|------------|----------|----------|-----------|
| `2` (`0x02`) | `0x564070` | Zone index (`*b.evc2`) | `0` | Player examines interactive zone (used for ladders, crawl spaces, vents, gondola) |
| `4` (`0x04`) | `0x564200` | Zone index (`*b.evc2`) | `0x20000` / `0x30000` | Character enters zone (`0x20000` = controlled, `0x30000` = partner; used for walk-through transitions / stairs) |
| `6` (`0x06`) | `0x564620` | Entry index (`mEntry`) | `0` | Fires on entering room via `entry` (used by `ch20` elevator auto-exit) |
| `8` (`0x08`) | `0x564840` | Zone index (`*b.evc2`) | `itemId` | Player uses inventory item `itemId` inside zone (`p1 = 0xFFFFFFFF` if anywhere) |
| `12` (`0x0C`) | `0x564D00` | Room init / continuous | `0` | Room state setup / continuous check |
| `14` (`0x0E`) | `0x564F40` | Zone index (`*b.evc2`) | `0` | Either character inside zone |
| `18` (`0x12`) | `0x5653C0` | `0` | `0` | Room load initialization |
| `25` (`0x19`) | `0x565DF0` | Enemy entity type | Sub-ID (`0`) | Evaluates true when no record of `(type, subId)` is alive or dying in the room (false only while a matching record is alive or dying, so swapping the type makes the trigger fire immediately; 18 triggers across 14 canonical rooms + 4 `bgchange` variants) |
| `30` (`0x1E`) | `0x566600` | Zone index (`*b.evc2`) | `104` (Hookshot) | Direct prompt/use of Hookshot (`104`) in zone (`ch01`, `ch03`, `ch0d`) |
| `31` (`0x1F`) | `0x566790` | Zone index (`*b.evc2`) | `0` | Standard door interact zone (220 occurrences across main-game scripts) |
| `35` (`0x23`) | `0x566D70` | Camera bitmask / index | `0` | Camera cut trigger |
| `36` (`0x24`) | `0x566E30` | `0` | `0` | Post-door / post-init check (e.g. `pl19` indicator setup) |
| `37` (`0x25`) | `0x566F70` | `0` | `0` | Room tick / event process wait |

---

## 6. `.bds2` (`rDoorScene`) format

All 179 `.bds2` files live exclusively inside `nativePC/arc/game/d/d*.arc` (`door\scene\d%02x%d`, `0` loose files). Every single `.bds2` file is **2,536 bytes** and uses little-endian **MT Framework XFS v15.0** (`"XFS\0"`, version `15`, minor `0`, 3 classes, schema size `0x3B8`).

`.bds2` stores **no room IDs or door links**; it defines door-opening cutscene parameters:

| XFS Class Hash | Fields | Meaning |
|----------------|--------|---------|
| `0x65752A9D` (root) | `mVersion` (`u32`), `mNear` (`f32`), `mFar` (`f32`), `mFogType` (`i32`), `mFogColor` (`rgba8`), `mFogNear` (`f32`), `mFogFar` (`f32`), `mLightNum` (`u32`), `mSeTimingNum` (`u32`), `mLights[8]` (`class 0x44AE1F65`), `mSeTimings[8]` (`class 0x2D22C656`) | Door scene root parameters |
| `0x44AE1F65` | `mType`, `mDistType`, `mDistance`, `mBright`, `mSpotFunc`, `mCutOff`, `mColor`, `mPos` (`vec4`), `mDir` (`vec4`), `mStart`, `mEnd`, `mCone`, `mSpread`, `mFalloff`, `mFlag` | Door animation light slot |
| `0x2D22C656` | `mFrame` (`i32`), `mType` (`i32`), `mNo` (`i32`) | Door creak/latch sound effect timing |

---

## 7. `.evc2` (`rEventCollision`) format

530 `.evc2` files are packed inside `nativePC/arc/scene/*.arc` (byte-identical to their loose copies in `nativePC/scene/event/*.evc2`), plus 20 loose-only unused files (`550` loose files total). They use little-endian **MT Framework XFS v15.1** (`"XFS\0"`, version `15`, minor `1`, 3 classes, schema size `0xC4`).

```c
struct XfsHeader {            // 0x18 bytes, little-endian (shared by .evc2, .bds2, .bscn)
    char magic[4];            // 0x00: "XFS\0"
    u16  version;             // 0x04: 15
    u16  minor;               // 0x06: 0 (.bds2) or 1 (.evc2, .bscn)
    u32  rootInstanceCount;   // 0x08
    u32  reserved;            // 0x0C: 0
    u32  classCount;          // 0x10: 3 (.evc2, .bds2)
    u32  schemaSize;          // 0x14: data starts at 0x18 + schemaSize
};
```

In `.evc2`, the 3 classes are root (`mData`, `mQuality`), container (`mAutoDelete`, `mpArray`), and region (`data: triangle[]`, where each triangle is 12 little-endian floats: 3 padded `vec4` vertices). Suffixes `b`, `c`, `d`, `f` partition collision layers per room; `*b.evc2` holds the interactive/door trigger volume polygons indexed by `.bes2` trigger `param1`.

---

## 8. `.mloc` (`rMapLocate`) and `bgchange.bct2`

### `.mloc` (`nativePC/arc/map/maploc.arc`, 175 entries)

```c
struct MlocFile {             // little-endian, 9 + cutCount bytes (9..28 bytes)
    char magic[4];            // 0x00: "mloc"
    u32  version;             // 0x04: 1
    u8   cutCount;            // 0x08: number of camera cuts
    u8   floorId[cutCount];   // 0x09: floor index per cut
};
```

Floor IDs map vertically: `11` = `3F`/Roof, `10` = `2F`, `9` = `1F`, `8` = `B1`, `7` = `B2`, `6` = `B3`, `5` = `B4`, `4` = `B5`, `3` = `B6`, `2` = `B7`, `1` = `B8`, `0` = `B9`, `255` (`0xFF`) = off-map (`bt04`).

### `bgchange.bct2` (`nativePC/scene/bgchange.bct2`, 376 bytes)

Substitutes variant scene IDs (e.g. post-crash/flooded/darkened rooms) based on story flags while keeping `.bes2` door opcodes targeting canonical base room IDs:

```c
struct Bct2File {             // little-endian
    char magic[4];            // 0x00: "bct2"
    u32  version;             // 0x04: 1
    u32  roomCount;           // 0x08: 38
    // followed by 38 variable-length Bct2Room entries
};

struct Bct2Room {             // little-endian
    u16 baseRoomId;           // 0x00: canonical room ID
    u16 ruleCount;            // 0x02: number of flag overrides
    struct {
        u16 flagId;           // story flag index checked on room load
        u16 variantRoomId;    // replacement scene ID when flag is set
    } rules[ruleCount];
};
```

---

## 9. Multi-zone rooms, internal barriers & elevator/power flags (Jan 28 2025)

Verified across all 109 main-game `.bes2` scripts, `*a.sbc` floor meshes, `*b.evc2` trigger zones, `.bscn` `mEntry` spawn points, `bgchange.bct2`, and `re0hd.exe` data tables:

| Room(s) | Split / Barrier Mechanism | Exact Coordinates, Camera Masks & Flag Mechanics |
|---|---|---|
| `tr0c` / `tr18` | Leech-egg walls (`Flag 94`), `Ice Pick` → Stinger (`Flag 120`) | `tr0ca.sbc` has solid walls at `X = 750` and `X = 960` splitting **West** (`tr0b:1`, `tr0d:0`, `tr0c/15` `Ice Pick` `(111, 53, 256)`) from **East** (`tr06:2`, `tr0c/16` `Green Herb` `(1363, 48, 179)`), with `z3` (`tr0e:0`) recessed behind `X = 960`. `tr0e` T01 (after `Flag 87 == 1`) sets `Flag 94 = 1`, swapping `tr0c` → `tr18` (`tr18a.sbc`) via `bgchange.bct2` and clearing both walls. `tr0c` T07 (`cond=10, p1=125`) sets `Flag 120 = 1` → `tr0b` T06 spawns Stinger and calls `SetEnemyFlag 97, 1` (`tr0b/1`). |
| `tr11` | One-way roof drop (`Flag 92`) & Dumbwaiter allowlist (`0x00CC6F20`) | `tr11` T03 (`Flag 92`, `z2` `Y ≈ 310`) runs `TraceOff` and drops one-way into the 2F pantry (`Y = 0`, `tr11/0` `Train Key 65`, `tr11/1`, `tr11/2`; `z0` `tr0f:2` is on the roof `Y ≈ 364`). The only exit (`tr11` T02 → `tr0f:1`) requires `Ice Pick (125)` (`Flag 6`). Before unlocking `Flag 6`, items can only leave via the train service lift (`T05`), whose allowlist (`0x00CC6F20`, 52 `u32` flags for IDs `0..179`) allows only 12 key-range IDs (`57, 58, 64, 65, 75, 77, 103, 107, 113, 114, 122, 125`), excluding `Briefcase (59)`, `Lighter Fluid (63)`, `Panel Opener (82)`, `Hookshot (104)`, all 2-slot items, and all post-train keys. |
| `sh09` | 1F/3F cargo lift (`Flag 140`, `Flag 141`) | **1F** (`Y ≈ 0`, `cam 0..7` / `0x00FF`): `z0` (`sh00:2`), `z4` (`T07` `Battery 94` → `Flag 140`, `T08` lift switch toggling `Flag 141` `0↔1`), and `sh09/5` (`Discipline Tablet 81` `(823, 308, 1184)`, `z8` `Y ≈ 100`). **3F** (`Y ≈ 700`, `cam 8..12` / `0x1F00`): `z1` (`sh0e:2`), `z2` (`sh1d:3`), crate `na02` `(1396.5, 700, 720)`, `sh09/6` `(817, 700, 560)`, `sh09/7` `(1059, 700, 580)`. Operated only from `z4` on 1F; carries both crate (`ObjectAddChild`) and partner (`PlayerAddChild`) in both directions (`TraceOff`). `sh1da.sbc` has continuous stairs connecting `sh1d` 3F ↔ 2F. |
| `sh0e` | Disconnected 2F / 3F clock tower (`Crank Handle 86`) | `sh0ea.sbc` has two disconnected meshes: **2F** (`Y = 0`, `cam 0..5` / `0x003F`: `sh0c:1`, `sh10:0` gated by candle `Flag 33`, winch `z5` `T11` `item_sub 86, 1` → `Flag 145` + `T10` one-way Billy lift `Flag 146 = 1`, pickups `sh0e/2` `Microfilm A 99`, `sh0e/4`, `sh0e/5`) and **3F** (`Y = 300..350`, `cam 6..10` / `0x07C0`: `sh09:2`, clock `z7` `T14/T16` `Iron Needle 126` → `Flags 29, 36`, pickup `sh0e/3` `(1137, 394, 627)`). |
| `ch00` / `ch01` | Gate (`Flag 211`), breaker (`Flag 212`), Bat exit (`0x00c7`) | `ch00` gate `z6`/`z9` at `Z = 410` (`Flag 211`, camera masks `T13/T14` `0x47FF` vs `0x3800`) separates **outer** (`Z > 410`: `sh07:1`, `ch01:0` gated by pressure plate `z5` `Flag 21` before `Flag 213`, and `z2` `ch20:0` elevator at `Z = 697..802` gated by `Flag 212`) from **inner** (`Z < 410`: `ch02:0`, breaker `z7` `T07` → `Flag 212 = 1`, `ch00/8` `(20, 0, 203)`). `ch04`/`ch20` check elevator state `Flag 237`. In `ch01`, subroutine `0x00c7` on `T03` (`ch01 → ch0f:0`) only blocks leaving while `Flag 214 == 1 && Flag 213 == 0 && EnemyDeathTypeAll == 1` (Bat death trigger), never requiring `Hookshot (104)`. |
| `ch04` | 3 disconnected camera zones & shutter (`Flag 219`) | No intact stairs between B2F (`Y = 0`) and B1F (`Y = 320`): **B2F-East** (`T14` `cam 0..2` / `0x0007`: `ch20:0`, `ch0d:0`), **B1F** (`T16` `cam 6..8` / `0x01C0`: `ch0b:0`, `ch06:0`, `ch05:0`, `ch0a:0`, button `z8` `T09` lowers shutter `obj 112,75` by `-3.18` setting `Flag 219 = 1`), **B2F-West** (`T15` `cam 3..5` / `0x0038`: `ch0e:0`, `ch03:0`, `ch04/1,2`). `Flag 219` connects B2F-East ↔ B2F-West across `X ≈ 615`. (The Red Chemical Tank on B1F is `ch06` T06 `z4`.) |
| `ch05` | 3 camera zones: Cage (`ch05:2`), Save Room, Ladder (`ch05:1`) | **Control Cage** (`T12` `cam 0..2` / `0x0007`, `X = 915..1200, Z = 0..565`): entered ONLY via `ch03` T03 `Hookshot (104)` → `ch05:2` (`mEntry 2` `X = 1027`), holds coil panel `z6` (`T09/T10` `item_sub 92/93`) and ONLY `ch05/15` (`Output Reg. Coil 93` `(943, 0, 303)`) + `ch05/17` (`Shotgun Ammo` `(1024, 0, 20)`); unlocks gate `Flag 222` (`door ch05:3`) → **Save Room** (`T13` `cam 3..6` / `0x0078`: `ch04:6`, typewriter `z5`, `ch05/16` `(741, 78, 72)`, `ch05/18` `(565, 0, 130)`, `ch05/19` `(838, 0, 436)`, `ch05/20` `(1185, 0, 611)`). **Ladder Bay** (`T14` `cam 7` / `0x0080`: `ch05:1 ↔ ch03:2` at `X = 73`) connects to Save Room via bridge `Flag 22` (`ch03` T05 lever). |
| `ch06` | Gas chamber (`Flag 221`) | Outer room (`Z = 0..820`: `ch04:5`, `ch08:0`, gas pump `z2` `T04` `Sterilizing Agent 96` → `Flag 221`, Red Tank `z4` `T06`, `ch06/4` `(510, 78, 649)`, `ch06/5` `(502, 78, 304)`) vs inner chamber (`X = 0..310, Z = 780..1060`, behind `z5` `T07` `door ch06:2` gated by `Flag 221`: ONLY `ch06/3` `Breeding Rm. Key 66` `(125, 100, 1007)`). |
| `bt02` / `bt01` / `pl19` / `pl00` | One-way turntable, Lv1–Lv4 floor bits (`Flags 265..268`) | `bt02` has **1F** (`Y = 4300`: `bt00:2`, `bt04:0`, `z4` `T05` drops **one-way** to B4F), **B1F** (`Y = 4000`: `bt03:0`, 1-person lift `z5/z6` `T06`), and **B4F** (`Y = 0`: `z7` `T07` refuses to ascend; `bt02/4` `(364, 0, 765)`; `z11` `T12` `Elevator Key 67` → `Flags 412, 243 = 1`; `T14` → `Flags 247, 267 = 1`; `pl19:0` checks `412 && 267`). `pl19` T03 updates 4-bit mask `Flags 265..268` (`Lv1=265 sh1e:1`, `Lv2=266 bt01:1`, `Lv3=267 bt02:3`, `Lv4=268 pl00:0`). Lv2 reaches `bt01` (`bt01/3..6`), where `bt01` T01 sets `Flag 39 = 1` unlocking `bt01 → bt00:1`. Lv4 sets `Flag 268 = 1` immediately upon arrival, so `pl00` T02 → `pl19:0` works immediately both solo and after reunion (`pl21` T02 only re-parks at Lv4). `ch0c` T02 toggles `Flag 234` `0↔1` (`bt00 ↔ ch03`). **Verified in game** ([#57](https://github.com/biorand/re0/issues/57)): a new game starts with `Flag 282 = 1` and `Flag 242 = 0`. The B1F lift `T06` (zone 5, condition type 1) only runs with `Flag 282`: 1F → B1F at the start, nothing after the Up Key (`bt04` T04: `242 = 1`, `282 = 0`), and again after the drop. Before the Up Key the turntable is down and zone 4 is over the open shaft. `T05` lowers the turntable with Rebecca to B4F `(2071, 0, 1684)`, setting `242 = 0` and `282 = 1`. `T07` below says "It refuses to move any further." The elevator door `T04` says "It's not working right now." (`mes 10`) until `Flag 412`. `pl19` `T03` says "Select a floor." with Lv1–Lv4; Lv2 sets only `Flag 266`, and `T02` then loads `bt01` at entry 1. `bt01` `T01` sets `Flag 39` on the first use and goes to `bt00:1` after that. |
| `pl01` / `pl0b` / `pl13` / `pl11` / `pl16` | Plant power (`Flag 250`) & Dam floodway (`Flag 241`) | `Flag 250` (set in `pl01` T06 on B5F `Y ≈ 460`, no items/Billy needed) ONLY gates `pl01` T07 (internal B5F `pl00` ↔ B6F `pl04` lift). `pl0b` T03 ↔ `pl13` T04 lift checks only `Flag 240` (car position toggle, no power check). `pl16` T04 (`z3` East trench ladder) checks `Flag 241` (`bgchange` `pl16` → `pl1f`), set ONLY by `pl11` T05 (Floodgate Lever, reached via Rebecca Gondola `pl0b → pl11` with `Motherboard 97`); `pl16/1,2` sit at `(1165/1125, 0, 1476)` on the East (`pl13`) bank before `z3`. |

---

## 10. Verification

* **Static verification (Jan 28 2025 build)**:
  * Compared all `.bes2` (`152`), `.evc2` (`550` loose vs `530` ARC), and `.bscn` (`220`) files across `nativePC/` and all `2,903` `.arc` archives (`0` content differences).
  * Parsed all `314` opcode rows at `0xCD57D8` and disassembled all `152` `.bes2` scripts with `0` parse errors; verified all `jmp`/`je`/`gosub`/`SubItemJp`/`wait_movie`/`wait_cancel` targets resolve to valid instruction offsets (`1` unused `gosub 0` in `sh0e.bes2` at `0x899`).
  * Verified lossless byte-identical round-trip (both directly and when rebuilt from typed operands) and disassembly in `IntelOrca.Biohazard.Mt.EventScript` (`biorand/biohazard-utils#11`) across all `152` loose `.bes2` files (`1,484` triggers, `24,461` instructions, `255/314` distinct opcodes used, `32/45` distinct condition types used, `7` `-0.0f` float operands preserved bit-for-bit) and all `218` `.bes2` entries in `nativePC/arc/scene/*.arc`.
  * Parsed all `179` `.bds2` files, `175` `.mloc` files, `220` `.bscn` files, and `bgchange.bct2` (`376` bytes) cleanly to EOF.
  * Extracted all `109` main-game rooms, `245` logical doors (`249` opcode offsets), and `12` save points into `data/map.draft.json`, confirming every `targetEntry < target.entryCount`, every `doorModel` exists in `nativePC/arc/game/d/`, all non-vehicle bidirectional pairs have symmetric `target` IDs, and all `109` rooms form `1` weakly connected component.
* **Runtime verification**: Modifying a `.bes2` door target or lock via an overlay `.arc` in-game is pending Windows verification (see [[Door Target Patching]]).
