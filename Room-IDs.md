# Room IDs

Verified against **RE0 HD Remaster (`MasterRelease Jan 28 2025 16:45:59`)**, `re0hd.exe` (image base `0x400000`, no ASLR), and the shipped `nativePC/` archives.

> [!NOTE]
> **Verification status**: All stage codes, base indices, canonical codes, archive paths, floor IDs, `bgchange.bct2` variants, and typewriter locations below are extracted and cross-verified statically across `re0hd.exe`, `maploc.arc` (175 `.mloc`), `resident.arc` (`bgchange.bct2`), `ingame.arc` (`room_cut_list.rclp`), all 220 `arc/scene/*.arc` (`.bscn` / `.bes2`), all 1,428 archives under `arc/room/`, `ui/map_eng.arc`, `message/msg_eng.arc`, and `sa/DX9/`. In-game runtime testing: the loader's debug warp ([Loader § Debug options](Loader.md#debug-options-debugini)) has loaded `tr02`, `tr04`, `tr05` and `ch0d` by index and logged their codes from these tables (`room=tr05`). Other rooms have not been warped to yet.

## Known executable tables and format strings (`re0hd.exe`, Jan 28 2025, base `0x400000`)

| Address | Section | Type / Value | Meaning |
|---|---|---|---|
| `0x00DB1110` | `.data` | `const char* g_StageCodes[12]` | Stage prefix table: `tr`, `sh`, `dm`, `ch`, `bt`, `pl`, `dt`, `ds`, `dd`, `dc`, `dp`, `??` (strings at `.rdata` `0x00CE83EC`–`0x00CE8418`) |
| `0x00DB0B70` | `.data` | `u32 g_StageBaseRoomIndex[11]` | Base room indices: `{0, 36, 86, 99, 132, 141, 175, 205, 231, 239, 274}` (followed by `0`) |
| `0x00D98720` | `.data` | `const char* g_RoomCanonicalCodes[175]` | Maps each gameplay room index `0..174` to its base 4-char code (used for shared `.bes2` scripts, `.gmd` files, and SE banks when `bgchange.bct2` selects a variant) |
| `0x00CE83D8` | `.rdata` | `"arc\\scene\\%s%02x"` | Per-room scene archive (`rSceneInfo` `.bscn`, `.sbc`, `.evc2`, `.bes2`) |
| `0x00CD25C0` | `.rdata` | `"arc\\room\\%s\\%s%02x"` | Per-room asset archive (shadows, lighting/filter `.sdl`, effects, mirrors; demos also store cameras, motions, demo schedulers) |
| `0x00CD25D4` | `.rdata` | `"arc\\room\\%s\\%s\\%sc%02x%02x0"` | Per-camera-cut background archive under `hd/` or `pc/` |
| `0x00CE6654` | `.rdata` | `"arc\\room\\pc"` | PC animated background video override root |
| `0x00CD2628` | `.rdata` | `"sa\\%s\\%s%02x"` | Shader archives (`nativePC/sa/DX9/Room<Stage><Hex>.arc` for 109 base gameplay rooms + 61 `<demo>.arc`) |
| `0x00CDE16C` | `.rdata` | `"arc\\map\\maploc"` | `nativePC/arc/map/maploc.arc` containing all 175 `rMapLocate` (`.mloc`) files |

## Stage codes, base room indices, and `nativePC/arc/room/` folders

### Stage code table

| Stage ID | Stage code | Base index | Hex base | Slots | Area / Purpose | `arc/room/` folder | `room/*.arc` | `scene/*.arc` | `hd/` cuts | `pc/` cuts | `sa/DX9/` |
|---:|---|---:|---|---:|---|---|---:|---:|---:|---:|---:|
| 0 | `tr` | `0` | `0x000` | 36 (`tr00`–`tr23`) | Train (Ecliptic Express; `Train Map`) | `room/tr/` | 35 | 30 | 106 | 57 | 17 (`RoomTr*`) |
| 1 | `sh` | `36` | `0x024` | 50 (`sh00`–`sh31`) | Training Facility (`Training Facility Map`) | `room/sh/` | 47 | 46 | 246 | 36 | 31 (`RoomSh*`) |
| 2 | `dm` | `86` | `0x056` | 13 (`dm00`–`dm0c`) | Training Facility Basement (`Training Facility Basement Map`) | `room/dm/` | 13 | 13 | 77 | 1 | 12 (`RoomDm*`) |
| 3 | `ch` | `99` | `0x063` | 33 (`ch00`–`ch20`) | Church & Laboratory (`Lab Map`) | `room/ch/` | 30 | 29 | 148 | 27 | 17 (`RoomCh*`) |
| 4 | `bt` | `132` | `0x084` | 9 (`bt00`–`bt08`) | Factory (`Factory Map`) | `room/bt/` | 9 | 9 | 53 | 12 | 5 (`RoomBt*`) |
| 5 | `pl` | `141` | `0x08D` | 34 (`pl00`–`pl21`) | Treatment Plant (`Treatment Plant Map`) | `room/pl/` | 32 | 32 | 171 | 39 | 27 (`RoomPl*`) |
| 6 | `dt` | `175` | `0x0AF` | 30 (`dt00`–`dt1d`) | Demo / Cutscenes — Train | `room/dt/` | 20 | 19 | 62 | 0 | 19 (`dt*`) |
| 7 | `ds` | `205` | `0x0CD` | 26 (`ds00`–`ds19`) | Demo / Cutscenes — Training Facility | `room/ds/` | 13 | 12 | 26 | 0 | 12 (`ds*`) |
| 8 | `dd` | `231` | `0x0E7` | 8 (`dd00`–`dd07`) | Demo / Cutscenes — Training Facility Basement | `room/dd/` | 6 | 6 | 37 | 0 | 6 (`dd*`) |
| 9 | `dc` | `239` | `0x0EF` | 35 (`dc00`–`dc22`) | Demo / Cutscenes — Church & Laboratory | `room/dc/` | 8 | 8 | 24 | 0 | 8 (`dc*`) |
| 10 | `dp` | `274` | `0x112` | 81+ (`dp03`–`dp50`) | Demo / Cutscenes — Factory (`bt`) & Treatment Plant (`pl`) | `room/dp/` | 17 | 16 | 76 | 0 | 16 (`dp*`) |
| 11 | `??` | — | — | — | Sentinel / invalid stage code | — | — | — | — | — | — |

### `nativePC/arc/room/` folder structure

| Folder(s) | Archives | Contents & naming |
|---|---:|---|
| `bt`, `ch`, `dm`, `pl`, `sh`, `tr` | 166 | Base/variant gameplay room asset archives (`<stage><rr>.arc`): room shadow meshes (`scene\shadow\*`), lighting/filter `.sdl`, effects (`.efl`, `.epv`, `.stef`), mirrors (`.msd`/`.mod`/`.mrl`). |
| `dc`, `dd`, `dp`, `ds`, `dt` | 64 | Cutscene/demo room asset archives (`d` prefix + stage letter). Note there is no `db` stage: Factory (`bt`) cutscenes live in `dp03` and `dp04`. Also contain `demo\<rm>\cam\*` (`.lcm`), `motion\*` (`.lmt`), and demo `.sdl`. |
| `hd/<stage>/` | 1,026 | Per-camera-cut HD backgrounds across all 11 stages (`<st>c<rr><cc>0.arc` normal cuts; `<st>u<rr><cc>0.arc` close-up "upcut" cuts), containing `*_BM_NOMIP` `.tex`, `*_z` depth `.tex`, and animated cut `.wmv` movies. |
| `pc/<stage>/` | 172 | PC-resolution animated background `.wmv` overrides (`movie\pc\scr\...`) + `_z` depth map for the 6 gameplay stages (`bt` 12, `ch` 27, `dm` 1, `pl` 39, `sh` 36, `tr` 57). |

Summary of the **175 gameplay room indices (`0`–`174`)**:
- **109** canonical playable base rooms (109 `Room*.arc` shader packs in `sa/DX9/`)
- **50** active state/lighting variants loaded via `scene\bgchange` (`.bct2`), bringing active `arc/scene/*.arc` files to **159**
- **7** room-only unused/shadow stubs lacking `arc/scene/*.arc` (`tr12`, `tr13`, `tr14`, `tr19`, `tr23`, `sh21`, `ch16`), bringing `arc/room/<gameplay>/*.arc` files to **166**
- **9** empty/unused indices present only in `maploc.arc` (0 cuts) and `re0hd.exe` (`tr17`, `sh2b`, `sh2c`, `sh2d`, `ch12`, `ch1a`, `ch1e`, `pl08`, `pl1c`)

## Per-room data formats

All binary structures below are little-endian unless noted.

### `rMapLocate` (`0x44C8AC26`, `.mloc`, 175 entries in `nativePC/arc/map/maploc.arc`)

Maps every gameplay room index `0..174` (`map\<stage><rr>`) and its camera cuts to map floor IDs:

```c
struct MapLocate {            // 0x00
    char magic[4];            // "mloc"
    u32  version;             // 1
    u8   cutCount;            // number of camera cuts (0 for unused slots)
    u8   floorId[cutCount];   // map floor per cut (see table below)
};
```

| `floorId` | `0` | `1` | `2` | `3` | `4` | `5` | `6` | `7` | `8` | `9` | `10` | `11` | `0xFF` |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Map floor | B9F | B8F | B7F | B6F | B5F | B4F | B3F | B2F | B1F | 1F | 2F | 3F / Roof | Off-map |

### `rBgChangeTable` (`0x405FF76E`, `.bct2`, `scene\bgchange` in `nativePC/arc/game_systems/resident.arc`, 38 entries)

Redirects a base room index to a variant room index when a story/event flag is set:

```c
struct BgChangeHeader {       // 0x00
    char magic[4];            // "bct2"
    u32  version;             // 1
    u32  entryCount;          // 38
};

struct BgChangeRoom {         // variable length, repeated entryCount times
    u16  baseRoomIndex;       // room index 0..174
    u16  ruleCount;           // number of conditional redirects
    struct {
        u16 flagId;           // story/event flag
        u16 targetRoomIndex;  // replacement room index loaded when flag is set
    } rules[ruleCount];
};
```

### `rRoomCutListPackage` (`0x25E98D8C`, `.rclp`, `room\room_cut_list` in `nativePC/arc/game_systems/ingame.arc`, 206 rooms)

