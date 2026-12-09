# Arklay export: schema research and RE0 mapping

Research for [#98](https://github.com/biorand/re0/issues/98) (step 6 of [[Room Data and Bot Plan]]): how
`data/rooms/*.json` and the randomizer's map (`src/BioRand.RE0/data/map.json`) would map onto Arklay's room,
graph and room-fact files.

**Status: research only. No exporter has been written.** The mapping needs the maintainer decisions listed in
[Decisions needed](#decisions-needed), and step 6 depends on coordinate rules that [#94](https://github.com/biorand/re0/issues/94)
has not settled in game yet. Step 3 of the plan's step 6 also says to agree the room id mapping, the folder layout
and the Arklay tools that should read RE0 rooms with Arklay's maintainer before writing the exporter.

## Sources

Arklay is public under the MIT licence: https://github.com/arklay-engine/arklay, read at `main` commit
`bab280ca5895d084f57033e938b65a58641833d0` (5 Dec 2026). Only its documentation and the schema descriptions in
its sources were read. No Arklay code was copied.

| What | Where in Arklay |
|------|-----------------|
| Room folder, `room.xml`, variants, room ids, door overrides | `docs/packs/rooms.md`, module docs of `src/room/xml.rs`, `RoomId` in `src/state.rs` |
| Randomizer map files (`biorand/map.xml`, `room/<id>/random.xml`) | `crates/arklay-biorand/README.md`, module docs of `crates/arklay-biorand/src/map.rs`, samples under `games/re1/` |
| Bot room facts (`room/<id>/bot.xml`) | samples under `mods/bot/room/`, `mods/bot/README.md` "Room metadata" |

## Arklay's formats

### Room ids and folders

* A pack has one folder per room, `room/<id>/`, and the folder name is the room id. Nothing in a room names
  another file.
* Short id: a stage character (`1`–`7` or `a`–`g`) and two hex digits for the room (`105`, `10b`). The engine's
  `RoomId` keeps the room as `0x00`–`0x1F` for the original games.
* Long id: `SS-RR` with two hex digits each (`09-40`), for rooms past the original games' stages and rooms
  (generated games). `09-40-1` names one player's RDT.
* A short id is not just a name: the engine keys quirks, music and sound rows, effect and light tables, masks,
  the RE1 second mansion visit and script stage/room bytes to the original room with that id. A room copied
  from another declares it with `<room origin="...">`.

### `room/<id>/room.xml` (format `3`)

The room as the engine runs it. Elements: `<ambient>`, `<lights>`, `<cameras>` (position, look-at point, roll,
integer `fov`, mask sprites per camera), `<cameraSwitches>` (RVD-style quads per camera with a flat
`zoneIndex`), `<collision>` (SCA boxes in four quadrants around a centre `cellX`/`cellZ`, with `shape`, `step`
and collision flags), `<walkZones>`, `<footsteps>`, `<slots>`, `<doors>` (target overrides by AOT slot) and
`<strings>`. Unknown elements or attributes are refused. Every room also expects its scripts (`room.scd` or
`room.akscr`), camera backgrounds `cut/<cam>` and mask pages `mask/<cam>`.

Variants are one folder with `when="..."` attributes. The only terms are `CHRIS`, `JILL`, `MANSION1` and
`MANSION2` (with `!`); any other term is an error.

`<room game="re2">` selects the RE 2 dialect. A room may also be a single `room.rdt` (RE 1 or, with
`src/rdt2.rs`, RE 2 dialect) instead of `room.xml`.

### `biorand/map.xml` and `room/<id>/random.xml`

A port of BioRand classic's `rdt.json` (`BR/Map.cs`), the same lineage as this repo's `map.json`.

* `map.xml`: `<begin-end start end>`, `<items>` (`id`, `name`, `kind`, `max`, `ammo`, `group`, `amount`,
  `discard`) and the `<enemies>` catalogue (groups, entries, poses).
* `random.xml`: one or more logical rooms `<room key name tags>`, then the directory's enemy `<spot>`s.
  * `<door id target kind lock key allowed-locks no-unlock randomize requires tags door-rando player>` with an
    `<entrance x y z d cut>` (arrival point; `d` is the RE 1 direction, 4096 per turn). `target` is
    `<room key>:<door id>`; a logical sub-room is `10C/BACK`.
  * `<flag name requires>`, `<item id flag type amount group name requires document hidden optional lock player
    door-rando>`, `<enemies id flag kind include exclude max-difficulty restricted player>`.
  * `requires` is a space-separated list of atoms. Only `item(n)` (`n` a byte), `flag(name)` and `room(key)`
    exist.
  * `player` is `chris` or `jill` only.

### `room/<id>/bot.xml` (format `2`)

Per-room bot facts: `<avoid>`, `<revisit>`, `<fight>`, `<leave>` with a door `slot`, an RE 1 flag
(`bank`/`bit`, `while`), `character` (`chris`/`jill`), story parameters in `when` and a free-text
`reason`/`label`.

## Mapping from RE0 data

| RE0 source | Arklay target | Status |
|------------|---------------|--------|
| Scene code (`tr05`) | folder name `room/<id>/` | **Decision 1** |
| `variants[]` / `bgchange.bct2` flag variants (50 scenes) | `when` variants of one folder | **Blocked**: `when` takes only `CHRIS`/`JILL`/`MANSION1`/`MANSION2` (decision 3) |
| `floor.levels[].walkable` grid + `wallSegments` | `<collision>` SCA boxes per quadrant (cover blocked cells with few boxes) | Derivable once units are fixed (decision 2) |
| `cameras[]` (`pos`, `rot`, `dist`, `near`, `far`, `fovFlag`) | `<camera x y z lookX lookY lookZ roll fov>` | **Blocked**: `cameras[].target` is `null` until #94 settles projection; no RE0 → RE 1 `fov` rule |
| Camera switch zones | `<cameraSwitches>` | **Blocked**: no camera triggers in `data/rooms` (no cond `35` and no `cameraMask` triggers); would need a visibility-based derivation |
| `zones[]` door/action triggers | AOTs set by the room script; `<doors>` only overrides targets | **Blocked**: Arklay keeps door and action zones in the room's script, and RE0's `.bes2` scripts have no Arklay equivalent (decision 5) |
| HD camera backgrounds (`arc/room/hd/`) | `cut/<cam>.png`, `mask/<cam>` | Needs the game folder and `.tex` decoding; masks have no RE0 counterpart (RE0 uses depth `_z` textures) |
| `entries[]` (`pos`, `heading`) | `<entrance x y z d>` of the doors that arrive there | Derivable once units are fixed (`d = heading / 2π × 4096`) |
| `map.json` `beginEndRooms` | `<begin-end start end>` | Direct, after decision 1 |
| `map.json` `items` (ids ≤ 179) | `map.xml` `<item>` | Direct for `id`, `name`, `kind`; `aliasOf` has no target |
| `map.json` rooms, doors (`target`, `kind`, `randomize`, `requires`) | `random.xml` `<room>`, `<door>` | Direct for `target`, `kind`, `randomize`; logical nodes (`tr0c-west`, 14 of 123) map to `<base>/<PART>` keys |
| `requires` atoms (`item` 51, `flag` 53, `room` 4, `character` 46, `together` 1) | `requires` atoms | **Blocked** for `character(...)` and `together(...)` (decision 4) |
| `map.json` `characters`, `splits`, room `character`/`split` | none | **Blocked** (decision 4) |
| `pickups[]` + `map.json` items | `random.xml` `<item>` | `flag` (pickup flag) and `type` mean RE 1 script fields; RE0 placements live in `.loc2`/`.bes2` (see [[Item Placement Format]]) |
| `enemies[]` | `<enemies>`, `<spot>`, `map.xml` `<enemies>` | Spots derivable; rules and catalogue need RE0 enemy kinds (see [[Enemy IDs]]) |
| Bot room facts (step 5) | `bot.xml` | **Not available**: step 5 ([#97](https://github.com/biorand/re0/issues/97)) has not produced room facts; `overrides.json` is empty |

## Schema differences

1. **Room ids.** RE0 has six gameplay stages (`tr`, `sh`, `dm`, `ch`, `bt`, `pl`) and 20 scenes above room
   `0x1F` (`tr20`–`tr22`, `sh20`–`sh31`, `ch20`, `pl20`, `pl21`), which the short form's original-game range does
   not hold. A short id would also inherit the RE 1 room's quirks, music, lights and masks.
2. **Variants.** RE0 variants are separate scenes chosen by `bgchange.bct2` from story flags (50 variant scenes
   over 109 base rooms). Arklay variants are one folder keyed only by player and mansion visit.
3. **Characters.** RE0 has Rebecca and Billy, both playable at once, with partner-only actions and forced splits.
   Arklay has one player, `chris` or `jill`, and no `character(...)`/`together(...)` requirement atoms.
4. **Units and angles.** RE0 room data is MT Framework room-local units (treated as cm, `Y` up, plus a per-scene
   `mTrans` offset whose live meaning #94 has not confirmed). RE 1 rooms use RE 1 world units and 4096-step
   directions. The scale and axis signs between the two are not fixed.
5. **Cameras.** RE0 cameras are free 3D cameras over pre-rendered HD cuts with depth maps. RE 1 cameras are a
   position, a look-at point and an integer projection `fov`, with mask sprites for depth. There is no settled
   conversion, and RE0 has no mask pages.
6. **Scripts and zones.** Arklay rooms run SCD/`akscr` scripts that arm doors, items and action zones. RE0 runs
   `.bes2` (see [[Room Script Format]]); the plan rules out an RE0 VM in Arklay. Without a script, an exported
   room has no doors or action zones in the engine; `<doors>` only overrides an AOT's target.
7. **Strict reader.** `room.xml` refuses unknown elements and attributes, so RE0-only facts (floor levels,
   walk grid, `mTrans`, partner entries, variant flags) cannot ride along in the same file without an Arklay
   change.
8. **Pickup and enemy fields.** `random.xml` items and enemy rules carry RE 1 script facts (pickup flag in
   `FG_ITEM`, item model `type`, enemy slot ids and `random_enemies()` placeholders). RE0 places items and
   enemies through `.loc2` tables and `sArrange`, so these fields have no direct source.

## Decisions needed

Each one is a maintainer call (this repo and Arklay). A proposal is given for each; none is implemented.

1. **Room id mapping and folder layout.** Proposal: long ids, stage `tr`=`01` … `pl`=`06` and the scene's own
   room byte (`tr05` → `01-05`, `sh31` → `02-31`), under a separate pack root (for example `games/re0/`), so no
   RE0 room is mistaken for an RE 1 room.
2. **Unit scale and axes.** Wait for #94's live check, then fix one scale and sign convention for positions and
   one rule for headings.
3. **Variants.** Either one folder per RE0 scene (variants become separate rooms with `origin` set to the base
   room), or an Arklay change that accepts RE0 flag terms in `when`.
4. **Characters.** Either export Rebecca as `chris` and Billy as `jill` and drop `character`/`together`
   requirements (lossy), or an Arklay change for `rebecca`/`billy` players and the two atoms.
5. **Scope of `room.xml`.** Which Arklay tools should read RE0 rooms (`arklay verify`, the room debug views,
   the bot's room metadata reader), and whether a room without scripts, masks or lights is acceptable to them.
   The plan's "done" condition (Arklay's tools read every exported room without errors) depends on this.
6. **Graph-only first?** `map.xml` + `random.xml` (doors, targets, locks, items, logical rooms) is the part that
   maps almost one to one. Exporting that first, after decisions 1 and 4, needs no camera, unit or script
   decision.

## Once decided

With decisions 1, 4 and 6 settled, a `tools/rooms export-arklay` subcommand can write `out/arklay/biorand/map.xml`
and `out/arklay/room/<id>/random.xml` from `data/rooms/` and `map.json`, offline and deterministic, with tests
in the same style as `RoomSvgViewerTests`. The `room.xml` part follows decisions 2, 3 and 5 and #94.
