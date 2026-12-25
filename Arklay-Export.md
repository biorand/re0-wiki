# Arklay export: schema research and RE0 mapping

Research and the graph export for [#98](https://github.com/biorand/re0/issues/98) (step 6 of [Room Data and Bot Plan](Room-Data-and-Bot-Plan.md)): how
`data/rooms/*.json` and the randomizer's map (`src/BioRand.RE0/data/map.json`) would map onto Arklay's room,
graph and room-fact files, and what `tools/rooms export-arklay` writes today.

**Status: the graph-only export is built** (decisions 1, 4 and 6, [#121](https://github.com/biorand/re0/pull/121)): `tools/rooms export-arklay`
writes `map.xml`, one `random.xml` per scene and a sidecar, see [Graph export](#graph-export). The `room.xml` part
(units, cameras, collision, scripts, variants) still waits on decisions 2, 3 and 5 and on
[#94](https://github.com/biorand/re0/issues/94)'s in-game coordinate check.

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
* `random.xml`: one or more logical rooms `<room key name tags door-rando player>`, then the directory's enemy
  `<spot>`s. A room with `player` is dropped for the other player, children included.
  * `<door id name target kind lock key allowed-locks no-unlock randomize requires ignore-in-graph tags door-rando player>` with an
    `<entrance x y z d cut>` (arrival point; `d` is the RE 1 direction, 4096 per turn). `target` is
    `<room key>:<door id>`; a logical sub-room is `10C/BACK`.
  * `<flag name requires tags door-rando player>`, `<item id flag type amount group name requires document hidden
    optional lock tags player door-rando>`, `<enemies id flag kind include exclude max-difficulty restricted player>`.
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
| `pickups[]` + `map.json` items | `random.xml` `<item>` | `flag` (pickup flag) and `type` mean RE 1 script fields; RE0 placements live in `.loc2`/`.bes2` (see [Item Placement Format](Item-Placement-Format.md)) |
| `enemies[]` | `<enemies>`, `<spot>`, `map.xml` `<enemies>` | Spots derivable; rules and catalogue need RE0 enemy kinds (see [Enemy IDs](Enemy-IDs.md)) |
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
   `.bes2` (see [Room Script Format](Room-Script-Format.md)); the plan rules out an RE0 VM in Arklay. Without a script, an exported
   room has no doors or action zones in the engine; `<doors>` only overrides an AOT's target.
7. **Strict reader.** `room.xml` refuses unknown elements and attributes, so RE0-only facts (floor levels,
   walk grid, `mTrans`, partner entries, variant flags) cannot ride along in the same file without an Arklay
   change.
8. **Pickup and enemy fields.** `random.xml` items and enemy rules carry RE 1 script facts (pickup flag in
   `FG_ITEM`, item model `type`, enemy slot ids and `random_enemies()` placeholders). RE0 places items and
   enemies through `.loc2` tables and `sArrange`, so these fields have no direct source.

## Decisions

Each one is a maintainer call (this repo and Arklay).

1. **Room id mapping and folder layout. Decided:** long ids, stage `tr`=`01` … `pl`=`06` and the scene's own
   room byte (`tr05` → `01-05`, `sh31` → `02-31`), under a separate pack root `games/re0/`, so no RE0 room is
   mistaken for an RE 1 room. The Arklay maintainer has not yet agreed to this mapping and layout; that reply is
   still pending.
2. **Unit scale and axes.** Open. Wait for #94's live check, then fix one scale and sign convention for
   positions and one rule for headings.
3. **Variants.** Open. Either one folder per RE0 scene (variants become separate rooms with `origin` set to the
   base room), or an Arklay change that accepts RE0 flag terms in `when`. The export lists every scene's
   `bgchange` variants and flags in the sidecar for this decision.
4. **Characters. Decided:** Rebecca is Arklay player `jill` and Billy is `chris`. This page offered an Arklay
   change or a lossy mapping without picking one; Namsku chose the mapping, with Rebecca as `jill`.
   `character(...)`, `together(...)`, the characters and the splits go to the sidecar instead of being dropped.
5. **Scope of `room.xml`.** Open. Which Arklay tools should read RE0 rooms (`arklay verify`, the room debug
   views, the bot's room metadata reader), and whether a room without scripts, masks or lights is acceptable to
   them. The plan's "done" condition (Arklay's tools read every exported room without errors) depends on this.
6. **Graph-only first. Decided and built:** `map.xml` + `random.xml` with no camera, unit or script decision.

## Graph export

```sh
dotnet run --project tools/rooms -- export-arklay            # writes out/arklay/
dotnet run --project tools/rooms -- export-arklay --check    # byte-compares out/arklay/
```

`--in` (default `data/rooms`) and `--out` (default `out/arklay`) override the folders. The graph is the
randomizer's embedded `src/BioRand.RE0/data/map.json`; `data/rooms/index.json` gives the canonical scenes and
their `bgchange` variants. No game folder is needed, and the same inputs always give the same bytes. `--check`
also reports `random.xml` files that the export no longer writes, and a normal run deletes them.

| File | What |
|------|------|
| `games/re0/biorand/map.xml` | `<begin-end start="01-07" end="06-18">` and the item catalogue (102 items) |
| `games/re0/room/<ss-rr>/random.xml` | 109 files (one per scene the graph uses) with 123 logical rooms, 269 doors, 19 flags and 229 items |
| `re0-graph.json` | Sidecar (format `1`), outside the pack root: what Arklay's strict schema cannot hold |

**Validated with Arklay's reader.** The export was parsed with `arklay_biorand::map::Map::parse` (Arklay
`bab280c`), which is strict (unknown elements or attributes, bad values and dangling references are errors), from
a throwaway harness outside this repo: all 109 files and 123 rooms are read without errors. The reader showed
that an item's `amount` is a byte (see below), and that `map.xml`'s `<enemies>` and an item's `flag` may be left
out.

### Mapping

| `map.json` | Arklay | Notes |
|------------|--------|-------|
| room key `tr05` | key `01-05` in `room/01-05/` | Hex digits upper case in keys and lower case in folder names, as Arklay's `10C` in `room/10c` |
| logical room `tr0c-west` (`id: tr0c`) | part `01-0C/WEST` in `room/01-0c/` | The part is the key less `<id>-`, upper case. `cable-car-billy` (`id: ch03`) keeps its whole key: `04-03/CABLE-CAR-BILLY`. The base room comes first in its file |
| `name`, `tags` | `<room name tags>` | Tags as is (`save`, `begin`, `end`, `door-start`) |
| room `character` | `player` on `<room>` | `rebecca` → `jill`, `billy` → `chris` (16 rooms). Arklay drops the whole room for the other player, so doors, flags and items carry no `player` of their own |
| door `id`, `name`, `kind` | `<door id name kind>` | Kinds as is (`locked`, `unlock`, `blocked`, `oneway`, `noreturn`) |
| door `target` | `target="<key>:<far door id>"` | The far door is the target room's door that leads back here. Several doors between the same two rooms pair in order (`tr08` ↔ `tr09`: `1`↔`0`, `2`↔`2`). With no far door, or one without an `id`, the target is the bare key (a fixed exit). A door that leads back into its own room pairs with a neighbouring door of that room (`i` ↔ `i xor 1`), never with itself; `ch06` door 5 has no partner and keeps the bare key. 235 doors name a far door and 34 do not |
| door `randomize: false`, room `doorRandoDisabled` | `randomize="false"` | 130 doors: a room the door randomizer leaves out keeps all its doors vanilla |
| `requires` `item(n)`, `flag(name)` | same atoms | Flag names as is (`tr0c-walls`) |
| `requires` `room(key)` | `room(<Arklay key>)` | `room(pl02)` → `room(06-02)` |
| `requires` `character(...)`, `together(...)` | not written | 54 atoms over doors, items and flags, all kept in the sidecar's `dropped` lists |
| room `flags[]` | `<flag name requires>` | |
| item location `id`, `item`, `count`, `group`, `name`, `optional` | `<item id type amount group name optional>` | `type` is the vanilla item. `name` is written only where `map.json` sets one (20 items); the others take the catalogue name through `type`. A `count` over 255 (`tr05` item 1 is `300`, item 2 is `65535`) leaves `amount` out and goes to the sidecar |
| item `fixed`, `allowedKeys` | not written | Sidecar (58 fixed locations) |
| catalogue `name`, `kind`, `max`, `ammo`, `group`, `amount` | `map.xml` `<item>` | `max` is always written; the export fails if `max` exceeds 16 bits (Arklay reads `u16`) or the catalogue `amount` exceeds a byte (`u8`). Kinds as is: RE0 spells `key/reusable`, where Arklay's RE 1 data keeps classic's `key/reusuable` |
| rooms tagged `begin` and `end` | `<begin-end start end>` | `tr07` → `01-07`, `pl18` → `06-18` |
| `characters`, `splits` | not written | Sidecar, with Arklay keys and players |

Logical rooms: `01-0C/WEST`, `01-11/PANTRY`, `02-09/1F`, `04-00/INNER`, `04-03/CABLE-CAR-BILLY`, `04-05/B`,
`05-02/B4F`, and the `/SOLO` parts of `06-00`, `06-01`, `06-04`, `06-05`, `06-0C`, `06-0D` and `06-0E`.

### Sidecar `re0-graph.json`

| Field | What |
|-------|------|
| `players` | `{"billy": "chris", "rebecca": "jill"}` |
| `characters[]` | `name`, `player`, `join` (Arklay key), `inventory` |
| `splits[]` | `name`, `from`, `requires`, `sides[]` (`character`, `player`, `begin`, `end`) |
| `scenes[]` | `scene`, `directory`, `variants[]` (`scene`, `longId`, `flag`) from `data/rooms/index.json` (109 scenes, 50 variants) |
| `rooms[]` | Every logical room: `key`, `mapKey`, `scene`, `character`, `player`, `split`, `doorRandoDisabled`, and only the doors, items and flags that lost something |
| `rooms[].doors[]` | `index` (position in the room), `id`, `randomize`, `reason`, `dropped` (door names are in `random.xml`) |
| `rooms[].items[]` | `id`, `amount` (over 255), `fixed`, `allowedKeys`, `dropped` |
| `rooms[].flags[]` | `name`, `dropped` |

`mapKey` makes the key mapping reversible. `tools/rooms/ArklayIds.cs` holds the scene ↔ long id functions and
the map key ↔ Arklay key table, and `ArklayExportTests` checks both round trips.

### Blocked doors into dropped rooms

Three doors in Billy's game lead into Rebecca-only cable-car rooms, which Arklay drops for Billy (`player`
filter). The doors stay in the export:

| Door | Target |
|------|--------|
| `02-1E` door 1 | `06-19` |
| `04-03` door 1 | `04-0C` |
| `06-00` door 0 | `06-19` |

All three are `kind="blocked"` and `randomize="false"`, and Arklay's key graph skips blocked doors, so they are
harmless today. A future Arklay check that every door target exists would trip on them.

### Not exported yet

* `<entrance>` (arrival points) and enemy `<spot>`s: need decision 2.
* Item `flag` (pickup flag) and enemy rules: RE0 places items and enemies through `.loc2` and `sArrange`, not
  RE 1 script fields (see [Item Placement Format](Item-Placement-Format.md) and [Enemy IDs](Enemy-IDs.md)).
* `room.xml`, cameras, collision, masks and scripts: decisions 2, 3 and 5 and #94.
