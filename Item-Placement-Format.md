# Item Placement Format

All executable addresses on this page assume **re0hd.exe (Jan 28 2025 Steam build, `MasterRelease Jan 28 2025 16:45:59`, image base `0x400000`, no ASLR)**.

## Verification status

- **Statically verified** (from unpacked `.text` disassembly of `re0hd.exe` and inspection of all 14 `.loc2` files, all 218 `.bes2` room scripts, `item\itemAngleData`, and `msg_eng.arc`):
  - On-disk source archives and paths for both level-placed pickups (`rArrange` `.loc2`) and script-granted pickups (`rEventScript` `.bes2`)
  - Exact binary layout of `.loc2` (`rArrange::load` at `0x40EB50`) and runtime `sArrange` / `sItemPut` records
  - Automatic resolution of pickup 3D model/archive, animation, sparkle effect, pickup prompt text, inventory slot rules, and picked-up persistence from `itemId`
  - Role of the other candidate leads (`rItemAngle`, `rSceneInfo`, `locfix00`–`locfix03`)
- **Re-checked against the game data with a from-scratch parser** (`IntelOrca.Biohazard.Mt.Arrange.ArrangeFile` in `biorand/biohazard-utils`, [PR #10](https://github.com/biorand/biohazard-utils/pull/10), [#18](https://github.com/biorand/re0/issues/18)):
  - All 14 `.loc2` entries in `loctbl.arc` parse exactly to end of file with the layout below, including the trailing demo room list. All 14 rebuild byte for byte, both from the raw records and from the typed fields alone. No record has bytes outside the documented fields.
  - Counts confirmed for `loctbl0100` (Normal): 104 rooms, 220 items (`0x71`), 345 enemy records in 76 rooms, 32 distinct enemy types, 9 script-linked items (`param3 & 1`) and 18 `0x78` records. The other 24 records are 2 Rebecca (`0x02`) and 4 Billy (`0x05`) records. Easy and Hard have the same 345 enemies in 76 rooms.
  - The new-game start room **`tr07` has no floor pickups** (see [Start room and the nearest pickups](#start-room-and-the-nearest-pickups)).
  - `0x78` records are **not** file/document pickups. They mark the spots where room scripts hand out items (see [`0x78` script item markers](#0x78-script-item-markers)).
- **Verified in game** (Windows, overlay loader, `loctbl.arc` rebuilt with `ArrangeFile` + `ArcFile.Builder`; details in [In-game verification](#in-game-verification)):
  - Changing an existing pickup's `itemId`/`amount` in place: the new model spawns, the prompt names the new item and the inventory gets the new item and amount.
  - **Appending a new `0x71` record** to a room works the same way, including in `tr07`, which has no pickups in vanilla.

---

## Summary: Where item placements live

1. **Level-placed floor/world pickups (`uItem`, entity type `0x71`)** live in a single archive:
   - **`nativePC/arc/arrange/loctbl.arc`**
   - Contains **14** `rArrange` (`.loc2`, type hash `0x059BC928`) entries covering all difficulties, Leech Hunter variants, demo modes, and fixed obstacles.
   - The `.loc2` format is a **unified per-room placement table** shared by enemies, players, fixed obstacles (`0x70`), and item pickups (`0x71`), all loaded into the single `sArrange` runtime table (`0xDCC010`, 1,256 slots of `0x5C` bytes) and spawned by `sArrange::spawnUnit` (`0x410BB0`).
2. **Script-granted items (puzzles, containers, corpses, cutscenes, dumbwaiter, chemical mixing)** live in per-room **`rEventScript` (`.bes2`, type hash `0x714EC77C`)** files inside `nativePC/arc/scene/<room>.arc` (`event\<room>`):
   - **32 unique scripted pickup prompts** via `.bes2` opcode **`116` (`0x74`, `U2S2`, `0x568B80`)**, which calls `sSubScreen::startPickup(NULL, itemId, amount)` (`0x5D75D0`). Nine of these are paired with a visual `0x71` record in `loctbl*.loc2` flagged with `param3 = 1` (see [Script-linked visual pickups](#script-linked-visual-pickups-param3--1)).
   - **Item elevator / dumbwaiter transfers** via opcode **`117` (`0x75`, `U2S2`, `0x568C20`)** (`tr08`, `tr11`, `ch08`, `ch0d`).
   - **Silent inventory grants** (chemical tanks, Leech Charm swaps, a few key grants) via opcode **`60` (`0x3C`, `U2S2`, `0x5792B0`)**.
3. **Other candidate leads checked and ruled out as placement tables:**
   - **`rItemAngle` (`item\itemAngleData`, `.itm`, hash `0x5E640ACC`)** in `nativePC/arc/game_systems/ingame.arc`: **NOT** level placements. Loaded only by `uSubItem` (`0x4E27E0`, entity type `0x73`) for initial 3D rotation angles in the inventory/examine viewer. Format (`rItemAngle::load` at `0x5F5B20`): `char magic[4]` (`"itm\0"`), `u32 version` (`1`), followed by 136 (`0x88`) `float[3]` Euler angles (`1,640` bytes total), indexed via `rItemAngle::itemIdToIndex` (`0x5F59E0`) covering IDs 1–141 (excluding maps/files).
   - **`rSceneInfo` (`scene\<room>`, `.bscn`, hash `0x0B2FACE7`)** in `nativePC/arc/scene/<room>.arc`: XFS v15 room/scene metadata; does not store item placement records.
   - **Note on `0x4DFA00`:** Public notes (`RE0_NOTES`) previously described `0x4DFA00` as reading a "stage item table". Static disassembly shows `0x4DFA00` is actually **`sItemPut::buildItemAssetPaths(int itemId, int unitType, ItemAssetPaths* out)`**, which maps `itemId` through an in-executable category table at `0xCC7C38` / `0xD87DF0` to construct the item's `.arc`, `.mod`, and `.lmt` paths (`arc\game\<cat>\<cat><idx>s\<cat><idx>s`, etc.).

---

## Archive contents: `nativePC/arc/arrange/loctbl.arc`

All 14 entries have resource type `rArrange` (`0x059BC928`, `.loc2`), loaded by `sArrange::requestLoad(int mode)` (`0x411190`) and `sArrange::loadLocfix` (`0x4112B0`):

| Entry path in `loctbl.arc` | Decompressed size | Rooms | Items (`0x71`) | Obstacles (`0x70`) | Other (enemies/players/etc.) | Mode / usage |
|---|---:|---:|---:|---:|---:|---|
| `arrange\loctbl0000` | 21,134 B | 104 | 278 | 0 | 369 | Mode `0` — Easy difficulty |
| `arrange\loctbl0100` | 19,278 B | 104 | 220 | 0 | 369 | Mode `1` — Normal difficulty |
| `arrange\loctbl0200` | 18,602 B | 103 | 199 | 0 | 369 | Mode `2` — Hard difficulty |
| `arrange\loctbl0300` | 8,594 B | 41 | 133 | 0 | 130 | Mode `3` — Leech Hunter variant 0 (`rand() % 5`) |
| `arrange\loctbl0301` | 8,594 B | 41 | 133 | 0 | 130 | Mode `3` — Leech Hunter variant 1 |
| `arrange\loctbl0302` | 8,626 B | 41 | 134 | 0 | 130 | Mode `3` — Leech Hunter variant 2 |
| `arrange\loctbl0303` | 8,626 B | 41 | 134 | 0 | 130 | Mode `3` — Leech Hunter variant 3 |
| `arrange\loctbl0304` | 8,626 B | 41 | 134 | 0 | 130 | Mode `3` — Leech Hunter variant 4 |
| `arrange\loctbl0400` | 250 B | 2 | 0 | 1 | 6 | Mode `4` — Demo / attract mode (rooms `0x1E`, `0x33`) |
| `arrange\loctbl0500` | 116 B | 1 | 0 | 0 | 3 | Mode `5` — Demo / attract mode (room `0x97`) |
| `arrange\locfix00` | 3,110 B | 38 | 0 | 92 | 0 | Always loaded alongside modes `0`–`3` (`uObstacle`, type `0x70`) |
| `arrange\locfix01` | 3,010 B | 37 | 0 | 89 | 0 | Unreferenced in `re0hd.exe` (only `arrange\locfix00` is hardcoded at `0xCBA1D8`) |
| `arrange\locfix02` | 3,010 B | 37 | 0 | 89 | 0 | Unreferenced in `re0hd.exe` |
| `arrange\locfix03` | 3,010 B | 37 | 0 | 89 | 0 | Unreferenced in `re0hd.exe` |

The three story tables have the same enemy records but different pickups (Easy 278, Normal 220, Hard 199). Only 176 of the 220 Normal item records have the same item, amount and position on Easy and Hard. The randomizer writes enemy edits to all three tables but item placements only to Normal. See [Enemy Spawn Format § Difficulty tables](Enemy-Spawn-Format.md#difficulty-tables-easy-normal-hard-119) ([#119](https://github.com/biorand/re0/issues/119)).

---

## Binary format: `.loc2` (`rArrange`)

Little-endian. Parsed by `rArrange::load` (`0x40EB50`).

```c
struct Loc2File {                      // 0x00
    char          magic[4];            // 0x00: "loc2" (0x32636F6C)
    u32           version;             // 0x04: 1 (must be 1)
    u32           roomCount;           // 0x08: number of room blocks
    Loc2Room      rooms[roomCount];    // 0x0C: variable-length sequence of room blocks
    u16           extraRoomCount;      // trailing: 0 in story/LH/locfix; 2 in loctbl0400; 1 in loctbl0500
    u16           extraRooms[extraRoomCount]; // demo room IDs (copied to sArrange+0x24FC4 when mode >= 4)
};

struct Loc2Room {
    u16           roomId;              // 0x00: room index (0..174 / 0x00..0xAE; e.g. 0=tr00, 36=sh00)
    u16           entryCount;          // 0x02: number of 0x20-byte entries for this room
    Loc2Entry     entries[entryCount]; // 0x04: back-to-back 0x20-byte placement records
};

struct Loc2Entry {                     // 0x20 (32) bytes
    u8            entityType;          // 0x00: 0x71 = uItem (pickup), 0x70 = uObstacle, others = enemies/players
    u8            subType;             // 0x01: for 0x71: itemId (1..179); for 0x70/enemies: variant/subtype
    u8            spawnFlag;           // 0x02: if != 0, only spawns when global flag (spawnFlag + 0x312) is set
    u8            param3;              // 0x03: for 0x71: bit 0 (1) = script-linked visual pickup; 0 = normal floor pickup
    u8            visibleFlag;         // 0x04: if != 0, visibility/active state gated by global flag (visibleFlag + 0x712); 0 on all 0x71 items
    u8            param5;              // 0x05: NOTE: stored at in-memory +0x1C (swapped order vs amount!). 0xFF on all 0x71 items
    u16           amount;              // 0x06: NOTE: stored at in-memory +0x18. Item quantity/ammo (0xFFFF = infinite)
    f32           posX;                // 0x08: world X position
    f32           posY;                // 0x0C: world Y position
    f32           posZ;                // 0x10: world Z position
    f32           rotX;                // 0x14: X rotation (radians)
    f32           rotY;                // 0x18: Y rotation (radians)
    f32           rotZ;                // 0x1C: Z rotation (radians)
};
```

### Field details for item records (`entityType == 0x71`)

| On-disk offset | Size | In-memory `ArrangeRecord` offset | `sItemPut` slot offset (from `uItem+0x67A0`) | Meaning for `uItem` (`0x71`) |
|---|---:|---:|---:|---|
| `0x00` | 1 B (`u8`) | `+0x04` (`u32`) | — | Always `0x71` (`uItem`). Set to `0` in runtime `sArrange` when picked up (`0x4DE730`). |
| `0x01` | 1 B (`u8`) | `+0x08` (`u32`) | `+0x04` (`u32`) | **Item ID** (matches `item_name_<id>` in `message_item_name_*` and category ranges in `0x4DFA00`). |
| `0x02` | 1 B (`u8`) | `+0x0C` (`u32`) | — | **Spawn condition flag**. When `!= 0`, `sArrange::spawnUnit` (`0x410BB0`) checks `sFlag::get(spawnFlag + 0x312)` and skips spawning if unset. Used for unlockables (`0xA0`–`0xA2` -> flags `0x3B2`–`0x3B4` for Magnum Revolver, Machinegun Ammo, infinite Molotov/weapon) and puzzle-revealed items (24 items in Normal). |
| `0x03` | 1 B (`u8`) | `+0x10` (`u32`) | `+0x00` bit 0 | **Script-linked flag**. When bit 0 is `1` (9 items in Easy/Normal/Hard), `sItemPut::findScriptLinkedItem` (`0x4DF920`) matches this `uItem` by `itemId` when a `.bes2` script pickup completes and removes it. |
| `0x04` | 1 B (`u8`) | `+0x14` (`u32`) | — | **Visibility flag** (`visibleFlag + 0x712`). Always `0x00` on all `0x71` item records. |
| `0x05` | 1 B (`u8`) | `+0x1C` (`u32`) | `+0x14` (`u32`) | **State / floor-drop marker**. Always `0xFF` on disk for all `0x71` items. Notice `rArrange::load` reads this `u8` into in-memory `+0x1C` while reading the following `u16` (`amount`) into `+0x18`. In `sItemPut::spawnSparkle` (`0x4DEF00`), `0xFF` means "unmoved level item" (glint follows `sItem::getItemFlags(itemId) & 0xF`); non-`0xFF` stores area/floor info for dropped/declined items. |
| `0x06` | 2 B (`u16`) | `+0x18` & `+0x3C` (`u32`) | `+0x08` (`u32`) | **Amount / ammo count**. Copied from `+0x18` to `+0x3C` during `sArrange::initTable` (`0x412110`). `0xFFFF` (`65535`) represents infinite ammo. |
| `0x08` | 12 B (`f32[3]`) | `+0x20` (`f32[3]`) | — | World position `(x, y, z)`. Copied to `uItem+0x40` in `sArrange::spawnUnit` (`0x410BB0`). |
| `0x14` | 12 B (`f32[3]`) | `+0x2C` (`f32[3]`) | — | Rotation `(rx, ry, rz)` in radians. Converted on table load by `sArrange::convertItemRot` (`0x40F830`, which negates `ry` and `rz`, builds a rotation matrix, and extracts transformed Euler angles). |

### Room indexing and runtime `sArrange` table

- `sArrange::initTable` (`0x412110`) iterates room indices `0` through `174` (`0x00`..`0xAE`), checks `rArrange::hasRoom(roomIdx)` (`0x40EB00`), resolves `roomIndexToKey(roomIdx)` (`0x61FF70`), and copies each room's `0x54`-byte `rArrange` entries into `sArrange`'s fixed array of **1,256 (`0x4E8`) slots** (`0x5C` bytes each, starting at `sArrange + 0x30`, with `0x28`/`0x2C` holding per-room linked list `next`/`roomId`).
- Room IDs in `.loc2` match the engine's linear room indices (`0x00` = `tr00`, `0x07` = `tr07` starting train cabin, `0x24` = `sh00` Training Facility main hall, up to `0xAE` = `174`).
- `sItemPut` (`0xDCE0A8`) manages **all active floor items in the current room** (up to **28 (`0x1C`) slots** of `0x24` bytes each starting at `sItemPut + 0x20`), covering both level-placed `loctbl` items and player-dropped items.

---

## Do model, message, and pickup flag follow `itemId` automatically?

**Yes** for normal floor pickups (`param3 == 0`) — statically verified across all four subsystems:

### 1. 3D model, archive, animation, and sparkle effect — **Automatic**

When `sArrange::spawnUnit` (`0x410BB0`) spawns a `uItem` (`0x71`), `sUnit::create` (`0x51FA40`) instantiates `cCharaResourceItem` (`vtable 0xCC7DE0`, created via `uItem` vtable `+0xD8`). Its `getModelPath` (`0x4E03A0`) calls `sItemPut::buildItemAssetPaths(itemId, 0x71, &out)` (`0x4DFA00`), which dynamically builds and loads the item's own archive and model from `itemId` alone — no room `.arc` or `.bscn` preload edits are required:

- Path template (`0xCC7C78`): `%s\%s%02x%s\%s%02x%s`
  - Archive (`0xCBA46C`): `arc\game\<cat>\<cat><idx>s\<cat><idx>s` (loaded as `rArchive` by `cCharaResource::prepare` at `0x414C00`)
  - Model (`0xCBA478`): `model\<cat>\<cat><idx>s\<cat><idx>s` (loaded as `rModel`)
  - Motion (`0xCC7C90`): `motion\<cat>\<cat><idx>s\<cat><idx>s` (loaded automatically for the 11 animated pickup IDs: `72, 73, 103, 106, 109, 113, 117, 118, 119, 120, 121`)
- Category range table at `0xCC7C38` and prefix table at `0xD87DF0` (`lo < itemId <= hi`, `idx = itemId - lo`; special case: `itemId` 8 and 9 map to `idx = 7` so all three Grenade Launcher types share `we07s`):

| Index | `itemId` range | Prefix | Variant suffix (`0x71` vs `0x73`) | Example (`0x71` floor pickup) |
|---:|---|---|---|---|
| 0 | `1..24` (`0x01..0x18`) | `we` | `s` (floor) / `b` (examine) | `arc\game\we\we06s\we06s` (Shotgun, ID 6) |
| 1 | `26..30` (`0x1A..0x1E`) | `cu` | `s` / `b` | `arc\game\cu\cu01s\cu01s` (Custom parts) |
| 2 | `32..41` (`0x20..0x29`) | `am` | `s` / `b` | `arc\game\am\am01s\am01s` (Handgun Ammo, ID 32) |
| 3 | `43..53` (`0x2B..0x35`) | `re` | `s` / `b` | `arc\game\re\re01s\re01s` (Green Herb, ID 43) |
| 4 | `55` (`0x37`) | `sa` | `s` / `b` | `arc\game\sa\sa01s\sa01s` (Ink Ribbon, ID 55) |
| 5 | `57..141` (`0x39..0x8D`) | `ke` | `s` / `b` | `arc\game\ke\ke15s\ke15s` (Magnetic Card, ID 77) |
| 6 | `143..148` (`0x8F..0x94`) | `mp` | `s` / `b` | `arc\game\mp\mp01s\mp01s` (Train Map, ID 143) |
| 7 | `150..179` (`0x96..0xB3`) | `fa` | `s` / `b` | `arc\game\fa\fa04s\fa04s` (Investigation Orders, ID 153) |

- Sparkle/glint effect (`sItemPut::spawnSparkle` at `0x4DEF00`) also queries `sItem::getItemFlags(itemId)` directly.

### 2. Pickup prompt message, 3D preview, and inventory grant — **Automatic**

When the player examines a floor `uItem`:
1. The interaction handlers (`0x500D74` and `0x5063A4`) call `sItemPut::getItemData(uItem*)` (`0x4DED40`) to read `(itemId, amount)` from the `uItem`'s `sItemPut` slot and pass them to `sSubScreen::startPickup(uItem*, itemId, amount)` (`0x5D75D0`).
2. `0x5D75D0` handles Files (`itemId` `150..179` / `0x96..0xB3`, category 7) automatically via file-viewer mode.
3. For regular items, `sSubScreen::pickupPromptUpdate` (`0x5E1020`):
   - Spawns the 3D examine preview (`uSubItem`, type `0x73`) for `itemId` (`0x5E76A0` -> `sUnit::create(0x73, itemId)`).
   - Checks inventory space via `sItemBag::canAddItem(itemId, amount)` (`0x4DAFB0`), including 2-slot items (`sItem::getSlotSize` at `0x4DC820`) and Leech Hunter character restrictions (`0x5A` Blue / `0x5B` Green Leech Charms).
   - Looks up the item's display name directly from `itemId` via `sMessage::getItemName(itemId, 0)` (`0x5D63D0`, reading `message_item_name_*` `.gmd`) and displays prompt `(table=7, msgId=10)` ("Will you take the `<itemName>`?") via `0x5D4F20`.
   - On Yes (`0x5E1409`), calls `sItemBag::addItem(itemId, amount)` (`0x4DB4C0`).

### 3. Picked-up persistence flag — **Automatic (slot-based, not item-ID-based)**

- There is **no** separate pickup flag ID stored per item in `.loc2`.
- On pickup confirmation (`0x5E67A0` / `0x5D85C6`), `sItemPut::remove(uItem*)` (`0x4DE730`) gets the unit's `sArrange` table index (`0..1255`):
  - If `index < sArrange->initialRecordCount` (`0x410130`, i.e., a level-placed item from `loctbl*.loc2`), it zeroes **`arrangeRec->entityType = 0`** (`mov dword ptr [eax+0x04], 0`).
  - If `index >= initialRecordCount` (a player-dropped item), it returns the slot to the free list via `sArrange::freeSlot` (`0x412060`).
- On subsequent room entries, `sArrange::spawnUnit` (`0x410BB0`) skips any record where `entityType == 0`. On save/load, `sArrange::reloadOnLoadGame` (`0x4107B0`) restores saved `sArrange` record state over the reloaded `.loc2` table.
- Because persistence is keyed by **`sArrange` record slot index**, changing `itemId` and `amount` in place preserves pickup tracking automatically without touching any event flags.

---

## Randomizer caveats & script-granted items

### Script-linked visual pickups (`param3 == 1`)

In `loctbl0000`, `loctbl0100`, and `loctbl0200`, **9** `0x71` records have `param3 = 1` (and all 9 also have a non-zero `spawnFlag`). These represent items whose 3D model is spawned from `loctbl` after a puzzle/event sets `spawnFlag + 0x312`, **but whose pickup is triggered by a `.bes2` script calling opcode `116` (`0x74`, `startPickup(NULL, itemId, amt)`)** rather than direct floor-item interaction.

When that scripted pickup finishes (`sSubScreen::pickupFinish` at `0x5E68F6`), the engine calls `sItemPut::findScriptLinkedItem(itemId)` (`0x4DF920`), which searches the room's floor items for **`rec->subType == itemId && (rec->param3 & 1) != 0`** and removes the matching `uItem`. (There is also one hardcoded check at `0x5E694A` for `itemId == 0x5E` Battery in room `0x3E` / `sh1a`.)

**Implication for randomizer:** For these 9 items, you must update **both** the `.loc2` record's `subType`/`amount` **and** the matching `.bes2` opcode `116` arguments (across all scene `.arc` variants containing that script), or the script will still grant the old item and fail to delete the 3D model.

| Room ID | Room / `.bes2` | Item ID | Item Name (Normal) | `spawnFlag` (`+0x312`) | `amount` | Scene `.arc` file(s) containing `.bes2` |
|---:|---|---:|---|---:|---:|---|
| `0x08` (8) | `event\tr08` scr#7 | `38` (`0x26`) | Empty Bottle | `0x76` (`0x388`) | 3 | `tr08.arc`, `tr15.arc`, `tr22.arc` |
| `0x2D` (45) | `event\sh09`, `sh09b` | `81` (`0x51`) | Discipline Tablet | `0xAF` (`0x3C1`) | 1 | `sh09.arc` |
| `0x34` (52) | `event\sh10` scr#5 | `88` (`0x58`) | Book of Good | `0x58` (`0x36A`) | 1 | `sh10.arc` |
| `0x37` (55) | `event\sh13` scr#3/#6 | `86` (`0x56`) | Crank Handle | `0x77` (`0x389`) | 1 | `sh13.arc`, `sh26.arc` |
| `0x3E` (62) | `event\sh1a` scr#6 | `94` (`0x5E`) | Battery | `0x45` (`0x357`) | 1 | `sh1a.arc` |
| `0x60` (96) | `event\dm0a` scr#10 | `70` (`0x46`) | Facility Key | `0x70` (`0x382`) | 1 | `dm0a.arc` |
| `0x6A` (106) | `event\ch07` scr#2 | `72` (`0x48`) | Gr. Leech Charm | `0x98` (`0x3AA`) | 1 | `ch07.arc` |
| `0x99` (153) | `event\pl0c` scr#4 | `76` (`0x4C`) | Keycard | `0x5A` (`0x36C`) | 1 | `pl0c.arc` |
| `0xA1` (161) | `event\pl14` scr#4 | `129` (`0x81`) | Empty Battery | `0x73` (`0x385`) | 1 | `pl14.arc`, `pl1e.arc` |

### Purely script-granted items (not in `loctbl*.loc2`)

A static scan of all 218 `.bes2` scripts in `nativePC/arc/scene/*.arc` (using the 12-byte opcode table at `0xCD57D8`) found **32 unique `(event, script, itemId, amount)` calls to opcode `116` (`0x74`)**, including the 9 linked items above plus 23 script-only pickups (such as `Train Key` in `tr02`, `Briefcase` in `tr03`, `Hookshot` in `tr0a`, `White`/`Black Statue` in `sh00`, `MO Disk` in `sh03`, `Iron Needle` in `sh0f`, `Book of Evil` in `sh12`, `Duralumin Case` in `dm0a`, `Breeding Rm. Key` in `ch06`, `Leech Capsule` in `ch0b`, `Input Reg. Coil` in `ch0e`, and several files). Another **40 calls to opcode `60` (`0x3C`)** silently add items directly to inventory (mostly chemical tanks, plus `Blue Keycard` in `tr02`, `Handgun Ammo` in `tr0f`, `Bl.`/`Gr. Leech Charm` in `ch08`/`ch04`, and `Keycard` in `pl15`).

---

### `0x78` script item markers

All three campaign tables have **18** `0x78` records (Leech Hunter has none). Each one has `subType` = an item id, `amount` = 1, `param5` = `0xFF`, and every other byte zero. Every one of them sits at a pickup that a room script hands out (opcode `116`), such as the Train Key on the corpse in `tr02`. `sArrange::spawnUnit` skips type `0x78` ([Enemy Spawn Format](Enemy-Spawn-Format.md)). So changing one of these records does **not** change what the player gets; the `.bes2` script has to change. Normal (`loctbl0100`):

| Room ID | Room | Item ID | Item | Position |
|---:|---|---:|---|---|
| `0x02` (2) | `tr02` | `103` | Train Key | (104, 0, 280) |
| `0x03` (3) | `tr03` | `59` | Briefcase | (260, 0, 173) |
| `0x08` (8) | `tr08` | `38` | Empty Bottle | (636, 0, 335) — same spot as the script-linked `0x71` Empty Bottle |
| `0x0A` (10) | `tr0a` | `104` | Hookshot | (70, 0, 40) |
| `0x27` (39) | `sh03` | `124` | MO Disk | (318, 0, 466) |
| `0x2D` (45) | `sh09` | `81` | Discipline Tablet | (823, 308, 1184) |
| `0x33` (51) | `sh0f` | `126` | Iron Needle | (69, 0, 320) |
| `0x34` (52) | `sh10` | `88` | Book of Good | (501, 229, 60) |
| `0x36` (54) | `sh12` | `89` | Book of Evil | (604, 0, 215) |
| `0x37` (55) | `sh13` | `86` | Crank Handle | (774, 42, 539) |
| `0x3E` (62) | `sh1a` | `94` | Battery | (684, 124, 29) |
| `0x60` (96) | `dm0a` | `70` | Facility Key | (-72, 0, 319) |
| `0x60` (96) | `dm0a` | `119` | Duralumin Case | (862, 0, 147) |
| `0x6A` (106) | `ch07` | `72` | Gr. Leech Charm | (115, 141, 252) |
| `0x6E` (110) | `ch0b` | `117` | Leech Capsule | (602, 0, 366) |
| `0x71` (113) | `ch0e` | `92` | Input Reg. Coil | (17, 0, 622) |
| `0x99` (153) | `pl0c` | `76` | Keycard | (664, 0, 8) |
| `0xA1` (161) | `pl14` | `129` | Empty Battery | (364, 247, 52) |

### Placeholder and event-spawned floor pickups (`loctbl0100`)

* **Unreachable placeholder (`bt02/5`)**: All 220 `0x71` entries in `loctbl0100` have world coordinates inside their rooms except **`bt02/5`** (`Dial` `118`, `spawnFlag = 0`, `param3 = 0`, `pos = (0.0, -50000.0, 0.0)`), a dummy record deleted on load/event by `bt02` T05 (`ObjDeleteType 113, 118`). The real obtainable `Dial` (`118`) is **`ch0a/2`** at `(570.0, 6.0, 644.0)`.
* **Spawn-flag audit**: All 220 `0x71` entries in `loctbl0100` have `visibleFlag == 0`, and **24** have `spawnFlag != 0`:
  * **9 bonus unlockables** (`spawnFlag` `160`–`162` / `0xA0`–`0xA2`), never written by `.bes2` scripts.
  * **9 script-linked pickups** (`param3 = 1`, table above), initialized `= 1` at new game in `tr07` T07 (`pl14/2` also set in `bt00` T04) and cleared by `Sub_ReadyGet`.
  * **6 event-spawned floor pickups** (`param3 = 0`, non-bonus):

| Location | Item ID | Item Name | `spawnFlag` (`+0x312`) | Position | Script Trigger |
|---|---:|---|---:|---|---|
| `tr0b/1` | `82` | Panel Opener | `97` | `(175, 50, 265)` | `tr0b` T06 when `Flag 120 == 1` (`tr0c` T07 `cond=10` for `Ice Pick` `125`) |
| `sh19/2` | `80` | Obedience Tablet | `57` | `(84, 72, 169)` | `sh19` T05/T06 (`Vise Handle` `83`, `item_sub 83, 1`) |
| `ch03/1` | `93` | Output Reg. Coil | `198` | `(62, 0, 560)` | `ch03` T05 (lever pull; also sets `Flag 22 = 1`) |
| `ch05/15` | `93` | Output Reg. Coil | `157` | `(943, 0, 303)` | **`ch03` T02 (`0x026a`)** during cable car collapse, which simultaneously clears `Flags 224, 216, 23 = 0`; solo Rebecca must re-collect `93` here and re-insert it in `ch05` T10 to board `ch0c` |
| `pl17/1` | `102` | Shaft Key | `159` | `(912, 0, 375)` | `pl17` T10 (`cond=25, p1=70`, Queen Leech Form 1 defeated) |
| `pl17/2` | `127` | Shaft Key | `159` | `(853, 0, 326)` | `pl17` T10 (`cond=25, p1=70`, Queen Leech Form 1 defeated) |

### Start room and the nearest pickups

A new game starts in `tr07` ([Workflow](Workflow.md), [Game Data Layout](Game-Data-Layout.md)). In all three campaign tables, `tr07` holds only enemies (`0x10`, `0x14` Edward, `0x50`, `0x51`) and the Rebecca/Billy records; it has **no** `0x71` pickups. The route to the first floor pickups comes from the `.bes2` door opcodes, with door zone positions from each room's `*b.evc2`:

- `tr07`: door to `tr06` at x ≈ 0; the door to `tr08` at x ≈ 1500 needs the Dining Car Key.
- `tr06`: no pickups. You enter at x ≈ 1500. The stairs to `tr0c` are at x ≈ 1335 and have no lock in the script. The door to `tr02` is at x ≈ 0.
- `tr02`: no pickups (only the `0x78` Train Key marker at x ≈ 104). You enter at x ≈ 1565. The first cabin door is **`tr05`** (x ≈ 1160), then `tr04` (x ≈ 1000).
- **`tr05`** (Normal) has, in record order: three bonus unlockables gated by flags `0xA0`–`0xA2`, Passenger's Diary, **Handgun Ammo ×15** (record at `0x02E4`), and Ink Ribbon ×1. Hard has no Handgun Ammo in `tr05`. Easy has it at a different offset (`0x0344`).
- `tr04` (save room) has Ink Ribbon ×3, Green Herb ×1 (`0x0220`) and Investigation Orders.

## Reading and writing in code

`IntelOrca.Biohazard.Mt.Arrange` in `biorand/biohazard-utils` (`re0` branch, [PR #10](https://github.com/biorand/biohazard-utils/pull/10)):

```csharp
var arc = new ArcFile(@"<game>\nativePC\arc\arrange\loctbl.arc");
var path = LocTbl.WithExtension(LocTbl.Normal);             // arrange\loctbl0100.loc2
var table = new ArrangeFile(arc.GetFileData(path)).ToBuilder();
var item = table.FindRoom(0x05)!.Entries.First(x => x.IsItem && x.ItemId == 32);
item.ItemId = 5;                                             // Hunting Gun
item.Amount = 2;
var arcBuilder = arc.ToBuilder();                            // other entries keep their zlib streams
arcBuilder.Replace(path, table.ToArrangeFile().Data);
File.WriteAllBytes(outPath, arcBuilder.ToArcFile().Data.ToArray());
```

Each record keeps its raw 32 bytes (`ArrangeEntry.Data`). The typed properties (`EntityType`, `ItemId`/`SubType`, `Flag`, `Param3`–`Param5`, `Amount`, `Position`, `Rotation`) read and write those bytes, so a rebuild is byte for byte. `ArrangeEntityType` has constants for the 32 enemy types, the players, `0x70`, `0x71` and `0x78`.

---

## Key executable addresses (Jan 28 2025 build)

| Address | Function / Global | Notes |
|---|---|---|
| `0x40EA10` | `rArrange::getRoom(roomKey)` | Map lookup returning `std::vector<ArrangeEntry>*` |
| `0x40EB00` | `rArrange::hasRoom(roomKey)` | Checks whether a room exists in `.loc2` |
| `0x40EB50` | `rArrange::load(stream)` | Parses `"loc2"` v1 binary format |
| `0x40F830` | `sArrange::convertItemRot(type, sub, inRot, outRot)` | Converts `.loc2` Euler angles for items/objects |
| `0x40FD70` | `sArrange::getRecord(index)` | Returns `0x5C`-byte slot from `sArrange + 0x30` |
| `0x4107B0` | `sArrange::reloadOnLoadGame` | Reloads `loctbl` + `locfix00` and applies saved state |
| `0x410BB0` | `sArrange::spawnUnit(room, arrangeIdx, flags)` | Spawns `uItem` (`0x71`), `uObstacle` (`0x70`), and enemies; checks `entityType != 0` and `spawnFlag + 0x312` |
| `0x410E90` | `sArrange::loadLoctbl(mode)` | Loads `arrange\loctbl0%d00` into `sArrange+0x20` |
| `0x411190` | `sArrange::requestLoad(mode)` | Dispatches modes `0`–`5` (`loctbl0%d00`, `loctbl030%d` for mode 3) and `locfix00` |
| `0x4112B0` | `sArrange::loadLocfix` | Loads `arrange\locfix00` (`uObstacle` records) |
| `0x412060` | `sArrange::freeSlot(index)` | Frees dynamic (dropped-item) slot in `sArrange` |
| `0x412110` | `sArrange::initTable` | Populates `sArrange` from `rArrange` across rooms `0..174` |
| `0x414C00` | `cCharaResource::prepare` | Loads item `.arc` (`rArchive`) and `.mod` (`rModel`) |
| `0x4DE500` | `sItemPut::put` | Drops an item from inventory onto the floor |
| `0x4DE730` | `sItemPut::remove(uItem*)` | Zeroes `arrangeRec->entityType = 0` for level items, or frees slot for dropped items |
| `0x4DED40` | `sItemPut::getItemData(uItem*)` | Returns pointer to `{ u32 itemId; u32 amount; }` in `sItemPut` slot |
| `0x4DEF00` | `sItemPut::spawnSparkle(uItem*)` | Spawns pickup glint effect based on `param5` and `sItem::getItemFlags(itemId)` |
| `0x4DF920` | `sItemPut::findScriptLinkedItem(itemId)` | Finds room `uItem` matching `itemId` with `param3 & 1` |
| `0x4DFA00` | `sItemPut::buildItemAssetPaths(itemId, unitType, out)` | Maps `itemId` via `0xCC7C38` / `0xD87DF0` to `.arc`/`.mod`/`.lmt` paths |
| `0x4E0180` | `sItemPut::applyArrangeRecord(uItem*, rec)` | Copies `itemId`, `amount`, `param5`, and `param3 & 1` from `ArrangeRecord` into `sItemPut` slot |
| `0x4E03A0` | `cCharaResourceItem::getModelPath` | Calls `0x4DFA00` with `unitType = 0x71` |
| `0x4E0470` | `uItem::ctor` | Constructs `uItem` (`vtable 0xCC7CE0`, size `0x67B0`, DTI `0x80000071`) |
| `0x4E27E0` | `uSubItem::loadAngleData` | Loads `item\itemAngleData` (`rItemAngle`) for 3D examine viewer (`0x73`) |
| `0x51FA40` | `sUnit::create` | Unit factory for all entity types (`0x70`, `0x71`, `0x73`, enemies, etc.) |
| `0x568B80` | `.bes2` opcode `116` (`0x74`, `U2S2`) | Scripted item pickup prompt (`startPickup(NULL, itemId, amount)`) |
| `0x568C20` | `.bes2` opcode `117` (`0x75`, `U2S2`) | Variable-driven item pickup prompt (item elevator) |
| `0x5792B0` | `.bes2` opcode `60` (`0x3C`, `U2S2`) | Silent `sItemBag::addItem(itemId, amount)` |
| `0x5D75D0` | `sSubScreen::startPickup(uItem*, itemId, amount)` | Starts pickup prompt / file viewer UI |
| `0x5E1020` | `sSubScreen::pickupPromptUpdate` | Checks bag space, looks up `itemName` by `itemId`, adds item on Yes |
| `0x5E66D0` | `sSubScreen::pickupFinish` | Calls `sItemPut::remove` on Yes (floor or `param3 & 1` script-linked item) |
| `0x5F5B20` | `rItemAngle::load` | Parses `item\itemAngleData` (`"itm\0"`, v1, 136 × `float[3]`) |
| `0xDCC010` | `sArrange*` | Global arrange manager singleton |
| `0xDCE0A8` | `sItemPut*` | Global floor-item manager (28 × `0x24` slots at `+0x20`) |
| `0xDCBF44` | `sItem*` | Global inventory manager singleton |

---

## In-game verification

Run on Windows with the `dinput8.dll` loader and its overlay ([Loader](Loader.md)): a patched `loctbl.arc` at `biorand\arc\arrange\loctbl.arc`, built from the vanilla archive with `ArrangeFile.Builder` and `ArcFile.Builder` (biohazard-utils `re0` branch). The loader log shows `redirect <game>\nativePC\arc\arrange\loctbl.arc -> <game>\biorand\arc\arrange\loctbl.arc` at the start of each new game. Only `arrange\loctbl0100` (Normal) was changed; the other 13 entries kept their zlib streams. New game on Normal each time.

### Changing an existing record (`tr05` Handgun Ammo ×15 → Hunting Gun ×2)

`loctbl0100` byte `0x02E5` `0x20` → `0x05` and `0x02EA` `0x0F` → `0x02`; nothing else in that record changed. Walked `tr07` → `tr06` → `tr02` → `tr05` (the `tr06` enemies were switched off for the walk by setting their type byte to `0`, which keeps every record offset). Result: a Hunting Gun model lies on the `tr05` floor where the ammo box was, the prompt reads "Take the Hunting Gun?", and the inventory shows Hunting Gun 2. The untouched Ink Ribbon record in the same room still gives its normal prompt. Leaving and re-entering the room to check that the pickup stays gone was **not** tested.

### Adding a record (`tr07`, which has no pickups)

A new 32-byte record appended to the end of `tr07`'s block (room entry count 9 → 10, file 19,278 → 19,310 bytes):

```
71 05 00 00 00 FF 02 00   type 0x71, item 5 (Hunting Gun), flag 0, param3 0, param4 0, param5 0xFF, amount 2
00 00 AF 44 00 00 00 00 00 00 52 43   position (1400, 0, 210)
00 00 00 00 00 00 00 00 00 00 00 00   rotation (0, 0, 0)
```

Result: the gun model lies in the aisle near the Restaurant Car door, the prompt reads "Take the Hunting Gun?", and the inventory shows Hunting Gun 2. **So the randomizer can add pickups, not only change existing ones.** Things to keep in mind:

* Every record gets its `sArrange` slot from its position in the whole table, so adding a record shifts the slot of every record in later rooms. **Rule since [#102](https://github.com/biorand/re0/issues/102) (option A):** records may only be appended at the *end* of a room's block, so every record already in a room keeps its room index (`EnemyDeath(slot)`, `ObjPosSetOff`, spoiler and spawn-log addresses). Saves stay safe for a seed because `sArrange::loadFromSave` (`0x4103E0`) restores every record from the save; only spawn-pose resets (`0x411E20`) read the installed table, which matters only when a save is loaded with another seed's or the vanilla table installed. See [Enemy Count#what-shifting-save-slots-actually-breaks](Enemy-Count.md#what-shifting-save-slots-actually-breaks). Items still never add records; only the enemy count option does. The runtime table and the per-room floor item list (28) have fixed sizes; see the `ArrangeFile.Builder` remarks and [Room indexing and runtime `sArrange` table](#room-indexing-and-runtime-sarrange-table).
* Position is in world units of the room: in `tr07` the aisle is at z ≈ 210, the Restaurant Car door at x ≈ 1500. An item placed inside seat geometry (z = 260–300 here) rendered but we could not reach it to pick it up. The pickup needs Rebecca to stand next to it and roughly face it.
* The Rebecca (`0x02`) record of `tr07`, (770, 0, 300), is **not** where a new game puts her: an item placed exactly there was hidden in the seats and could not be picked up from the start position, and items at x = 850 showed up between the camera and Rebecca. Do not use the player records as anchors for new pickups.
* Fields copied from a vanilla floor item (`flag 0`, `param3 0`, `param4 0`, `param5 0xFF`) are enough; `ArrangeBuilderEntry.CreateItem` writes the same values.