Lists valid camera cuts (`c` = normal, `u` = upcut) for 158 gameplay rooms + 48 demo rooms (indices `0..354`):

```c
struct RoomCutListHeader {    // 0x00
    char magic[4];            // "rclp"
    u32  version;             // 1
    u32  roomCount;           // 206
};

struct RoomCutListEntry {     // variable length, repeated roomCount times
    u16  roomIndex;           // 0..354
    u16  cutCount;
    struct {
        u8 unk0;              // 0
        u8 roomLocalHex;      // room hex within stage
        u8 cutIndex;          // camera cut index
        u8 isUpcut;           // 0 = normal cut ('c'), 1 = upcut ('u')
    } cuts[cutCount];
};
```

### `rSceneInfo` (`0x0B2FACE7`, `.bscn`, 220 entries)

One `.bscn` file (`scene\<stage><rr>`) lives inside each `nativePC/arc/scene/<stage><rr>.arc` (159 gameplay + 61 demo). It is an XFS v15 (`XFS\0`, version `0x000F`) serialized object containing `mQuality`, `mTrans`, `mCameraList`, `mShadowList`, `mEntry`, `mEnemyPassPoint`, `mSubPassPoint`, `mNeckPoint`, `mSeGroup`, `mSeTable`, `mSceneAnimSeq`, and `mUpcutCameraList`.

## Typewriters (Save rooms)

Typewriter interactions in `.bes2` scripts (`rEventScript`, big-endian) invoke opcode `0x0051 <u8 savepointId>` (`00 51 <id> 00 05`). Across all 218 `.bes2` entries in `arc/scene/*.arc`, exactly **12 base rooms** (and **10 `bgchange.bct2` variants**, sharing the base `.bes2` script) contain a savepoint handler, matching the 12 non-Clear entries of `message\message_savepoint_eng` (`savepoint_1..11, 13`; `savepoint_12` is `"Clear"`) and all `*_save` nodes in `ui/map_eng.arc`. None of the 59 Leech Hunter alternate scripts (`event\<room>b`) contain savepoints.

| Savepoint ID | Savepoint name (`message_savepoint_eng`) | Base index & code | Variant indices & codes | Floor | Map GUI node (`ui/map_eng.arc`) |
|---:|---|---|---|---|---|
| 1 | Cabin | 4 (`tr04`) | 28 (`tr1c`) | 1F | `tr0490_save` |
| 2 | Hall | 36 (`sh00`) | 46 (`sh0a`), 77 (`sh29`) | 1F | `sh0090_save`, `sh0091_save` |
| 3 | Conference Room | 47 (`sh0b`) | 70 (`sh22`), 71 (`sh23`), 72 (`sh24`) | 2F | `sh0ba0_save` |
| 4 | Observation Room | 89 (`dm03`) | — | B1F | `dm0380_save` |
| 5 | Church | 114 (`ch0f`) | — | 1F | `ch0f90_save` |
| 6 | Machine Room | 104 (`ch05`) | 122 (`ch17`), 123 (`ch18`), 124 (`ch19`) | B1F | `ch0580_save`, `ch0581_save` |
| 7 | Library | 112 (`ch0d`) | — | B2F | `ch0d70_save` |
| 8 | Panel Room | 136 (`bt04`) | — | 1F | `bt0490_save` |
| 9 | Control Room | 142 (`pl01`) | 167 (`pl1a`) | B5F | `pl0140_save` |
| 10 | Lodgings | 148 (`pl07`) | — | B6F | `pl0730_save` |
| 11 | Storage | 173 (`pl20`) | — | B9F | `pl2000_save`, `pl2001_save` |
| 13 | Basement 2F | 91 (`dm05`) | — | B2F | `dm0570_save` |

## Gameplay rooms (indices `0`–`174`)

All `Arc path(s)` entries are relative to `nativePC/arc/`. Rooms in `sh` and `dm` with an active `scene/*.arc` also carry a second Leech Hunter `.bes2` script (`event\<base>b`).

