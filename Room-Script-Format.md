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
| `.bct2` | — | — | 0 | 1 (`scene/bgchange.bct2`) | 1 | — | Dynamic room variant override table (38 rooms) |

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

## 9. Verification

* **Static verification (Jan 28 2025 build)**:
  * Compared all `.bes2` (`152`), `.evc2` (`550` loose vs `530` ARC), and `.bscn` (`220`) files across `nativePC/` and all `2,903` `.arc` archives (`0` content differences).
  * Parsed all `314` opcode rows at `0xCD57D8` and disassembled all `152` `.bes2` scripts with `0` parse errors; verified all `jmp`/`je`/`gosub`/`SubItemJp`/`wait_movie`/`wait_cancel` targets resolve to valid instruction offsets (`1` unused `gosub 0` in `sh0e.bes2` at `0x899`).
  * Verified lossless byte-identical round-trip (both directly and when rebuilt from typed operands) and disassembly in `IntelOrca.Biohazard.Mt.EventScript` (`biorand/biohazard-utils#11`) across all `152` loose `.bes2` files (`1,484` triggers, `24,461` instructions, `255/314` distinct opcodes used, `32/45` distinct condition types used, `7` `-0.0f` float operands preserved bit-for-bit) and all `218` `.bes2` entries in `nativePC/arc/scene/*.arc`.
  * Parsed all `179` `.bds2` files, `175` `.mloc` files, `220` `.bscn` files, and `bgchange.bct2` (`376` bytes) cleanly to EOF.
  * Extracted all `109` main-game rooms, `245` logical doors (`249` opcode offsets), and `12` save points into `data/map.draft.json`, confirming every `targetEntry < target.entryCount`, every `doorModel` exists in `nativePC/arc/game/d/`, all non-vehicle bidirectional pairs have symmetric `target` IDs, and all `109` rooms form `1` weakly connected component.
* **Runtime verification**: Modifying a `.bes2` door target or lock via an overlay `.arc` in-game is pending loader/overlay support (M2/M5).
