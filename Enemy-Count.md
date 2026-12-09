# Enemy Count

Research for [#102](https://github.com/biorand/re0/issues/102): randomizing how many enemies a room has, including adding enemies to rooms that have none in vanilla. Addresses are for the Steam **Jan 28 2025** `re0hd.exe` ([[Executable]]). Related: [[Enemy Spawn Format]], [[Item Placement Format]], [[Loader]].

**Status: the add part needs a decision from the maintainers** (see [Options](#options-for-added-enemies)). Removing enemies needs no decision.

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
| **A. Append records to a room's block in `loctbl0100`** (recommended) | `ArrangeBuilderEntry.CreateEnemy` at the end of the room's block, so records already in the room keep their room index (`EnemyDeath(slot)`, `ObjPosSetOff` index, spoiler and spawn-log addresses stay valid). | Same seed: fine (above). Another seed's or vanilla save: spawn-pose resets can use the wrong pose. | Breaks the current rule "records are never added" (`ArrangeEdit`, `EnemyEdit`, [[Graph Design]]). Room indices of added records are new, so the spoiler lists them as additions. |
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
| `sh0b` | Cerberus (`0x2A`) | 32 / 45 | — | — | 45: **the game exits while loading the room** (right after `em2a.arc`), also from a fresh start. 32 not reached in the run. |
| `sh1e` | Plague Crawler (`0x2C`) | 24 | 24 | 26 | OK |
| `sh1e` | Plague Crawler (`0x2C`) | 45 | — | — | **The game exits while loading the room** (right after `em2c.arc`). |
| `pl21` | Hunter (`0x2F`) | 30 | 30 | 33 | OK |
| `pl21` | Hunter (`0x2F`) | 60 | **53** | 56 | Extra records skipped; the Hunters killed Rebecca within seconds. |
| `dm04` | Eliminator (`0x39`) | 30 | 30 | 34 | OK, 60 FPS |
| `dm04` | Eliminator (`0x39`) | 50 | 50 | 54 | OK |
| `dm07` | Zombie via `locfix00` | 3 | 3 | 7 | OK |

So:

* About **53 enemies** (59 live units in `sh00`) is where the game stops creating units. It skips the remaining records of the room in slot order, which includes the room's `locfix00` objects and any pickup after them, so an over-full room can lose objects the story needs.
* **Cerberus and Plague Crawler crash the game** somewhere between 25 and 44 in one room (both are `sEnemy` pooled families; the wiki's 20-slot pool figure was exceeded at 24 without trouble, so the real limit is not 20).
* Zombies, Hunters and Eliminators showed no crash up to the unit ceiling.
* Vanilla's largest non-Leech room is `tr06` with 12 records (not all live at once); a randomizer cap of 12–16 per room stays far below every limit above.

---

## Rules for an implementation

From the issue and earlier findings; these apply whichever option is chosen.

* **Never change or remove**: bosses and story enemies (`EnemyTypes.IsFixed`), types coupled to a room script (`ArrangeEnemyInfo.HasScriptCheck`: `EnemyDeathTypeAll` opcode/trigger, `ObjPosSetOff`, [#70](https://github.com/biorand/re0/issues/70)), records of rooms with slot-based `EnemyDeath(slot)` (`tr02`, `tr07`, `tr0b`, `tr10`, `tr16`, `tr1b`, `tr1f`), and records whose spawn, act or display flag is set by an event. Only 46 of the 345 campaign records have all three flags `0`.
* **Combat rooms** (`cond 25` / `EnemyDeathTypeAll`, [#63](https://github.com/biorand/re0/issues/63)): keep at least one record of the checked type, or leave the room out. Removing all of them makes the check fire at once; removing the `ObjPosSetOff` target in `dm0a` hangs the game.
* **One enemy sound bank per room** ([#81](https://github.com/biorand/re0/issues/81)): added enemies use the room's family.
* **No Lurker** added anywhere ([#80](https://github.com/biorand/re0/issues/80), [#84](https://github.com/biorand/re0/pull/84)); **no wide family** (Hunter, Plague Crawler) on a point below `EnemyTypes.WideClearance` or in a narrow room ([#88](https://github.com/biorand/re0/pull/88)).
* **Spawn points**: walkable cells of the room's main floor level with enough `<room>a.sbc` clearance (`RoomCollision.MeasureClearance`, [[Collision Format]]), away from `.bscn` entry points and door zones, apart from each other. Save and safe rooms stay empty.
* **Budgets**: stay well under the limits above, and keep `sEnemy` pooled families (Cerberus, Plague Crawler) at or below 20 per room.
* **Spoiler**: list added (new room index) and removed records; `tools/verify-seed.ps1` checks them in the spawn log.
