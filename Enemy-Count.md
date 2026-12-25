# Enemy Count

Research for [#102](https://github.com/biorand/re0/issues/102): randomizing how many enemies a room has, including adding enemies to rooms that have none in vanilla. Addresses are for the Steam **Jan 28 2025** `re0hd.exe` ([Executable](Executable.md)). Related: [Enemy Spawn Format](Enemy-Spawn-Format.md), [Item Placement Format](Item-Placement-Format.md), [Loader](Loader.md).

**Status: decided, option A** ([comment](https://github.com/biorand/re0/issues/102#issuecomment-7569562670)). Added enemies are new records appended at the end of a room's block; removed enemies are set to type `0` in place. Implemented behind `enemies/count/enabled` (default off), see [Implementation](#implementation-phase-2).

---

## Where would added enemies come from?

### No spare records in the Normal table

Scan of `arrange\loctbl0100` (104 rooms, 589 records):

| Type | Records | Usable as a spare enemy record? |
|---|---:|---|
| `0x00` (empty) | 0 | None exist. |
| `0x71` pickup | 220 | Only a location the item randomizer leaves empty. With the default item distribution none is empty, because each item kind's count is rounded up to fill every location (`ItemRandomizer`). |
| `0x78` script marker | 18 | No: used by room scripts. |
| `0x02` / `0x05` player | 6 | No: start and partner positions. |
| `0x40` Leech | 135 | No: Mimicry Marcus swarms, fixed. |
| other enemies | 210 | Only inside their own room (moving one changes nothing). |

So with in-place edits a room can lose enemies (type `0`, the value the game writes for a taken pickup) but can not gain any. A record can't move to another room in place: records are grouped by room, so moving one shifts every room between the two.

### What "shifting save slots" actually breaks

`sArrange::initTable` (`0x412110`) gives each `.loc2` record the next slot in room order, so a record added to room *R* moves the slot of every record in rooms after *R*. Disassembly of the save path shows a save does not depend on the installed table for those slots:

* `sArrange::loadFromSave` (`0x4103E0`) copies all **1,000** nodes (`next`, room index and the whole `0x54`-byte `rArrangeEntry`), all 175 `roomHeads`, `freeHeadSave` (`+0x24FA4`), `+0x24FAC..+0x24FBC` and the Leech Hunter variant from the save.
* `+0x24FAC` is the initial record count: `initTable` sets it to the first free slot after the table (`0x4123E2`), and `0x410130` returns it to `sItemPut::remove` to tell level pickups from dropped items. It is restored from the save, not recomputed.
* `sArrange::reloadOnLoadGame` (`0x4107B0`) then cuts every link into the fixed pool (`next >= 1000` and `roomHeads >= 1000` set to `-1`), re-reads the table only to rebuild the per-slot spawn poses (`0x410E90` → `InitialTransform[slot]` at `+0x1C388`), reloads `locfix00` into slots `1000..1255` (`0x4112B0`), and copies saved overflow slots `savedCount..999` back over the fixed records they match by `(type, subId)`.
* `InitialTransform[slot]` is read by `0x40FC10` from `0x411E20`, which puts a unit back on its record's spawn pose (callers in the room controller `0x61A1C0`, `0x61B720`, `0x61B7B0`).

So:

* **A save made with a seed and loaded with the same seed is unaffected** by added records: the whole saved pool comes from the save.
* **A save loaded with a different table installed** gets its own world back (its records, its item and enemy states), but spawn-pose resets (`0x411E20`) read the poses of the installed table, which point at other records if slots moved. This is the only mismatch found. In-place edits have a milder version of the same problem: a save keeps the records of the table it was made with.

### Options for added enemies

| Option | How | Save behaviour | Cost |
|---|---|---|---|
| **A. Append records to a room's block in `loctbl0100`** (recommended) | `ArrangeBuilderEntry.CreateEnemy` at the end of the room's block, so records already in the room keep their room index (`EnemyDeath(slot)`, `ObjPosSetOff` index, spoiler and spawn-log addresses stay valid). | Same seed: fine (above). Another seed's or vanilla save: spawn-pose resets can use the wrong pose. | Breaks the current rule "records are never added" (`ArrangeEdit`, `EnemyEdit`, [Graph Design](Graph-Design.md)). Room indices of added records are new, so the spoiler lists them as additions. |
| B. Append records to `locfix00` (fixed pool, slots `1000..1255`, not saved) | Same, in the table that is always loaded. | Killed added enemies come back after every save load (the fixed pool is re-read from disk; only 20 overflow slots keep state, meant for moved objects). | 164 free fixed slots. Mixes enemies into the obstacle table. |
| C. Loader-side spawn | The loader calls `sGameChara::create` on room entry. | Needs its own persistence (dead / alive per seed) in the save or a side file. | New loader feature, largest change. |
| D. Repurpose empty pickup records | Turn an empty `0x71` location into an enemy in place. | Fine. | Only exists when the item randomizer leaves locations empty, which the default config never does. |

**Verified in game** (Normal, new game, warp, loader spawn log):

* Option A: enemies appended to rooms (including `sh00`, which has none in vanilla) spawn at their positions, load their family's `emXX.arc` and sound bank, move and attack.
* Option B: three zombies appended to `locfix00` for `dm07` spawned (`table=fix kind=enemy slot=1044..1046 unit=1`).

---

## Per-room budgets (measured)

Test table: vanilla enemies of the room set to type `0`, then *N* records of one family appended on floor cells of `data/rooms/<room>.json` with at least 60 cm `<room>a.sbc` clearance, at least 250 cm from every `.bscn` entry point and at least 45–60 cm apart. Warped in with `warp_list`, counted with the spawn log one second after the room became playable.

| Room | Family (type) | Records | Spawned | Live units | Result |
|---|---|---:|---:|---:|---|
| `sh01` | Zombie (`0x16`) | 12 | 12 | 15 | OK |
| `sh00` | Zombie (`0x10`) | 24 | 24 | 31 | OK, all walk to the player |
| `sh00` | Zombie (`0x10`) | 60 | **53** | 59 | Records 58–64 (`sh00/58..64`) skipped, and the room's 4 `locfix00` objects after them too (they are flag-gated, so they would not have spawned anyway in this run) |
| `sh0b` | Cerberus (`0x2A`) | 24 | 24 | 29 | OK |
| `sh0b` | Cerberus (`0x2A`) | 29 / 32 / 33 | 29 / 32 / 33 | 34 / 37 / 38 | OK |
| `sh0b` | Cerberus (`0x2A`) | 34 / 45 | — | — | **The game exits while loading the room** (right after `em2a.arc`), also from a fresh start. |
| `sh1e` | Plague Crawler (`0x2C`) | 24 | 24 | 26 | OK |
| `sh1e` | Plague Crawler (`0x2C`) | 45 | — | — | **The game exits while loading the room** (right after `em2c.arc`). |
| `pl21` | Hunter (`0x2F`) | 30 | 30 | 33 | OK |
| `pl21` | Hunter (`0x2F`) | 60 | **53** | 56 | Extra records skipped; the Hunters killed Rebecca within seconds. |
| `dm04` | Eliminator (`0x39`) | 30 | 30 | 34 | OK, 60 FPS |
| `dm04` | Eliminator (`0x39`) | 50 | 50 | 54 | OK |
| `dm07` | Zombie via `locfix00` | 3 | 3 | 7 | OK |

So:

* About **53 enemies** (59 live units in `sh00`) is where the game stops creating units. It skips the remaining records of the room in slot order, which includes the room's `locfix00` objects and any pickup after them, so an over-full room can lose objects the story needs.
* **Cerberus crashes the game at 34 in one room**; 33 load and spawn. Plague Crawlers crash somewhere between 25 and 44 (not narrowed). Both are `sEnemy` pooled families; the wiki's 20-slot pool figure was exceeded without trouble, so the real limit is not 20.
* Zombies, Hunters and Eliminators showed no crash up to the unit ceiling.
* Vanilla's largest non-Leech room is `tr06` with 12 records (not all live at once); a randomizer cap of 12–16 per room stays far below every limit above.

---

## Rules for an implementation

From the issue and earlier findings; these apply whichever option is chosen.

* **Never change or remove**: bosses and story enemies (`EnemyTypes.IsFixed`), types coupled to a room script (`ArrangeEnemyInfo.HasScriptCheck`: `EnemyDeathTypeAll` opcode/trigger, `ObjPosSetOff`, [#70](https://github.com/biorand/re0/issues/70)), records of rooms with slot-based `EnemyDeath(slot)` (`tr02`, `tr07`, `tr0b`, `tr10`, `tr16`, `tr1b`, `tr1f`), and records whose spawn, act or display flag is set by an event. Only 46 of the 345 campaign records have all three flags `0`.
* **Combat rooms** (`cond 25` / `EnemyDeathTypeAll`, [#63](https://github.com/biorand/re0/issues/63)): keep at least one record of the checked type, or leave the room out. Removing all of them makes the check fire at once; removing the `ObjPosSetOff` target in `dm0a` hangs the game.
* **One enemy sound bank per room** ([#81](https://github.com/biorand/re0/issues/81)): added enemies use the room's family.
* **No Lurker** added anywhere ([#80](https://github.com/biorand/re0/issues/80), [#84](https://github.com/biorand/re0/pull/84)); **no wide family** (Hunter, Plague Crawler) on a point below `EnemyTypes.WideClearance` or in a narrow room ([#88](https://github.com/biorand/re0/pull/88)).
* **Spawn points**: walkable cells of the room's main floor level with enough `<room>a.sbc` clearance (`RoomCollision.MeasureClearance`, [Collision Format](Collision-Format.md)), away from `.bscn` entry points and door zones, apart from each other. Save and safe rooms stay empty.
* **Budgets**: stay well under the limits above, and keep `sEnemy` pooled families (Cerberus, Plague Crawler) at or below 20 per room.
* **Spoiler**: list added (new room index) and removed records; `tools/verify-seed.ps1` checks them in the spawn log.

---

## Implementation (Phase 2)

`EnemyCountRandomizer` (`src/BioRand.RE0/Randomization/EnemyCountRandomizer.cs`) runs after the type randomizer with its own RNG stage (`enemy-count`), drawn only when the switch is on, so with the option off seeds have unchanged gameplay (`loctbl.arc`, spoilers). Only the mod's config file gains the `enemies/count/*` keys. Config page *Enemies*, group *Enemy Count* (no group description; the switch description says Normal only and to start a new game for each seed):

| Key | Default | Meaning |
|-----|---------|---------|
| `enemies/count/enabled` | `false` | Switch. Normal only. |
| `enemies/count/min`, `enemies/count/max` | `0`, `6` | Target enemies per room (0–16), drawn per room. |
| `enemies/count/empty-rooms-percent` | `25` | Percentage (0–100, step 1) of the rooms without vanilla enemies that take part. Was `enemies/count/empty-rooms` (0–1) before the #125 review. |

### The rule on added records

"Records are never added" is replaced by: **records may only be appended at the end of a room's block** of `loctbl0100`. Nothing is inserted or moved, so every record already in a room keeps its room index (`EnemyDeath(slot)`, `ObjPosSetOff`, the spoiler and the spawn log). Saves stay safe for a seed because `sArrange::loadFromSave` (`0x4103E0`) restores all 1,000 nodes, `roomHeads` and the initial record count from the save ([above](#what-shifting-save-slots-actually-breaks)); only spawn-pose resets read the installed table. The switch description tells players to start a new game per seed. `ArrangeAddition` (mod builder) appends and checks that each new record lands at `vanilla count + k`.

### Rules applied

* **Rooms left alone**: `save`, `safe` and `box` rooms, boss rooms, slot-based `EnemyDeath(slot)` rooms (`tr02`, `tr07`, `tr0b`, `tr10`, `tr16`, `tr1b`, `tr1f`), rooms outside the seed's map.
* **Removal**: only records that are not fixed (`EnemyTypes.IsFixed`: bosses, Edward, special creatures, script-checked types) and whose enemy, act and display flags are all `0`. The type edit of a removed record is left out of the Normal table, where the record becomes type `0`; `Re0Generation.TypeEdits` keeps it for the other tables (Easy and Hard once [#122](https://github.com/biorand/re0/pull/122) writes enemy edits there). Combat rooms keep their checked type because it is fixed.
* **Addition**: never in a room with any `.bes2` enemy-type script check (`EnemyDeathTypeAll` opcode/trigger, `ObjPosSetOff`). A room with enemies keeps its single SE family and gets types it already has; rooms with mixed or non-placeable families (Crows, Spiders, Bats, Leeches, Lurkers) get none. A room without enemies gets one family by `enemies/distribution/*` (only families `EnemyTypes.CanHost` allows there) and at most 2 types. No Lurker anywhere. New records have all flags `0`, the class default `state`, and `param` taken from the room's zombies or from `enemies/difficulty`.
* **Caps**: 16 added per room; 20 enemies of a pooled `sEnemy` family per room; `loctbl0100` + `locfix00` records + added `<= 53` per room; the Normal table at most 880 records (980 saved slots minus 100 left for dropped items), i.e. at most 291 added per seed.
* **Spawn points**: `src/BioRand.RE0/data/enemy-spawns.json` (627 points in 66 rooms; 728 in 74 before save, safe and item box rooms were left out of the table, since they never get enemies), generated by `tools/enemies/generate-spawns.cs` from `data/rooms/<room>.json` and the scene archives: walk-grid cells of the main floor level (`|y| <= 50`, no stairs), `>= 60 cm` `<room>a.sbc` clearance in the room and in each variant scene, `>= 250 cm` from entry points, `>= 150 cm` from save points and item boxes, `>= 100 cm` from vanilla enemies, `>= 75 cm` from pickups and `locfix00` objects, outside door/entry trigger zones (+100 cm) and event/use-item/pickup zones (+50 cm), `>= 100 cm` apart, at most 24 per room. Every point must also be on walkable floor within 10 cm of its height (`EnemySpawnRules.MaxFloorSlope`) in the room and in every variant scene with collision data, so a variant that moves or removes floor can not leave an enemy in a wall or in the air (`EnemyCountGameDataTests.EmbeddedSpawnTable_PointsAreWalkableInEveryVariantScene`). Wide families also need `>= 50 cm` (all points have 60).
* **Spoilers**: *Enemy Count* section in the text and HTML logs; `enemyCount.removed` / `enemyCount.added` in the spoiler JSON. `tools/verify-seed.ps1` checks removed records are type `0` with no unit and added records have the spoiler's type, state and param, no spawn flag and a live unit.

### Verified in game

Steam Jan 28 2025 build, Normal, new game per seed, loader spawn log, `tools/verify-seed.ps1` (warps every changed room).

| Check | Seed / config | Result |
|---|---|---|
| Max density | `min = max = 16`, `empty-rooms = 1` (now `empty-rooms-percent = 100`; 291 added, the table cap) | 38/38 rooms reached in 2 launches; 454 records: 423 ok, 31 gated by flags, 0 mismatch, 0 missing; **added 291/291 spawned** with the spoiler's type, state and param. No crash. `pl11` hung once and was black on retry (known [#71](https://github.com/biorand/re0/issues/71) black room, not an added record). Variant scenes (`ch0c` → `ch1c`, `sh0f` → `sh25`) loaded with their added enemies. |
| Emptied rooms | `min = max = 0` | 17/17 rooms reached in 1 launch; 85 records: 83 ok, 2 gated; **removed 37/37 gone** (type `0`, no unit). The rooms load and play their room-init scripts. Story events in emptied rooms were not played through one by one. |
| Fight and save/load | `sh15`: records 0, 1 (type-randomized) and added 5, 6 (zombies, enemy HP 1) | All four spawned, attacked and were killed. Saved, quit, restarted, *Load Game* → *Continue*: the spawn log shows `sh15/0,1,5,6` with `unit=0` (saved positions and dead states restored), so **added enemies stay dead after a reload**. |
| Cerberus limit | test tables, `sh0b` | 33 OK, 34 exits while loading the room (table above). The randomizer's pooled cap of 20 stays below it. |

The bot's `LoadSlot` debug action is not a reliable way to test loading: it started the new-game opening instead and the game exited while entering `tr07` (a room the seed does not touch). Loading through the title menu worked.
