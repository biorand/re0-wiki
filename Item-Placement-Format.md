# Item Placement Format

All executable addresses on this page assume **re0hd.exe (Jan 28 2025 Steam build, `MasterRelease Jan 28 2025 16:45:59`, image base `0x400000`, no ASLR)**.

## Verification status

- **Statically verified** (from unpacked `.text` disassembly of `re0hd.exe` and inspection of all 14 `.loc2` files, all 218 `.bes2` room scripts, `item\itemAngleData`, and `msg_eng.arc`):
  - On-disk source archives and paths for both level-placed pickups (`rArrange` `.loc2`) and script-granted pickups (`rEventScript` `.bes2`)
  - Exact binary layout of `.loc2` (`rArrange::load` at `0x40EB50`) and runtime `sArrange` / `sItemPut` records
  - Automatic resolution of pickup 3D model/archive, animation, sparkle effect, pickup prompt text, inventory slot rules, and picked-up persistence from `itemId`
  - Role of the other candidate leads (`rItemAngle`, `rSceneInfo`, `locfix00`–`locfix03`)
- **Pending in-game verification** (not yet run because RE0 HD cannot be launched on a headless Linux environment without Wine/Proton/Steam):
  - Editing one floor pickup's `itemId` and `amount` in `arrange\loctbl0100` inside `nativePC/arc/arrange/loctbl.arc` and confirming in-game that the new model renders, the pickup prompt shows the new item name, and picking it up grants the new item and amount (see [Pending in-game verification](#pending-in-game-verification) below).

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

## Pending in-game verification

To verify this format in-game on a Windows or Steam/Proton machine:

1. Unpack `nativePC/arc/arrange/loctbl.arc` (e.g. with `IntelOrca.Biohazard.Mt.Arc.ArcFile` in `biorand/biohazard-utils` `re0` branch).
2. In `arrange\loctbl0100` (Normal difficulty), edit an early Train floor pickup (both are reachable within ~1 minute of starting a New Game on Normal from `tr07`):
   - **`tr05` (room `0x05`) Handgun Ammo ×15** — record starts at decompressed offset **`0x02E4`**:
     - `0x02E4`: `0x71` (`entityType`, keep unchanged)
     - `0x02E5`: `0x20` (32 = Handgun Ammo) → change to e.g. **`0x21`** (33 = Shotgun Ammo) or **`0x2B`** (43 = Green Herb) or **`0x06`** (6 = Shotgun)
     - `0x02EA..0x02EB`: `0x0F 0x00` (15) → change to e.g. **`0x07 0x00`** (7) or **`0x01 0x00`** (1)
   - *(Alternative)* **`tr04` (room `0x04`) Green Herb ×1** — record starts at decompressed offset **`0x0220`** (`0x0221` = `0x2B`, `0x0226..0x0227` = `0x01 0x00`).
3. Repack `loctbl.arc` and load it via an overlay/modified `nativePC/arc/arrange/loctbl.arc`.
4. Start a New Game on **Normal**, walk to `tr05` (or `tr04`), and verify:
   - The 3D pickup model on the floor matches the new `itemId`.
   - Examining it displays `"Will you take the <new item name>?"`.
   - Accepting adds the new `itemId` with the edited `amount` to inventory.
   - Leaving and re-entering the room keeps the pickup gone (and saving/reloading preserves that state).