| Room index | Code | Stage | Floor(s) | Name | Arc path(s) | Typewriter | Notes |
|---:|---|---|---|---|---|---|---|
| 0 (`0x00`) | `tr00` | `tr` | 1F | Front Car / Driver's Compartment | `room/tr/tr00.arc`; `room/hd/tr/`: `trc00*` (3), `tru00*` (1); `room/pc/tr/`: `trc00*` (3) | No | Brake panel, Magnetic Card, Billy/Rebecca split; crash exit to `sh1e` |
| 1 (`0x01`) | `tr01` | `tr` | 1F | Engine Corridor | `room/tr/tr01.arc`; `room/hd/tr/`: `trc01*` (3); `room/pc/tr/`: `trc01*` (3) | No | Damaged engine chamber; connects `tr00`–`tr02` |
| 2 (`0x02`) | `tr02` | `tr` | 1F | Car 101–102 Passenger Corridor | `room/tr/tr02.arc`; `room/hd/tr/`: `trc02*` (7); `room/pc/tr/`: `trc02*` (1) | No | Starting corridor; Train Key corpse, card reader, Edward window event |
| 3 (`0x03`) | `tr03` | `tr` | 1F | Conductor's Office | `room/tr/tr03.arc`; `room/hd/tr/`: `trc03*` (2), `tru03*` (1); `room/pc/tr/`: `trc03*` (2) | No | Ladder switch to `tr0b`, Briefcase, Train Map |
| 4 (`0x04`) | `tr04` | `tr` | 1F | Cabin (Save Room) | `room/tr/tr04.arc`; `room/hd/tr/`: `trc04*` (2) | Yes (`Cabin`, id 1) | Ink Ribbon, Investigation Orders |
| 5 (`0x05`) | `tr05` | `tr` | 1F | Passenger Cabin 102 | `room/tr/tr05.arc`; `room/hd/tr/`: `trc05*` (2) | No | Sleeping passenger corpse, Passenger's Diary, bonus Magnum/Molotov |
| 6 (`0x06`) | `tr06` | `tr` | 1F | Car 103 Passenger Corridor | `room/tr/tr06.arc`; `room/hd/tr/`: `trc06*` (4), `tru06*` (1) | No | Broken window ladder; connects `tr02`–`tr07` and stairs to `tr0c` |
| 7 (`0x07`) | `tr07` | `tr` | 1F | Dining Car 1F | `room/tr/tr07.arc`; `room/hd/tr/`: `trc07*` (3) | No | Dining Car Key door, blood-stained seats; connects `tr06`–`tr08` |
| 8 (`0x08`) | `tr08` | `tr` | 1F | Kitchen | `room/tr/tr08.arc`; `room/hd/tr/`: `trc08*` (2), `tru08*` (2) | No | Refrigerator, Service Lift to `tr11`, Panel Opener crawl space to `tr09`, powered auto-door, stairs to `tr0f` |
| 9 (`0x09`) | `tr09` | `tr` | 1F | Cargo / Storage Car | `room/tr/tr09.arc`; `room/hd/tr/`: `trc09*` (3); `room/pc/tr/`: `trc09*` (2) | No | Cerberus cages, Gold Ring, Gas Tank; crawl space from `tr08`, connects `tr0a` |
| 10 (`0x0A`) | `tr0a` | `tr` | 1F | Rear Deck | `room/tr/tr0a.arc`; `room/hd/tr/`: `trc0a*` (1), `tru0a*` (2); `room/pc/tr/`: `trc0a*` (1) | No | Hookshot + release lever, rear hand-operated brake panel |
| 11 (`0x0B`) | `tr0b` | `tr` | 2F | Bar / Car 201 | `room/tr/tr0b.arc`; `room/hd/tr/`: `trc0b*` (6); `room/pc/tr/`: `trc0b*` (5) | No | Stinger boss, Panel Opener, ladder down to `tr03` |
| 12 (`0x0C`) | `tr0c` | `tr` | 2F | Ecliptic Salon / 2F Cabin Corridor | `room/tr/tr0c.arc`; `room/hd/tr/`: `trc0c*` (2); `room/pc/tr/`: `trc0c*` (2) | No | Leech eggs, First-Class Cabin door, Ice Pick, stairs down to `tr06` |
| 13 (`0x0D`) | `tr0d` | `tr` | 2F | First-Class Cabin | `room/tr/tr0d.arc`; `room/hd/tr/`: `trc0d*` (2), `tru0d*` (1) | No | Costume closet, Hunting Gun |
| 14 (`0x0E`) | `tr0e` | `tr` | 3F/Roof, 2F | Damaged 2F Cabin | `room/tr/tr0e.arc`; `room/hd/tr/`: `trc0e*` (4), `tru0e*` (1); `room/pc/tr/`: `trc0e*` (4) | No | Cracked floor/roof drop, Jewelry Box, Knife |
| 15 (`0x0F`) | `tr0f` | `tr` | 2F | Dining Car 2F | `room/tr/tr0f.arc`; `room/hd/tr/`: `trc0f*` (3), `tru0f*` (1) | No | Ladder to Roof `tr11`, Mimicry Marcus intro, stairs to `tr08` |
| 16 (`0x10`) | `tr10` | `tr` | 1F | Car 101–102 Passenger Corridor (variant) | `room/tr/tr10.arc`; `room/hd/tr/`: `trc10*` (2) | No | `bgchange` of `tr02` flag `0x0041`; uses `event\tr02`; Broken window after Edward enters |
| 17 (`0x11`) | `tr11` | `tr` | 3F/Roof, 2F | Train Roof & 2F Service Lift Room | `room/tr/tr11.arc`; `room/hd/tr/`: `trc11*` (5), `tru11*` (3); `room/pc/tr/`: `trc11*` (3) | No | Power cable on roof + locked 2F service lift pantry, Train Key, Ice Pick lock |
| 18 (`0x12`) | `tr12` | `tr` | — | Car 101–102 Passenger Corridor (unused stub) | `room/tr/tr12.arc`; *(no `scene/` arc)* | No | canon `tr02`; Shadows only; no `scene/tr12.arc`, 0 cuts in `maploc` |
| 19 (`0x13`) | `tr13` | `tr` | — | Car 101–102 Passenger Corridor (unused stub) | `room/tr/tr13.arc`; *(no `scene/` arc)* | No | canon `tr02`; Shadows only; no `scene/tr13.arc`, 0 cuts in `maploc` |
| 20 (`0x14`) | `tr14` | `tr` | — | Conductor's Office (unused variant stub) | `room/tr/tr14.arc`; *(no `scene/` arc)* | No | `bgchange` of `tr03` flag `0x0058`; Shadows/filters only; no `scene/tr14.arc`, 0 cuts in `maploc` |
| 21 (`0x15`) | `tr15` | `tr` | 1F | Kitchen (variant) | `room/tr/tr15.arc`; `room/hd/tr/`: `trc15*` (4); `room/pc/tr/`: `trc15*` (2) | No | `bgchange` of `tr08` flag `0x005C`; uses `event\tr08`; Power restored from roof `tr11` |
| 22 (`0x16`) | `tr16` | `tr` | 2F | Bar / Car 201 (variant) | `room/tr/tr16.arc`; `room/hd/tr/`: `trc16*` (4); `room/pc/tr/`: `trc16*` (4) | No | `bgchange` of `tr0b` flag `0x004E`; uses `event\tr0b`; Post-Stinger / ceiling hole |
| 23 (`0x17`) | `tr17` | `tr` | — | Ecliptic Salon / 2F Cabin Corridor (unused slot) | *(no `scene/` arc)* | No | canon `tr0c`; No room/scene arcs, 0 cuts in `maploc` |
| 24 (`0x18`) | `tr18` | `tr` | 2F | Ecliptic Salon / 2F Cabin Corridor (variant) | `room/tr/tr18.arc`; `room/hd/tr/`: `trc18*` (5); `room/pc/tr/`: `trc18*` (3) | No | `bgchange` of `tr0c` flag `0x005E`; uses `event\tr0c`; After `tr0e` event |
| 25 (`0x19`) | `tr19` | `tr` | — | Train Roof & 2F Service Lift Room (unused stub) | `room/tr/tr19.arc`; *(no `scene/` arc)* | No | canon `tr11`; Shadows/stef only; no `scene/tr19.arc`, 0 cuts in `maploc` |
| 26 (`0x1A`) | `tr1a` | `tr` | 1F | Rear Deck (variant) | `room/tr/tr1a.arc`; `room/hd/tr/`: `trc1a*` (1); `room/pc/tr/`: `trc1a*` (1) | No | `bgchange` of `tr0a` flag `0x006E`; uses `event\tr0a`; Hookshot released / rear deck changed |
| 27 (`0x1B`) | `tr1b` | `tr` | 1F | Car 101–102 Passenger Corridor (moving train variant) | `room/tr/tr1b.arc`; `room/hd/tr/`: `trc1b*` (6); `room/pc/tr/`: `trc1b*` (6) | No | `bgchange` of `tr02` flag `0x0040`; uses `event\tr02`; Train accelerating after `tr0f` cutscene |
| 28 (`0x1C`) | `tr1c` | `tr` | 1F | Cabin (Save Room — moving train variant) | `room/tr/tr1c.arc`; `room/hd/tr/`: `trc1c*` (2); `room/pc/tr/`: `trc1c*` (1) | Yes (`Cabin`, id 1 via `event\tr04`) | `bgchange` of `tr04` flag `0x0040`; uses `event\tr04`; Train accelerating |
| 29 (`0x1D`) | `tr1d` | `tr` | 1F | Passenger Cabin 102 (moving train variant) | `room/tr/tr1d.arc`; `room/hd/tr/`: `trc1d*` (2); `room/pc/tr/`: `trc1d*` (2) | No | `bgchange` of `tr05` flag `0x0040`; uses `event\tr05`; Train accelerating |
| 30 (`0x1E`) | `tr1e` | `tr` | 1F | Car 103 Passenger Corridor (moving train variant) | `room/tr/tr1e.arc`; `room/hd/tr/`: `trc1e*` (4); `room/pc/tr/`: `trc1e*` (4) | No | `bgchange` of `tr06` flag `0x0040`; uses `event\tr06`; Train accelerating |
| 31 (`0x1F`) | `tr1f` | `tr` | 1F | Dining Car 1F (moving train variant) | `room/tr/tr1f.arc`; `room/hd/tr/`: `trc1f*` (3); `room/pc/tr/`: `trc1f*` (3) | No | `bgchange` of `tr07` flag `0x0040`; uses `event\tr07`; Train accelerating |
| 32 (`0x20`) | `tr20` | `tr` | 2F | Ecliptic Salon / 2F Cabin Corridor (moving train variant) | `room/tr/tr20.arc`; `room/hd/tr/`: `trc20*` (3); `room/pc/tr/`: `trc20*` (2) | No | `bgchange` of `tr0c` flag `0x0040`; uses `event\tr0c`; Train accelerating |
| 33 (`0x21`) | `tr21` | `tr` | 2F | Dining Car 2F (moving train variant) | `room/tr/tr21.arc`; `room/hd/tr/`: `trc21*` (3); `room/pc/tr/`: `trc21*` (3) | No | `bgchange` of `tr0f` flag `0x0040`; uses `event\tr0f`; Train accelerating |
| 34 (`0x22`) | `tr22` | `tr` | 1F | Kitchen (moving train variant) | `room/tr/tr22.arc` | No | `bgchange` of `tr08` flag `0x0040`; uses `event\tr08`; Train accelerating; 0 `hd/`/`pc/` cuts |
| 35 (`0x23`) | `tr23` | `tr` | — | Bar / Car 201 (unused stub) | `room/tr/tr23.arc`; *(no `scene/` arc)* | No | canon `tr0b`; Shadows only; no `scene/tr23.arc`, 0 cuts in `maploc` |
| 36 (`0x24`) | `sh00` | `sh` | 1F, 2F | Main Hall | `room/sh/sh00.arc`; `room/hd/sh/`: `shc00*` (17), `shu00*` (1) | Yes (`Hall`, id 2) | Marcus portrait secret passage to `dm00`, Good/Evil scales, Knight doors, sewer ladder to `sh1f` |
| 37 (`0x25`) | `sh01` | `sh` | 1F | Dining Room | `room/sh/sh01.arc`; `room/hd/sh/`: `shc01*` (7) | No | Fire/Wind motif doors; connects `sh00`, `sh02`, `sh06` |
| 38 (`0x26`) | `sh02` | `sh` | 1F | Kitchen / Pantry | `room/sh/sh02.arc`; `room/hd/sh/`: `shc02*` (3); `room/pc/sh/`: `shc02*` (1) | No | Broken fridge, Lighter Fluid; off `sh01` |
| 39 (`0x27`) | `sh03` | `sh` | 1F | Projector Room / Auditorium | `room/sh/sh03.arc`; `room/hd/sh/`: `shc03*` (5), `shu03*` (5); `room/pc/sh/`: `shc03*` (4) | No | Microfilm projector, MO Disk; off `sh04` |
| 40 (`0x28`) | `sh04` | `sh` | 1F | 1F East Corridor (Clock Door) | `room/sh/sh04.arc`; `room/hd/sh/`: `shc04*` (4); `room/pc/sh/`: `shc04*` (2) | No | Clock-engraved door; connects `sh00`, `sh03`, `sh05` |
| 41 (`0x29`) | `sh05` | `sh` | 1F | Restroom | `room/sh/sh05.arc`; `room/hd/sh/`: `shc05*` (4); `room/pc/sh/`: `shc05*` (4) | No | Gas Tank, Empty Bottle; off `sh04` |
| 42 (`0x2A`) | `sh06` | `sh` | 1F | Boiler Room | `room/sh/sh06.arc`; `room/hd/sh/`: `shc06*` (9) | No | Steam-blocked passage, stairs down to `dm04`; connects `sh01`, `sh08`, `dm04` |
| 43 (`0x2B`) | `sh07` | `sh` | 3F/Roof | Observatory | `room/sh/sh07.arc`; `room/hd/sh/`: `shc07*` (7), `shu07*` (1) | No | 3-tablet "Three Fundamental Principles" panel; lowers to Church `ch00` |
| 44 (`0x2C`) | `sh08` | `sh` | 1F | 1F Storage Room | `room/sh/sh08.arc`; `room/hd/sh/`: `shc08*` (4) | No | Shotgun, Black Statue, ladder up to `sh1c`; connects `sh06`–`sh1c` |
| 45 (`0x2D`) | `sh09` | `sh` | 1F, 3F/Roof | Courtyard & Exterior Cargo Lift | `room/sh/sh09.arc`; `room/hd/sh/`: `shc09*` (14), `shu09*` (1); `room/pc/sh/`: `shc09*` (14) | No | Battery-powered lift, collapsed bridge, Discipline Tablet |
| 46 (`0x2E`) | `sh0a` | `sh` | 1F, 2F | Main Hall (variant — Knight swords raised) | `room/sh/sh0a.arc`; `room/hd/sh/`: `shc0a*` (2) | Yes (`Hall`, id 2 via `event\sh00`) | `bgchange` of `sh00` flag `0x001A`; uses `event\sh00`; Knight door swords raised |
| 47 (`0x2F`) | `sh0b` | `sh` | 2F | Conference Room (Save Room) | `room/sh/sh0b.arc`; `room/hd/sh/`: `shc0b*` (11), `shu0b*` (1) | Yes (`Conference Room`, id 3) | MO Disk passcode terminal (`2D`/`47`/`0A`), Knight door, Regulations for Trainees |
| 48 (`0x30`) | `sh0c` | `sh` | 2F | 2F West Portrait Corridor | `room/sh/sh0c.arc`; `room/hd/sh/`: `shc0c*` (4) | No | Fire motif door, women portraits/statues; connects `sh0b`, `sh0e`, `sh0f` |
| 49 (`0x31`) | `sh0d` | `sh` | 2F | Infirmary / Medical Room | `room/sh/sh0d.arc`; `room/hd/sh/`: `shc0d*` (3) | No | Dusty armor, blood-stained bed, First Investigation Unit Notes; off `sh11` |
| 50 (`0x32`) | `sh0e` | `sh` | 2F, 3F/Roof | Library & 3F Clock Tower | `room/sh/sh0e.arc`; `room/hd/sh/`: `shc0e*` (12), `shu0e*` (3) | No | Candle statue, Crank Handle lift, giant clock puzzle, Microfilm A, Training Facility Map |
| 51 (`0x33`) | `sh0f` | `sh` | 2F | Director's Study (Dark Room) | `room/sh/sh0f.arc`; `room/hd/sh/`: `shc0f*` (4), `shu0f*` (2) | No | Light switch, Iron Needle, Assistant Director's Diary; off `sh0c` |
| 52 (`0x34`) | `sh10` | `sh` | 2F | 2F Archive / Study (Book of Good) | `room/sh/sh10.arc`; `room/hd/sh/`: `shc10*` (4), `shu10*` (1) | No | Anatomy/biology shelves, Book of Good, Grenades; off `sh0e` |
| 53 (`0x35`) | `sh11` | `sh` | 2F | 2F North-West Corridor (Wind Door) | `room/sh/sh11.arc`; `room/hd/sh/`: `shc11*` (5) | No | Wind motif door, lit candle; connects `sh0b`, `sh0d`, `sh12` |
| 54 (`0x36`) | `sh12` | `sh` | 2F | Chess Study | `room/sh/sh12.arc`; `room/hd/sh/`: `shc12*` (4), `shu12*` (1) | No | Giant chessboard puzzle, Book of Evil, Ink Ribbon; off `sh11` |
| 55 (`0x37`) | `sh13` | `sh` | 2F | 2F Trophy / Fireplace Room | `room/sh/sh13.arc`; `room/hd/sh/`: `shc13*` (4), `shu13*` (1) | No | Crank Handle, Notice to All Staff; off `sh00` |
| 56 (`0x38`) | `sh14` | `sh` | 2F | 2F East Study / Reading Room | `room/sh/sh14.arc`; `room/hd/sh/`: `shc14*` (4); `room/pc/sh/`: `shc14*` (1) | No | Lit fireplace, Microfilm B, A Verse of Poetry; off `sh00` |
| 57 (`0x39`) | `sh15` | `sh` | 2F | Art Storage Room | `room/sh/sh15.arc`; `room/hd/sh/`: `shc15*` (3) | No | Water motif door, broken grandfather clock, Grenade Launcher, White Statue; connects `sh1d`–`sh16` |
| 58 (`0x3A`) | `sh16` | `sh` | 2F | 2F East Wing Corridor | `room/sh/sh16.arc`; `room/hd/sh/`: `shc16*` (3) | No | Connects `sh15`, `sh17`, `sh1a`, `sh1b` |
| 59 (`0x3B`) | `sh17` | `sh` | 2F | 2F Lab Antechamber | `room/sh/sh17.arc`; `room/hd/sh/`: `shc17*` (3) | No | Connects `sh16`, `sh18`, `sh19` |
| 60 (`0x3C`) | `sh18` | `sh` | 2F | 2F Dissection / Specimen Lab | `room/sh/sh18.arc`; `room/hd/sh/`: `shc18*` (5) | No | Bone fragments, worn lab gear; off `sh17` |
| 61 (`0x3D`) | `sh19` | `sh` | 2F | 2F Workshop (Vise Room) | `room/sh/sh19.arc`; `room/hd/sh/`: `shc19*` (5) | No | Vise gripping Obedience Tablet; off `sh17` |
| 62 (`0x3E`) | `sh1a` | `sh` | 2F | Bar / Piano Room | `room/sh/sh1a.arc`; `room/hd/sh/`: `shc1a*` (6), `shu1a*` (1); `room/pc/sh/`: `shc1a*` (3) | No | Billy plays piano to open Battery alcove; off `sh16` |
| 63 (`0x3F`) | `sh1b` | `sh` | 2F | Broadcast / Surveillance Room | `room/sh/sh1b.arc`; `room/hd/sh/`: `shc1b*` (5) | No | Broadcasting gear, Vise Handle; off `sh16` |
| 64 (`0x40`) | `sh1c` | `sh` | 2F | 2F West Balcony / Walkway | `room/sh/sh1c.arc`; `room/hd/sh/`: `shc1c*` (7); `room/pc/sh/`: `shc1c*` (5) | No | Ladder down to `sh08`; connects `sh08`, `sh0b`, `sh07` |
| 65 (`0x41`) | `sh1d` | `sh` | 2F, 3F/Roof | Animal Culture Hall (Centurion Boss) | `room/sh/sh1d.arc`; `room/hd/sh/`: `shc1d*` (14), `shu1d*` (1) | No | Chain winch, cage, Centurion boss, Fire Key `68`, Knight door |
| 66 (`0x42`) | `sh1e` | `sh` | B1F | Train Wreckage / Underground Elevator Lobby | `room/sh/sh1e.arc`; `room/hd/sh/`: `shc1e*` (7) | No | Arrival after train crash; connects `sh1f` and Main Elevator `pl19` Lv1 |
| 67 (`0x43`) | `sh1f` | `sh` | B1F | Underground Sewer | `room/sh/sh1f.arc`; `room/hd/sh/`: `shc1f*` (5) | No | Sewage pipes, ladder up to `sh00`; connects `sh1e`–`sh00` |
| 68 (`0x44`) | `sh20` | `sh` | 2F | Observatory (variant — lowered) | `room/sh/sh20.arc`; `room/hd/sh/`: `shc20*` (3) | No | `bgchange` of `sh07` flag `0x0081`; uses `event\sh07`; `maploc` floor `2F`; opens path to `ch00` |
| 69 (`0x45`) | `sh21` | `sh` | — | Unused stub | `room/sh/sh21.arc`; *(no `scene/` arc)* | No | Shadows only; no `scene/sh21.arc`, 0 cuts in `maploc` |
| 70 (`0x46`) | `sh22` | `sh` | 2F | Conference Room (variant 1) | `room/sh/sh22.arc` | Yes (`Conference Room`, id 3 via `event\sh0b`) | `bgchange` of `sh0b` flag `0x00A5`; uses `event\sh0b`; 0 `hd/` cuts |
| 71 (`0x47`) | `sh23` | `sh` | 2F | Conference Room (variant 2) | `room/sh/sh23.arc` | Yes (`Conference Room`, id 3 via `event\sh0b`) | `bgchange` of `sh0b` flag `0x00A6`; uses `event\sh0b`; 0 `hd/` cuts |
| 72 (`0x48`) | `sh24` | `sh` | 2F | Conference Room (variant — Knight swords raised) | `room/sh/sh24.arc`; `room/hd/sh/`: `shc24*` (3) | Yes (`Conference Room`, id 3 via `event\sh0b`) | `bgchange` of `sh0b` flag `0x001A`; uses `event\sh0b`; Knight door swords raised |
| 73 (`0x49`) | `sh25` | `sh` | 2F | Director's Study (variant — lights on) | `room/sh/sh25.arc`; `room/hd/sh/`: `shc25*` (4) | No | `bgchange` of `sh0f` flag `0x0095`; uses `event\sh0f`; Light switch toggled |
| 74 (`0x4A`) | `sh26` | `sh` | 2F | 2F Trophy / Fireplace Room (variant) | `room/sh/sh26.arc`; `room/hd/sh/`: `shc26*` (2) | No | `bgchange` of `sh13` flag `0x0098`; uses `event\sh13`; Clock/puzzle state changed |
| 75 (`0x4B`) | `sh27` | `sh` | 2F | 2F West Balcony (variant — Observatory lowered) | `room/sh/sh27.arc`; `room/hd/sh/`: `shc27*` (1) | No | `bgchange` of `sh1c` flag `0x0081`; uses `event\sh1c`; Observatory bridge lowered |
| 76 (`0x4C`) | `sh28` | `sh` | B1F | Train Wreckage / Underground Elevator Lobby (variant) | `room/sh/sh28.arc`; `room/hd/sh/`: `shc28*` (9) | No | `bgchange` of `sh1e` flag `0x00F7`; uses `event\sh1e`; Main Elevator active (`0x00F7` from `bt02`) |
| 77 (`0x4D`) | `sh29` | `sh` | 1F, 2F | Main Hall (variant — Marcus portrait opened) | `room/sh/sh29.arc`; `room/hd/sh/`: `shc29*` (3) | Yes (`Hall`, id 2 via `event\sh00`) | `bgchange` of `sh00` flag `0x0090`; uses `event\sh00`; Marcus portrait opened |
| 78 (`0x4E`) | `sh2a` | `sh` | 2F, 3F/Roof, off-map | Animal Culture Hall (variant — chain wound) | `room/sh/sh2a.arc`; `room/hd/sh/`: `shc2a*` (2) | No | `bgchange` of `sh1d` flag `0x00B2`; uses `event\sh1d`; Cage lifted; `maploc` includes 1 off-map cut |
| 79 (`0x4F`) | `sh2b` | `sh` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 80 (`0x50`) | `sh2c` | `sh` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 81 (`0x51`) | `sh2d` | `sh` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 82 (`0x52`) | `sh2e` | `sh` | 2F, 3F/Roof | Library & 3F Clock Tower (variant 3) | `room/sh/sh2e.arc`; `room/hd/sh/`: `shc2e*` (2) | No | `bgchange` of `sh0e` flag `0x00AE`; uses `event\sh0e`; Clock / lift state variant |
| 83 (`0x53`) | `sh2f` | `sh` | 2F, 3F/Roof | Animal Culture Hall (variant — Knight swords raised) | `room/sh/sh2f.arc`; `room/hd/sh/`: `shc2f*` (2) | No | `bgchange` of `sh1d` flag `0x001A`; uses `event\sh1d`; Knight door swords raised |
| 84 (`0x54`) | `sh30` | `sh` | 2F, 3F/Roof | Library & 3F Clock Tower (variant 1) | `room/sh/sh30.arc`; `room/hd/sh/`: `shc30*` (2); `room/pc/sh/`: `shc30*` (2) | No | `bgchange` of `sh0e` flag `0x00AC`; uses `event\sh0e`; Clock / lift state variant |
| 85 (`0x55`) | `sh31` | `sh` | 2F, 3F/Roof | Library & 3F Clock Tower (variant 2) | `room/sh/sh31.arc` | No | `bgchange` of `sh0e` flag `0x00AD`; uses `event\sh0e`; Clock / lift state variant; 0 `hd/` cuts |
| 86 (`0x56`) | `dm00` | `dm` | B1F | B1F Basement Corridor | `room/dm/dm00.arc`; `room/hd/dm/`: `dmc00*` (8) | No | Behind Marcus portrait from `sh00`, Giant Spiders; connects `sh00`, `dm01`, `dm03` |
| 87 (`0x57`) | `dm01` | `dm` | B1F | B1F Guard / Locker Room | `room/dm/dm01.arc`; `room/hd/dm/`: `dmc01*` (4) | No | Busted locker, stained bed, Gas Tank; connects `dm00`–`dm02` |
| 88 (`0x58`) | `dm02` | `dm` | B1F | B1F Torture Room / Power Control | `room/dm/dm02.arc`; `room/hd/dm/`: `dmc02*` (4), `dmu02*` (1) | No | 5-switch Power Supply Control Panel, electric chair, Rebecca pit trap; connects `dm01` and vent from `dm0b` |
| 89 (`0x59`) | `dm03` | `dm` | B1F | Observation Room (Save Room) | `room/dm/dm03.arc`; `room/hd/dm/`: `dmc03*` (3) | Yes (`Observation Room`, id 4) | Ink Ribbon, Training Facility Basement Map, Inmates List; connects `dm00`–`dm0b` |
| 90 (`0x5A`) | `dm04` | `dm` | B2F | B2F Animal Statue Hall | `room/dm/dm04.arc`; `room/hd/dm/`: `dmc04*` (13), `dmu04*` (6) | No | Six Souls animal brazier riddle; connects `sh06`, `dm05`, `dm06`, `dm07`, `dm09` |
| 91 (`0x5B`) | `dm05` | `dm` | B2F | Basement 2F (Save Room / Pit Room) | `room/dm/dm05.arc`; `room/hd/dm/`: `dmc05*` (2) | Yes (`Basement 2F`, id 13) | Ink Ribbon, collapsed ceiling pit where Billy saves Rebecca; off `dm04` |
| 92 (`0x5C`) | `dm06` | `dm` | B2F | B2F Prison Cell / Quarters | `room/dm/dm06.arc`; `room/hd/dm/`: `dmc06*` (3) | No | Sparse bed, Management Trainee's Diary; off `dm04` |
| 93 (`0x5D`) | `dm07` | `dm` | B2F | B2F Unity Tablet Room | `room/dm/dm07.arc`; `room/hd/dm/`: `dmc07*` (2) | No | Unlocked by `dm04` animal puzzle, Unity Tablet; off `dm04` |
| 94 (`0x5E`) | `dm08` | `dm` | B3F | B3F Drainage Tunnel | `room/dm/dm08.arc`; `room/hd/dm/`: `dmc08*` (3); `room/pc/dm/`: `dmc08*` (1) | No | Factory drainage, Locker Key; off `dm09` |
| 95 (`0x5F`) | `dm09` | `dm` | B3F | B3F Spider Corridor | `room/dm/dm09.arc`; `room/hd/dm/`: `dmc09*` (6) | No | Connects `dm04` stairs, `dm08`, `dm0a` |
| 96 (`0x60`) | `dm0a` | `dm` | B3F | B3F B.O.W. Combat Arena / Armory | `room/dm/dm0a.arc`; `room/hd/dm/`: `dmc0a*` (14), `dmu0a*` (1) | No | 3-button battle sequence with Hunters, Water Key `70`, Duralumin Case; off `dm09` |
| 97 (`0x61`) | `dm0b` | `dm` | B1F | B1F Air Vent Room | `room/dm/dm0b.arc`; `room/hd/dm/`: `dmc0b*` (5) | No | Billy boosts Rebecca into air vent to `dm02`; off `dm03` |
| 98 (`0x62`) | `dm0c` | `dm` | B1F | B1F Torture Room / Power Control (variant — power restored) | `room/dm/dm0c.arc`; `room/hd/dm/`: `dmc0c*` (2) | No | `bgchange` of `dm02` flag `0x00C0`; uses `event\dm02`; Backup power supply online |
| 99 (`0x63`) | `ch00` | `ch` | 1F | Church Courtyard / Exterior | `room/ch/ch00.arc`; `room/hd/ch/`: `chc00*` (16), `chu00*` (1); `room/pc/ch/`: `chc00*` (14) | No | Cliffside lake view, elevator circuit breaker, ladder to `ch02`; connects `sh07`, `ch01`, `ch02`, `ch20` |
| 100 (`0x64`) | `ch01` | `ch` | 1F | Church Interior (Infected Bat Boss) | `room/ch/ch01.arc`; `room/hd/ch/`: `chc01*` (4) | No | Altar, Infected Bat boss, Hookshot hole to `ch02`; connects `ch00`, `ch0f`, `ch02` |
| 101 (`0x65`) | `ch02` | `ch` | 2F | Church Roof / Bell Tower | `room/ch/ch02.arc`; `room/hd/ch/`: `chc02*` (2); `room/pc/ch/`: `chc02*` (1) | No | Ladder down to `ch00`, hole above `ch01` |
| 102 (`0x66`) | `ch03` | `ch` | B2F | Lab Cable Car Platform | `room/ch/ch03.arc`; `room/hd/ch/`: `chc03*` (7), `chu03*` (1) | No | Cable Car lever, Hookshot ceiling hole to `ch05`, Output Reg. Coil; connects `ch04`, `ch05`, `ch0c` |
| 103 (`0x67`) | `ch04` | `ch` | B2F, B1F | Lab Central Hall / Stairwell | `room/ch/ch04.arc`; `room/hd/ch/`: `chc04*` (10), `chu04*` (2) | No | 2-level hub with combination lock Dial door, Marcus bust door, Breeding Rm. door; connects `ch20`, `ch03`, `ch05`, `ch06`, `ch0a`, `ch0b`, `ch0d`, `ch0e` |
| 104 (`0x68`) | `ch05` | `ch` | B1F | Machine Room (Cable Car Control / Save Room) | `room/ch/ch05.arc`; `room/hd/ch/`: `chc05*` (8), `chu05*` (1) | Yes (`Machine Room`, id 6) | Input/Output Reg. Coil panel, ladder to `ch03`; connects `ch04`–`ch03` |
| 105 (`0x69`) | `ch06` | `ch` | B1F | Lab Gas / Sterilization Chamber | `room/ch/ch06.arc`; `room/hd/ch/`: `chc06*` (5), `chu06*` (1); `room/pc/ch/`: `chc06*` (3) | No | Sterilizing Agent pump, Breeding Rm. Key, Leech Growth Records; connects `ch04`–`ch08` |
| 106 (`0x6A`) | `ch07` | `ch` | B2F | Lab Study / Antiques Room | `room/ch/ch07.arc`; `room/hd/ch/`: `chc07*` (3), `chu07*` (1) | No | Switchboard, stuffed eagle, Green Leech Charm; off `ch0e` |
| 107 (`0x6B`) | `ch08` | `ch` | B1F | Operating Room | `room/ch/ch08.arc`; `room/hd/ch/`: `chc08*` (6), `chu08*` (2) | No | Leech Charm door, item chute to `ch0d` Reference Room, Investigator's Report; connects `ch06`–`ch09` |
| 108 (`0x6C`) | `ch09` | `ch` | B1F | Morgue / Body Storage | `room/ch/ch09.arc`; `room/hd/ch/`: `chc09*` (4) | No | Gas generator, body bags, Sterilizing Agent; off `ch08` |
| 109 (`0x6D`) | `ch0a` | `ch` | B1F | Breeding Room | `room/ch/ch0a.arc`; `room/hd/ch/`: `chc0a*` (4) | No | Smashed human-sized B.O.W. cages, Hunters, Dial, B.O.W. Report; off `ch04` |
| 110 (`0x6E`) | `ch0b` | `ch` | B1F | Leech Specimen / Capsule Lab | `room/ch/ch0b.arc`; `room/hd/ch/`: `chc0b*` (6), `chu0b*` (2) | No | Glowing leech capsule button, Lab Map, Leech Capsule, floor hole above `ch0d`; off `ch04` |
| 111 (`0x6F`) | `ch0c` | `ch` | B2F | Cable Car Interior | `room/ch/ch0c.arc` | No | Cable Car controls, Magnum; travels `ch03` <-> `bt00`, 0 `hd/` cuts |
| 112 (`0x70`) | `ch0d` | `ch` | B2F | Library / Reference Room (Save Room) | `room/ch/ch0d.arc`; `room/hd/ch/`: `chc0d*` (6), `chu0d*` (1) | Yes (`Library`, id 7) | Hookshot hole up to `ch0b`, item chute to `ch08`, Marcus' Diary 2; off `ch04` |
| 113 (`0x71`) | `ch0e` | `ch` | B2F | Marcus' Study / Record Room | `room/ch/ch0e.arc`; `room/hd/ch/`: `chc0e*` (4); `room/pc/ch/`: `chc0e*` (3) | No | Record player, "Woman in Love with a Dead Man" painting, Input Reg. Coil; connects `ch04`–`ch07` |
| 114 (`0x72`) | `ch0f` | `ch` | 1F | Church Save Room | `room/ch/ch0f.arc`; `room/hd/ch/`: `chc0f*` (2) | Yes (`Church`, id 5) | Young man statue, Ink Ribbon, Napalm Grenades; off `ch01` |
| 115 (`0x73`) | `ch10` | `ch` | 1F | Church Courtyard (variant — elevator powered) | `room/ch/ch10.arc`; `room/hd/ch/`: `chc10*` (5); `room/pc/ch/`: `chc10*` (5) | No | `bgchange` of `ch00` flag `0x00D4`; uses `event\ch00`; Circuit breaker raised |
| 116 (`0x74`) | `ch11` | `ch` | 1F | Church Interior (variant 2) | `room/ch/ch11.arc`; `room/hd/ch/`: `chc11*` (4) | No | `bgchange` of `ch01` flag `0x00D6`; uses `event\ch01`; Post-boss / chandelier state |
| 117 (`0x75`) | `ch12` | `ch` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 118 (`0x76`) | `ch13` | `ch` | B2F | Lab Cable Car Platform (variant — lever pulled) | `room/ch/ch13.arc`; `room/hd/ch/`: `chc13*` (7) | No | `bgchange` of `ch03` flag `0x0016`; uses `event\ch03`; Platform state changed |
| 119 (`0x77`) | `ch14` | `ch` | B2F | Lab Cable Car Platform (variant — power active) | `room/ch/ch14.arc`; `room/hd/ch/`: `chc14*` (8) | No | `bgchange` of `ch03` flag `0x00D8`; uses `event\ch03`; Cable Car power restored |
| 120 (`0x78`) | `ch15` | `ch` | B2F | Lab Cable Car Platform (variant — car departed) | `room/ch/ch15.arc`; `room/hd/ch/`: `chc15*` (7) | No | `bgchange` of `ch03` flag `0x00EA`; uses `event\ch03`; Cable Car departed to Factory |
| 121 (`0x79`) | `ch16` | `ch` | — | Unused stub | `room/ch/ch16.arc`; *(no `scene/` arc)* | No | `room/ch/ch16.arc` (`effect\stef\ch16` only); no `scene/ch16.arc`, 0 cuts in `maploc` |
| 122 (`0x7A`) | `ch17` | `ch` | B1F | Machine Room (variant — lever pulled) | `room/ch/ch17.arc`; `room/hd/ch/`: `chc17*` (4) | Yes (`Machine Room`, id 6 via `event\ch05`) | `bgchange` of `ch05` flag `0x0016`; uses `event\ch05`; Lever pulled state |
| 123 (`0x7B`) | `ch18` | `ch` | B1F | Machine Room (variant — power active) | `room/ch/ch18.arc`; `room/hd/ch/`: `chc18*` (4) | Yes (`Machine Room`, id 6 via `event\ch05`) | `bgchange` of `ch05` flag `0x00D8`; uses `event\ch05`; Cable Car power active state |
| 124 (`0x7C`) | `ch19` | `ch` | B1F | Machine Room (variant — car departed) | `room/ch/ch19.arc`; `room/hd/ch/`: `chc19*` (2) | Yes (`Machine Room`, id 6 via `event\ch05`) | `bgchange` of `ch05` flag `0x00EA`; uses `event\ch05`; Cable Car departed state |
| 125 (`0x7D`) | `ch1a` | `ch` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 126 (`0x7E`) | `ch1b` | `ch` | B1F | Leech Specimen Lab (variant — capsule triggered) | `room/ch/ch1b.arc`; `room/hd/ch/`: `chc1b*` (4) | No | `bgchange` of `ch0b` flag `0x00E9`; uses `event\ch0b`; Capsule event active |
| 127 (`0x7F`) | `ch1c` | `ch` | B2F | Cable Car Interior (variant 1) | `room/ch/ch1c.arc`; `room/hd/ch/`: `chc1c*` (2) | No | `bgchange` of `ch0c` flag `0x0117`; uses `event\ch0c`; Cable Car transit state |
| 128 (`0x80`) | `ch1d` | `ch` | B2F | Cable Car Interior (variant — arrived at Factory) | `room/ch/ch1d.arc` | No | `bgchange` of `ch0c` flag `0x00EA`; uses `event\ch0c`; Arrived at `bt00`; 0 `hd/` cuts |
| 129 (`0x81`) | `ch1e` | `ch` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 130 (`0x82`) | `ch1f` | `ch` | 1F | Church Interior (variant 1) | `room/ch/ch1f.arc`; `room/hd/ch/`: `chc1f*` (1) | No | `bgchange` of `ch01` flag `0x00D5`; uses `event\ch01`; Infected Bat encounter state |
| 131 (`0x83`) | `ch20` | `ch` | 1F | Church–Laboratory Elevator | `room/ch/ch20.arc`; `room/hd/ch/`: `chc20*` (1); `room/pc/ch/`: `chc20*` (1) | No | Elevator connecting `ch00` <-> `ch04` |
| 132 (`0x84`) | `bt00` | `bt` | B1F, 1F | Factory Cable Car Station | `room/bt/bt00.arc`; `room/hd/bt/`: `btc00*` (5) | No | Arrival from `ch0c`; connects `ch0c`, `bt01`, `bt02` |
| 133 (`0x85`) | `bt01` | `bt` | B1F | Factory B1F Elevator Hall | `room/bt/bt01.arc`; `room/hd/bt/`: `btc01*` (5) | No | Storage boxes; connects `bt00` and Main Elevator `pl19` Lv2 |
| 134 (`0x86`) | `bt02` | `bt` | 1F, B1F, B4F | Factory Turntable / Marshaling Yard | `room/bt/bt02.arc`; `room/hd/bt/`: `btc02*` (16); `room/pc/bt/`: `btc02*` (8) | No | RE2 turntable & Security Room exterior, Proto Tyrant 1 boss, Elevator Key, Dial; connects `bt00`, `bt03`, `bt04`, `pl19` Lv3 |
| 135 (`0x87`) | `bt03` | `bt` | B1F | Factory B.O.W. Capsule Room | `room/bt/bt03.arc`; `room/hd/bt/`: `btc03*` (5), `btu03*` (2) | No | Giant humanoid capsule, Factory/Up Key `73`; off `bt02` |
| 136 (`0x88`) | `bt04` | `bt` | 1F, off-map | Panel Room (Turntable Control / Save Room) | `room/bt/bt04.arc`; `room/hd/bt/`: `btc04*` (3) | Yes (`Panel Room`, id 8) | Up Key turntable panel, Factory Map, Ink Ribbon; off `bt02`, `maploc` includes off-map cuts |
| 137 (`0x89`) | `bt05` | `bt` | B1F, 1F | Factory Cable Car Station (variant — car docked) | `room/bt/bt05.arc`; `room/hd/bt/`: `btc05*` (4) | No | `bgchange` of `bt00` flag `0x00EA`; uses `event\bt00`; Cable Car arrived from `ch0c` |
| 138 (`0x8A`) | `bt06` | `bt` | 1F | Factory Turntable (variant — raised to 1F) | `room/bt/bt06.arc`; `room/hd/bt/`: `btc06*` (6) | No | `bgchange` of `bt02` flag `0x00F2`; uses `event\bt02`; Turntable raised from `bt04` |
| 139 (`0x8B`) | `bt07` | `bt` | B4F | Factory Turntable (variant — lowered to B4F) | `room/bt/bt07.arc`; `room/hd/bt/`: `btc07*` (2) | No | `bgchange` of `bt02` flag `0x00F3`; uses `event\bt02`; Turntable lowered after Proto Tyrant 1 |
| 140 (`0x8C`) | `bt08` | `bt` | B4F, 1F, B1F | Factory Turntable (variant — Main Elevator active) | `room/bt/bt08.arc`; `room/hd/bt/`: `btc08*` (5); `room/pc/bt/`: `btc08*` (4) | No | `bgchange` of `bt02` flag `0x00F7`; uses `event\bt02`; Elevator Key inserted |
| 141 (`0x8D`) | `pl00` | `pl` | B5F | Treatment Plant B5F Elevator Entrance | `room/pl/pl00.arc`; `room/hd/pl/`: `plc00*` (2); `room/pc/pl/`: `plc00*` (1) | No | Raging water below; connects `pl19` Lv4 – `pl01` |
| 142 (`0x8E`) | `pl01` | `pl` | B5F, B6F | Control Room (Dam Area Power Supply / Save Room) | `room/pl/pl01.arc`; `room/hd/pl/`: `plc01*` (6), `plu01*` (1) | Yes (`Control Room`, id 9) | Dam Power Supply puzzle, lift down to B6F, Ink Ribbon; connects `pl00`–`pl04` |
| 143 (`0x8F`) | `pl02` | `pl` | B5F | B5F Pipe / Valve Walkway | `room/pl/pl02.arc`; `room/hd/pl/`: `plc02*` (5) | No | Ladder down to `pl03`, Investigator's Report 2; off `pl03` |
| 144 (`0x90`) | `pl03` | `pl` | B6F | B6F Pipe & Generator Room | `room/pl/pl03.arc`; `room/hd/pl/`: `plc03*` (6) | No | Ladder up to `pl02`, sealed door; connects `pl02`, `pl04`, `pl06` |
| 145 (`0x91`) | `pl04` | `pl` | B6F | B6F Main Corridor (Handle Door) | `room/pl/pl04.arc`; `room/hd/pl/`: `plc04*` (5) | No | Square-hole Handle door; connects `pl01`, `pl03`, `pl05` |
| 146 (`0x92`) | `pl05` | `pl` | B6F | B6F Recreation / Lounge Room | `room/pl/pl05.arc`; `room/hd/pl/`: `plc05*` (3) | No | Pinball machine, Treatment Plant Map; connects `pl04` and lift/stairs to `pl0c` |
| 147 (`0x93`) | `pl06` | `pl` | B6F | B6F Auto-Lock Corridor | `room/pl/pl06.arc`; `room/hd/pl/`: `plc06*` (2) | No | Auto-lock door, Hunters; connects `pl03`–`pl07` |
| 148 (`0x94`) | `pl07` | `pl` | B6F | Lodgings (Save Room) | `room/pl/pl07.arc`; `room/hd/pl/`: `plc07*` (4) | Yes (`Lodgings`, id 10) | Dead worker, About Battery Fluid, Ink Ribbon; connects `pl06`–`pl09` |
| 149 (`0x95`) | `pl08` | `pl` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc`; leftover 1-line `message\scene_pl08_eng` ("Climb down the ladder?") |
| 150 (`0x96`) | `pl09` | `pl` | B6F | B6F Sewage Overflow Corridor | `room/pl/pl09.arc`; `room/hd/pl/`: `plc09*` (4); `room/pc/pl/`: `plc09*` (3) | No | Offline air purifier, leeches; connects `pl07`–`pl0a` |
| 151 (`0x97`) | `pl0a` | `pl` | B7F | B7F Ladder Passage | `room/pl/pl0a.arc`; `room/hd/pl/`: `plc0a*` (4) | No | Connects `pl09`–`pl0b` |
| 152 (`0x98`) | `pl0b` | `pl` | B7F | B7F Upper Gondola Terminal | `room/pl/pl0b.arc`; `room/hd/pl/`: `plc0b*` (9), `plu0b*` (4) | No | Gondola Motherboard panel, Treatment Plant Manager's Diary; connects `pl0a`, `pl13`, and Gondola to `pl11` |
| 153 (`0x99`) | `pl0c` | `pl` | B7F | B7F Forklift / Cargo Bay | `room/pl/pl0c.arc`; `room/hd/pl/`: `plc0c*` (6); `room/pc/pl/`: `plc0c*` (1) | No | Battery-powered forklift, Keycard; connects `pl05`–`pl0d` |
| 154 (`0x9A`) | `pl0d` | `pl` | B7F | B7F Water Tank / Bridge Puzzle Room | `room/pl/pl0d.arc`; `room/hd/pl/`: `plc0d*` (11) | No | Fill/Drain & Rotate railing puzzle, Handle; connects `pl0c`–`pl0e` |
| 155 (`0x9B`) | `pl0e` | `pl` | B7F | B7F Leech Corridor | `room/pl/pl0e.arc`; `room/hd/pl/`: `plc0e*` (2) | No | Connects `pl0d`–`pl0f` |
| 156 (`0x9C`) | `pl0f` | `pl` | B8F | B8F Bone Disposal Corridor | `room/pl/pl0f.arc`; `room/hd/pl/`: `plc0f*` (4); `room/pc/pl/`: `plc0f*` (2) | No | Pile of human bones, locked from other side; connects `pl0e`–`pl10` |
| 157 (`0x9D`) | `pl10` | `pl` | B8F | B8F Larva / Chemical Lab | `room/pl/pl10.arc`; `room/hd/pl/`: `plc10*` (3); `room/pc/pl/`: `plc10*` (3) | No | Larva capsules, Industrial Water; connects `pl0f`, `pl11`, and lift/ladder to `pl14` |
| 158 (`0x9E`) | `pl11` | `pl` | B8F | B8F Lower Gondola Terminal & Floodgate Control | `room/pl/pl11.arc`; `room/hd/pl/`: `plu11*` (1) | No | Gondola station, Floodgate Lever control panel, broken stairs; off `pl10` & Gondola from `pl0b` |
| 159 (`0x9F`) | `pl12` | `pl` | B8F | B8F Broken Pipe / Motherboard Room | `room/pl/pl12.arc`; `room/hd/pl/`: `plc12*` (5) | No | Destroyed circuit breaker, Motherboard, ladder down to `pl13`; off `pl13` |
| 160 (`0xA0`) | `pl13` | `pl` | B9F | B9F Treatment Vat (Proto Tyrant 2 Boss) | `room/pl/pl13.arc`; `room/hd/pl/`: `plc13*` (7) | No | Ladder up to `pl12`, Proto Tyrant 2 boss; connects `pl16`, `pl12`, `pl0b` |
| 161 (`0xA1`) | `pl14` | `pl` | B9F | B9F Insect / Battery Capsule Lab | `room/pl/pl14.arc`; `room/hd/pl/`: `plc14*` (5); `room/pc/pl/`: `plc14*` (3) | No | Boost Rebecca to shelf for Empty Battery, insect capsule; connects `pl10`–`pl15` |
| 162 (`0xA2`) | `pl15` | `pl` | B9F | B9F Generator / Card-Reader Room | `room/pl/pl15.arc`; `room/hd/pl/`: `plc15*` (5), `plu15*` (2); `room/pc/pl/`: `plc15*` (5) | No | Keycard magnetic reader, collapsed stairs; connects `pl14`, `pl16`, `pl21` |
| 163 (`0xA3`) | `pl16` | `pl` | B9F | B9F Dam Floodway | `room/pl/pl16.arc`; `room/hd/pl/`: `plc16*` (3); `room/pc/pl/`: `plc16*` (2) | No | Sign "Final Treatment Chamber", rushing water until floodgate opened in `pl11`; connects `pl13`–`pl15` |
| 164 (`0xA4`) | `pl17` | `pl` | B9F | Final Treatment Chamber (Queen Leech Form 1) | `room/pl/pl17.arc`; `room/hd/pl/`: `plc17*` (11); `room/pc/pl/`: `plc17*` (11) | No | Dual Shaft Key gate, Queen Leech Form 1 boss; connects `pl21`–`pl20` |
| 165 (`0xA5`) | `pl18` | `pl` | 1F | Surface Helipad / Final Arena (Queen Leech Form 2) | `room/pl/pl18.arc`; `room/hd/pl/`: `plc18*` (14) | No | 4 sun-roof shutter valves, final boss fight; entered from `pl20` |
| 166 (`0xA6`) | `pl19` | `pl` | B5F | Main Elevator (4-Level Shaft) | `room/pl/pl19.arc`; `room/hd/pl/`: `plc19*` (2), `plu19*` (1); `room/pc/pl/`: `plc19*` (1) | No | Connects `sh1e` Lv1, `bt01` Lv2, `bt02` Lv3, `pl00` Lv4 |
| 167 (`0xA7`) | `pl1a` | `pl` | B5F, B6F | Control Room (variant — power restored) | `room/pl/pl1a.arc`; `room/hd/pl/`: `plc1a*` (11) | Yes (`Control Room`, id 9 via `event\pl01`) | `bgchange` of `pl01` flag `0x00FA`; uses `event\pl01`; Dam power restored |
| 168 (`0xA8`) | `pl1b` | `pl` | B7F, off-map | B7F Water Tank / Bridge Puzzle Room (variant) | `room/pl/pl1b.arc`; `room/hd/pl/`: `plc1b*` (4) | No | `bgchange` of `pl0d` flag `0x010E`; uses `event\pl0d`; Bridge/water puzzle solved; `maploc` includes off-map cuts |
| 169 (`0xA9`) | `pl1c` | `pl` | — | Unused slot | *(no `scene/` arc)* | No | No room/scene arcs, 0 cuts in `maploc` |
| 170 (`0xAA`) | `pl1d` | `pl` | B8F | B8F Lower Gondola Terminal (variant — Gondola powered) | `room/pl/pl1d.arc`; `room/hd/pl/`: `plc1d*` (5) | No | `bgchange` of `pl11` flag `0x00FD`; uses `event\pl11`; Gondola active from `pl0b` |
| 171 (`0xAB`) | `pl1e` | `pl` | B9F | B9F Insect / Battery Capsule Lab (variant — capsule shattered) | `room/pl/pl1e.arc`; `room/hd/pl/`: `plc1e*` (4); `room/pc/pl/`: `plc1e*` (4) | No | `bgchange` of `pl14` flag `0x0105`; uses `event\pl14`; Post-enemy break state |
| 172 (`0xAC`) | `pl1f` | `pl` | B9F | B9F Dam Floodway (variant — drained) | `room/pl/pl1f.arc`; `room/hd/pl/`: `plc1f*` (3); `room/pc/pl/`: `plc1f*` (3) | No | `bgchange` of `pl16` flag `0x00F1`; uses `event\pl16`; Floodgate opened from `pl11` |
| 173 (`0xAD`) | `pl20` | `pl` | B9F | Storage / Escape Lift Room (Final Save Room) | `room/pl/pl20.arc`; `room/hd/pl/`: `plc20*` (4) | Yes (`Storage`, id 11) | Ink Ribbon, co-op lift lever to `pl18`; connects `pl17`–`pl18` |
| 174 (`0xAE`) | `pl21` | `pl` | B9F | B9F Approach to Final Treatment Chamber | `room/pl/pl21.arc`; `room/hd/pl/`: `plc21*` (3) | No | Magnum ammo; connects `pl15`–`pl17` |

## Demo / cutscene rooms (indices `175`–`354`)

There are **64** demo room archives across `nativePC/arc/room/{dt,ds,dd,dc,dp}/` (**61** with matching `nativePC/arc/scene/<rm>.arc` + `nativePC/sa/DX9/<rm>.arc`, and **3** `stef`-only stubs `dt1c`, `ds09`, `dp22`). Indices follow `stageBase + hexId` using `0x00DB0B70`.

| Room index | Code | Stage | `room/` archive | `hd/` cuts | `scene/` arc | `rclp` cuts | Description / clues |
|---:|---|---|---|---:|:---:|---:|---|
| 175 (`0x0AF`) | `dt00` | `dt` | `room/dt/dt00.arc` | 15 | Yes | 16 | Cutscene (`tr02`): "Billy...Lieutenant Coen. / So, you seem to know me. / Been fantasizing about me, have you?" |
| 176 (`0x0B0`) | `dt01` | `dt` | `room/dt/dt01.arc` | 6 | Yes | 6 | Cutscene: "This is Rebecca. Over. / Rebecca? Can you hear me? / What's your location? Over." |
| 177 (`0x0B1`) | `dt02` | `dt` | `room/dt/dt02.arc` | 10 | Yes | 10 | Cutscene: "It's gonna be dangerous from here on in. / Why don't we cooperate? / Cooperate with you?" |
| 178 (`0x0B2`) | `dt03` | `dt` | `room/dt/dt03.arc` | 0 | Yes | 0 | Cutscene: "Well then, Rebecca. / Why don't you go and try, while I wait here?" |
| 179 (`0x0B3`) | `dt04` | `dt` | `room/dt/dt04.arc` | 2 | Yes | 2 | Train corridor/roof cutscene (`tr00`, `em05` Billy) |
| 184 (`0x0B8`) | `dt09` | `dt` | `room/dt/dt09.arc` | 1 | Yes | 1 | Train cutscene with Rebecca/Billy & `di02/di03/di1f` |
| 185 (`0x0B9`) | `dt0a` | `dt` | `room/dt/dt0a.arc` | 0 | Yes | 0 | Train cutscene with Rebecca & `di02/di03/di1f` (0 HD cuts) |
| 188 (`0x0BC`) | `dt0d` | `dt` | `room/dt/dt0d.arc` | 2 | Yes | 2 | Cutscene (`tr00`): "I'll go over to the back deck and manipulate the control panel for the brake. / Then you app..." |
| 189 (`0x0BD`) | `dt0e` | `dt` | `room/dt/dt0e.arc` | 1 | Yes | 1 | Cutscene (`tr00`): "I'll go over to the back deck and manipulate the control panel for the brake. / You stay her..." |
| 191 (`0x0BF`) | `dt10` | `dt` | `room/dt/dt10.arc` | 4 | Yes | 4 | Cutscene (`tr07`): "Edward! No... / Stop! / Don't come any closer!" |
| 192 (`0x0C0`) | `dt11` | `dt` | `room/dt/dt11.arc` | 2 | Yes | 2 | Cutscene: "This is Billy. / I've engaged the control device for the brake! Over. / Roger!" |
| 193 (`0x0C1`) | `dt12` | `dt` | `room/dt/dt12.arc` | 0 | Yes | 0 | Cutscene: "This is Rebecca. / I have engaged the control device for the brake! Over. / Roger!" |
| 194 (`0x0C2`) | `dt13` | `dt` | `room/dt/dt13.arc` | 1 | Yes | 1 | Front car (`tr00`) brake cutscene — Billy (`di04`) |
| 195 (`0x0C3`) | `dt14` | `dt` | `room/dt/dt14.arc` | 0 | Yes | 0 | Front car (`tr00`) brake cutscene — Rebecca (`di04`, 0 HD cuts) |
| 197 (`0x0C5`) | `dt16` | `dt` | `room/dt/dt16.arc` | 1 | Yes | 1 | Train brake/keycard cutscene — Billy (`di05`) |
| 198 (`0x0C6`) | `dt17` | `dt` | `room/dt/dt17.arc` | 0 | Yes | 0 | Train brake/keycard cutscene — Rebecca (`di05`, 0 HD cuts) |
| 201 (`0x0C9`) | `dt1a` | `dt` | `room/dt/dt1a.arc` | 11 | Yes | 11 | Cutscene (`tr0f`): "Who is that guy? / What's going on? / Who's controlling the train?" |
| 202 (`0x0CA`) | `dt1b` | `dt` | `room/dt/dt1b.arc` | 0 | Yes | 0 | Train Rebecca cutscene (0 HD cuts) |
| 203 (`0x0CB`) | `dt1c` | `dt` | `room/dt/dt1c.arc` | 0 | No | 0 | Unused demo stub (no `scene/dt1c.arc`, 0 HD cuts) |
| 204 (`0x0CC`) | `dt1d` | `dt` | `room/dt/dt1d.arc` | 6 | Yes | 6 | Cutscene (`tr00`): "The train will either derail or crash! / I gotta stop this thing!" |
| 205 (`0x0CD`) | `ds00` | `ds` | `room/ds/ds00.arc` | 4 | Yes | 4 | Cutscene: "Rebecca? / Rebecca! / I'm here." |
| 206 (`0x0CE`) | `ds01` | `ds` | `room/ds/ds01.arc` | 1 | Yes | 1 | Training Facility cutscene with `di22/di23` (Billy & Rebecca) |
| 213 (`0x0D5`) | `ds08` | `ds` | `room/ds/ds08.arc` | 2 | Yes | 2 | Observatory (`sh07`) tablet/lowering cutscene (`di09/di0a/di11/di20`) |
| 214 (`0x0D6`) | `ds09` | `ds` | `room/ds/ds09.arc` | 0 | No | 0 | Unused demo stub (no `scene/ds09.arc`, 0 HD cuts) |
| 216 (`0x0D8`) | `ds0b` | `ds` | `room/ds/ds0b.arc` | 2 | Yes | 2 | Training Facility cutscene — Billy (`di0c/di0d`) |
| 217 (`0x0D9`) | `ds0c` | `ds` | `room/ds/ds0c.arc` | 0 | Yes | 0 | Training Facility cutscene — Rebecca (`di0c/di0d`, 0 HD cuts) |
| 218 (`0x0DA`) | `ds0d` | `ds` | `room/ds/ds0d.arc` | 2 | Yes | 2 | Training Facility cutscene — Billy (`di31`) |
| 219 (`0x0DB`) | `ds0e` | `ds` | `room/ds/ds0e.arc` | 0 | Yes | 0 | Training Facility cutscene — Rebecca (0 HD cuts) |
| 226 (`0x0E2`) | `ds15` | `ds` | `room/ds/ds15.arc` | 7 | Yes | 7 | Animal Culture Hall (`sh1d`) Centurion boss intro (`em3a`, `di20`) |
| 227 (`0x0E3`) | `ds16` | `ds` | `room/ds/ds16.arc` | 7 | Yes | 7 | Cutscene (`sh1d`): "Are you alright? / Yes. Thank you." |
| 228 (`0x0E4`) | `ds17` | `ds` | `room/ds/ds17.arc` | 1 | Yes | 1 | Observatory (`sh07`) lowering cutscene — Billy |
| 229 (`0x0E5`) | `ds18` | `ds` | `room/ds/ds18.arc` | 0 | Yes | 0 | Observatory (`sh07`) cutscene — Billy (0 HD cuts) |
| 230 (`0x0E6`) | `ds19` | `ds` | `room/ds/ds19.arc` | 0 | Yes | 0 | Observatory (`sh07`) cutscene — Rebecca (0 HD cuts) |
| 231 (`0x0E7`) | `dd00` | `dd` | `room/dd/dd00.arc` | 7 | Yes | 7 | Cutscene: "I'm almost there! / I'm glad I could be of service. / Time to go inside." |
| 232 (`0x0E8`) | `dd01` | `dd` | `room/dd/dd01.arc` | 7 | Yes | 7 | Basement cutscene with Rebecca & `em39` (Giant Spider) |
| 234 (`0x0EA`) | `dd03` | `dd` | `room/dd/dd03.arc` | 14 | Yes | 14 | Cutscene (`dm05`): "Rebecca! / Hang on. I'll pull you up. / Thank you." |
| 236 (`0x0EC`) | `dd05` | `dd` | `room/dd/dd05.arc` | 4 | Yes | 4 | Cutscene (`dm05`): "Only, there was no guerilla hideout. / What do you mean? / The idiots in charge had us opera..." |
| 237 (`0x0ED`) | `dd06` | `dd` | `room/dd/dd06.arc` | 5 | Yes | 5 | Cutscene (`dm05`): "So... / Did you execute those innocent people? / Forget about it. It doesn't matter anymore." |
| 238 (`0x0EE`) | `dd07` | `dd` | `room/dd/dd07.arc` | 0 | Yes | 0 | Basement Pit (`dm05`) cutscene — Rebecca (0 HD cuts) |
| 239 (`0x0EF`) | `dc00` | `dc` | `room/dc/dc00.arc` | 6 | Yes | 6 | Church (`ch01`) Infected Bat boss cutscene — Billy (`em3c`) |
| 241 (`0x0F1`) | `dc02` | `dc` | `room/dc/dc02.arc` | 0 | Yes | 0 | Church (`ch01`) Infected Bat boss cutscene — Rebecca (`em3c`, 0 HD cuts) |
| 250 (`0x0FA`) | `dc0b` | `dc` | `room/dc/dc0b.arc` | 2 | Yes | 2 | Cutscene: "Judging from the age / that guy could be Marcus's son. / Or grandson." |
| 251 (`0x0FB`) | `dc0c` | `dc` | `room/dc/dc0c.arc` | 1 | Yes | 1 | Cutscene: "That guy must be Marcus's son. / Or grandson." |
| 256 (`0x100`) | `dc11` | `dc` | `room/dc/dc11.arc` | 4 | Yes | 4 | Cutscene: "Maybe I could use this. / Rebecca here. Over. / Billy. I found something here that might mak..." |
| 257 (`0x101`) | `dc12` | `dc` | `room/dc/dc12.arc` | 0 | Yes | 0 | Cutscene: "Now this is more like it. / Billy, here. / Billy! I found an aerial cable-car." |
| 265 (`0x109`) | `dc1a` | `dc` | `room/dc/dc1a.arc` | 8 | Yes | 8 | Cutscene: "Billy!" |
| 267 (`0x10B`) | `dc1c` | `dc` | `room/dc/dc1c.arc` | 3 | Yes | 3 | Church (`ch01`) Infected Bat cutscene (`em3c`) |
| 277 (`0x115`) | `dp03` | `dp` | `room/dp/dp03.arc` | 12 | Yes | 12 | Cutscene (`bt07`): "What is that?" |
| 278 (`0x116`) | `dp04` | `dp` | `room/dp/dp04.arc` | 2 | Yes | 2 | Factory (`bt07` / turntable) Proto Tyrant 1 cutscene — Rebecca (`em37`) |
| 282 (`0x11A`) | `dp08` | `dp` | `room/dp/dp08.arc` | 1 | Yes | 1 | Treatment Plant cutscene — Billy (`di15`) |
| 283 (`0x11B`) | `dp09` | `dp` | `room/dp/dp09.arc` | 0 | Yes | 1 | Treatment Plant cutscene — Rebecca (`di15`, 0 HD cuts) |
| 285 (`0x11D`) | `dp0b` | `dp` | `room/dp/dp0b.arc` | 5 | Yes | 5 | Treatment Vat (`pl13`) Proto Tyrant 2 cutscene — Rebecca (`em37`) |
| 286 (`0x11E`) | `dp0c` | `dp` | `room/dp/dp0c.arc` | 0 | Yes | 5 | Treatment Vat (`pl13`) Proto Tyrant 2 cutscene — Billy (`em37`, 0 HD cuts) |
| 287 (`0x11F`) | `dp0d` | `dp` | `room/dp/dp0d.arc` | 2 | Yes | 2 | Treatment Vat (`pl13`) Proto Tyrant 2 cutscene (`em37`) |
| 288 (`0x120`) | `dp0e` | `dp` | `room/dp/dp0e.arc` | 2 | Yes | 2 | Battery Lab (`pl14`) cutscene (Billy & Rebecca) |
| 289 (`0x121`) | `dp0f` | `dp` | `room/dp/dp0f.arc` | 6 | Yes | 6 | Battery Lab (`pl14`) cutscene (`em2c` Hunter/Eliminator) |
| 297 (`0x129`) | `dp17` | `dp` | `room/dp/dp17.arc` | 2 | Yes | 2 | Leech / Queen transition cutscene (`em46`) |
| 298 (`0x12A`) | `dp18` | `dp` | `room/dp/dp18.arc` | 10 | Yes | 10 | Cutscene: "What? / It's the queen! / The self-destruct system has been activated." |
| 299 (`0x12B`) | `dp19` | `dp` | `room/dp/dp19.arc` | 17 | Yes | 17 | Cutscene (`pl18`): "Billy! It can't handle sunlight! / We need to open the windows! / Follow me!" |
| 305 (`0x131`) | `dp1f` | `dp` | `room/dp/dp1f.arc` | 10 | Yes | 10 | Helipad (`pl18`) ending / magnum shot cutscene (`we16`) |
| 306 (`0x132`) | `dp20` | `dp` | `room/dp/dp20.arc` | 1 | Yes | 1 | Treatment Plant cutscene — Billy (`di00`) |
| 307 (`0x133`) | `dp21` | `dp` | `room/dp/dp21.arc` | 0 | Yes | 1 | Treatment Plant cutscene — Rebecca (`di00`, 0 HD cuts) |
| 308 (`0x134`) | `dp22` | `dp` | `room/dp/dp22.arc` | 0 | No | 0 | Unused demo stub (no `scene/dp22.arc`, 0 HD cuts) |
| 354 (`0x162`) | `dp50` | `dp` | `room/dp/dp50.arc` | 6 | Yes | 6 | Bonus / Wesker Mode cutscene (`di53`, Rebecca) |
