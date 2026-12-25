# Enemy IDs

All addresses, tables, and asset lists below apply to the **Jan 28 2025** Steam build (`MasterRelease Jan 28 2025 16:45:59`, 32-bit x86, image base `0x400000`, no ASLR; see [Executable](Executable.md)).

## Summary

* **38 `uEnemy*` C++ classes** exist in `re0hd.exe` (38 distinct vtables in `.rdata`).
* **32 enemy IDs** appear directly in the campaign placement tables (`nativePC/arc/arrange/loctbl.arc` → `arrange\loctbl0000` / `loctbl0100` / `loctbl0200`). Easy, Normal, and Hard have **byte-identical enemy placements**: **345 total enemy spawns across 76 rooms** (only `0x71` floor item counts differ by difficulty).
* **6 internal / sub-unit `uEnemy*` classes** (`0x3b`, `0x3e`, `0x41`, `0x42`, `0x44`, `0x45`) are never placed directly in `loctbl`; they are spawned or driven by a parent enemy or boss encounter.
* **37 enemy `.arc` files** exist under `nativePC/arc/game/em/` (every `uEnemy*` class except `0x3b uEnemy3bRebecca`, which dynamically loads Rebecca's active costume arc). The remaining 24 `.arc` files (21 folders) under `nativePC/arc/game/em/` are playable characters, outfits, heads, and hands (see [Non-enemy `emXX` archives](#non-enemy-emxx-archives)).
* **20 enemy SE `.arc` files** exist under `nativePC/arc/sound/se/enemy/`, mapped dynamically by enemy ID through a global lookup table at `.data 0x00db4120`.

## Enemy type table

Dimensions (`W × H × D` in cm, where Rebecca `em02` is `146.1 × 168.3 × 35.6`) are read directly from each model's `MOD` v210 AABB header (`+0x50` min, `+0x60` max). `Normal` counts list total spawns and room counts from `loctbl0100`; `LH` lists Leech Hunter (`loctbl0300`).

### Regular enemies — Zombies (base family, 15 IDs)

All 15 zombie classes share identical vtable methods (`start 0x420ab0`, `damage 0x4200c0`, `init 0x420ce0`, `update 0x420f70`, `setAction 0x4cc670`, `exec 0x41ea80`, `think 0x41db20`), shared animation (`motion\em\em10\em10`), shared effects (`effect\epv\em\em10`), shared sound bank (`SE[19]` → `nativePC/arc/sound/se/enemy/em10.arc`), and share the same 20-slot `sEnemy` pool table (`sEnemy+0x4b0`). Only the model/textures and DTI differ.

| ID | Class | Name | Asset arc (`nativePC/arc/...`) | SE arc | Boss / scripted | Model AABB (W×H×D cm) | Normal (LH) | Notes |
|----|-------|------|--------------------------------|--------|-----------------|------------------------|-------------|-------|
| `0x10` | `uEnemy10` | Train Conductor Zombie (hat) | `game/em/em10/em10.arc` | `sound/se/enemy/em10.arc` | Regular | 177×188×39 | 2 in 2 rooms (5 in 3) | Train (`tr06`, `tr07`). |
| `0x11` | `uEnemy11` | Train Conductor Zombie (no hat) | `game/em/em11/em11.arc` | `sound/se/enemy/em10.arc` | Regular | 173×183×37 | 4 in 4 rooms (7 in 3) | Train + `sh01` (`tr02`, `tr08`, `tr0f`, `sh01`). |
| `0x12` | `uEnemy12` | Tactical Vest Zombie (1 strap) | `game/em/em12/em12.arc` | `sound/se/enemy/em10.arc` | Regular | 176×182×42 | 6 in 5 rooms (12 in 4) | `tr01`, `sh01`, `sh14`, `sh1b`, `sh1c`. |
| `0x14` | `uEnemy14` | Edward Dewey (Zombie) | `game/em/em14/em14.arc` | `sound/se/enemy/em10.arc` | **Scripted** (Normal `tr07`) | 177×183×44 | 1 in 1 room (1 in 1) | Unique S.T.A.R.S. Bravo zombie in `tr07` (`GetEnemyFlag(0x1f)` / `EnemyDeath(0)`). Reused as a normal zombie in Leech Hunter (`dm07`), so the class itself has no room lock. |
| `0x15` | `uEnemy15` | Skinny / Test-Subject Zombie | `game/em/em15/em15.arc` | `sound/se/enemy/em10.arc` | Regular | 175×182×35 | 16 in 6 rooms (0) | Factory & Treatment Plant (`bt02`, `pl03`, `pl05`, `pl0a`, `pl0b`, `pl15`). |
| `0x16` | `uEnemy16` | Tactical Vest Zombie (2 straps) | `game/em/em16/em16.arc` | `sound/se/enemy/em10.arc` | Regular | 176×182×42 | 13 in 11 rooms (15 in 6) | `tr01`, `sh01/03/08/0c/14/19/1b/1c`, `ch08/0d`. |
| `0x17` | `uEnemy17` | Ripped-Sleeve / Holster Zombie | `game/em/em17/em17.arc` | `sound/se/enemy/em10.arc` | Regular | 176×183×42 | 11 in 9 rooms (3 in 1) | `sh03/08/0c/10/14/19/1b`, `ch09/0c`. |
| `0x19` | `uEnemy19` | Jacket Zombie A | `game/em/em19/em19.arc` | `sound/se/enemy/em10.arc` | Regular | 177×184×45 | 9 in 5 rooms (5 in 2) | `sh1c`, `ch00/06/07/08`. |
| `0x1a` | `uEnemy1a` | Jacket Zombie B | `game/em/em1a/em1a.arc` | `sound/se/enemy/em10.arc` | Regular | 177×184×44 | 4 in 4 rooms (0) | `ch00/06/07/09`. |
| `0x50` | `uEnemy50` | Train Passenger Zombie (suit) | `game/em/em50/em50.arc` | `sound/se/enemy/em10.arc` | Regular | 174×183×39 | 11 in 4 rooms (12 in 5) | `tr06/07/0f`, `sh1e`. |
| `0x51` | `uEnemy51` | Train Passenger Zombie (vest) | `game/em/em51/em51.arc` | `sound/se/enemy/em10.arc` | Regular | 174×184×38 | 11 in 4 rooms (11 in 5) | `tr06/07/0e`, `sh1e`. |
| `0x5a` | `uEnemy5a` | Maintenance Worker Zombie (green) | `game/em/em5a/em5a.arc` | `sound/se/enemy/em10.arc` | Regular | 176×183×37 | 9 in 7 rooms (0) | `bt01`, `pl01/02/03/04/06/10`. |
| `0x5b` | `uEnemy5b` | Maintenance Worker Zombie (hardhat) | `game/em/em5b/em5b.arc` | `sound/se/enemy/em10.arc` | Regular | 175×187×40 | 8 in 6 rooms (0) | `bt01`, `pl01/04/05/06/10`. |
| `0x6a` | `uEnemy6a` | Researcher Zombie (mustache) | `game/em/em6a/em6a.arc` | `sound/se/enemy/em10.arc` | Regular | 177×183×40 | 8 in 7 rooms (2 in 1) | `sh05/0d/10/11`, `dm01/04/06`. |
| `0x6b` | `uEnemy6b` | Researcher Zombie (bald) | `game/em/em6b/em6b.arc` | `sound/se/enemy/em10.arc` | Regular | 177×184×39 | 6 in 6 rooms (2 in 1) | `sh05/0d/11`, `dm01/04/06`. |

### Regular enemies — Creatures (10 IDs)

| ID | Class | Name | Asset arc (`nativePC/arc/...`) | SE arc | Boss / scripted | Model AABB (W×H×D cm) | Normal (LH) | Notes |
|----|-------|------|--------------------------------|--------|-----------------|------------------------|-------------|-------|
| `0x2a` | `uEnemy2a` | Cerberus (Zombie Dog) | `game/em/em2a/em2a.arc` | `sound/se/enemy/em2a.arc` (+`em2ab.arc`) | Regular (`tr09` BGM script) | 25×108×105 | 4 in 2 rooms (0) | Very narrow footprint; fits train cars (`tr02`, `tr09`). `tr09.bes2` checks `EnemyDeathTypeAll(0x2a, 0)` to stop combat BGM. Uses `sEnemy+0x5f0` pool (20 slots). |
| `0x2b` | `uEnemy2b` | Crow | `game/em/em2b/em2b.arc` | `sound/se/enemy/em2b.arc` (+`em2bb.arc`) | Regular (`sh13` BGM script) | 146×37×77 | 9 in 2 rooms (4 in 1) | Perched at elevated `Y=135..785` (`sh09`, `sh13`) with pose bytes `0x01`/`0x03`/`0x06`. `sh13.bes2` checks `EnemyDeathTypeAll(0x2b, 0)` to stop BGM. Uses `sEnemy+0x870` pool (20 slots). |
| `0x2c` | `uEnemy2c` | Plague Crawler | `game/em/em2c/em2c.arc` | `sound/se/enemy/em2c.arc` | Regular (`dm08` script) | 282×60×208 | 16 in 7 rooms (9 in 3) | Wide 2.8m × 2.1m low-profile footprint (`sh0e/15/1d`, `dm02/08`, `pl10/14`). `dm08.bes2` checks `EnemyDeathTypeAll(0x2c/0x2d/0x2e, 0)`. Uses `sEnemy+0x9b0` pool (20 slots). |
| `0x2f` | `uEnemy2f` | Hunter (Alpha) | `game/em/em2f/em2f.arc` | `sound/se/enemy/em2f.arc` | Regular | 263×165×58 | 14 in 9 rooms (23 in 7) | Fast leaping humanoid (`sh08/11/1c`, `dm0a`, `ch0a`, `bt01/03`, `pl06/0f`). Leech Hunter freely places Hunters in `sh18`, `sh1e`, `dm02`, `dm04`. Works even in `pl06` (`mEnemyPassPoint=0`). |
| `0x30` | `uEnemy30` | Lurker (Giant Frog) | `game/em/em30/em30.arc` | `sound/se/enemy/em30.arc` | Semi-scripted / terrain-bound | 346×62×366 | 4 in 4 rooms (0) | Huge 3.5m × 3.7m footprint. Only appears in Treatment Plant water rooms (`pl0a`, `pl0c`, `pl0f`, `pl16`) with `loc2` flags `0xaa` / `0xc1..0xc4`; instant-kill swallow attack. Uses `sEnemy+0xc30` pool (20 slots). |
| `0x34` | `uEnemy34` | Giant Spider | `game/em/em34/em34.arc` | `sound/se/enemy/em34.arc` | Regular | 253×65×222 | 5 in 2 rooms (8 in 2) | Wide 2.5m × 2.2m footprint (`dm00`, `dm09`). Vanilla spawns use wall/ceiling pose bytes (`b5=0x10` ceiling at `Y=295..300`, `b5=0x20` wall at `Y=149..180`). Uses `sEnemy+0xaf0` pool (20 slots). |
| `0x35` | `uEnemy35` | Small Bat | `game/em/em35/em35.arc` | `sound/se/enemy/em3c.arc` (`SE[18]`) | Regular / boss add | 99×22×32 | 5 in 1 room (0) | Flying (`ch00`, `Y=228..532`, flag `0x99/0xee`); also summoned by Infected Bat (`0x3c`) in `ch01`. Empty `exec`/`think` (`0x9e2ac0`); shares Bat SE bank with `0x3c`. |
| `0x39` | `uEnemy39` | Eliminator (Monkey) | `game/em/em39/em39.arc` | `sound/se/enemy/em39.arc` | Regular | 154×113×39 | 17 in 8 rooms (4 in 2) | Compact, agile primate (`sh08/0c/11/1c`, `dm02/03/04/0b`). Fits small rooms (vanilla `dm03` is `470×590 cm`). |
| `0x40` | `uEnemy40` | Leech | `game/em/em40/em40.arc` | `sound/se/enemy/em40.arc` | Regular (swarm) | 10×7×25 | 135 in 7 rooms (0) | Inherits `uLeechBase`. Always placed in swarms of 15 (`tr0c`, `sh04`, `sh16`, `sh17`, `ch05`) or 30 (`pl09`, `pl0e`). Tiny floor crawler. |
| `0x43` | `uEnemy43` | Mimicry Marcus (Leech Zombie) | `game/em/em43/em43.arc` | `sound/se/enemy/em44.arc` (`SE[27]`) | **Mini-boss / semi-scripted** | 172×179×34 | 10 in 10 rooms (5 in 5) | Uses `motion\em\em44\em44` and `SE[27]`. Spawns companion units (`0x44`, `0x45`, `0x41`). Always 1 per room (`tr0f`, `sh04/05/16/17/1b`, `ch03/04/0b`, `pl04`). Five rooms (`sh05/16/17/1b`, `ch0b`) check `EnemyDeathTypeAll(0x43, 0)` for BGM/state. Partner targeting ignores partners >`200.0` vertical units away (`0x4b15f0`). |

### Bosses (7 IDs — keep vanilla per [Plan](Plan.md))

| ID | Class | Name | Asset arc (`nativePC/arc/...`) | SE arc | Boss / scripted | Model AABB (W×H×D cm) | Normal room | Notes |
|----|-------|------|--------------------------------|--------|-----------------|------------------------|-------------|-------|
| `0x31` | `uEnemy31` | Stinger (Giant Scorpion) | `game/em/em31/em31.arc` | `sound/se/enemy/em31.arc` | **Boss** | 259×226×393 | `tr0b` (1) | Train upper car (`tr0b` is `1715×365×534 cm`). `tr0b.bes2` gates doors & cutscene on `EnemyDeath(0)` and `SetActFlag(0x0e, 1)`. Uses `sEnemy+0x730` pool. |
| `0x37` | `uEnemy37` | Proto-Tyrant (T-001, 1st) | `game/em/em37/em37.arc` | `sound/se/enemy/em37.arc` | **Boss** | 393×258×60 | `bt02` (1) | Factory lift (`bt02`). `bt02.bes2` drives intro/outro cutscenes (`Demo_Start 0x66/0x67`) and `SetActFlag(0x72, 1)`. |
| `0x38` | `uEnemy38` | Proto-Tyrant (T-001, 2nd) | `game/em/em38/em38.arc` | `sound/se/enemy/em37.arc` (`SE[24]`) | **Boss** | 393×258×60 | `pl13` (1) | Treatment Plant (`pl13`). Identical vtable methods to `uEnemy37`; shares `motion\em\em37\em37`, `effect\epv\em\em37`, and `SE[24]` (`em37`); adds damaged skin texture `em38_skin_BM`. `pl13.bes2` checks `GetEnemyFlag(0x74)` and `SetActFlag(0x74, 1)`. |
| `0x3a` | `uEnemy3a` | Centurion (Giant Centipede) | `game/em/em3a/em3a.arc` | `sound/se/enemy/em3a.arc` (+`em3a_2.arc`) | **Boss** | 275×87×1347 | `sh1d` (1) | 13.5 m long! Arena `sh1d` (`2785×1145×3385 cm`, `Y=650` platform). Always targets Billy (`0x488d60`); bundles `motion\em\em3a\em3b` for captive Rebecca (`0x3b`). `sh1d.bes2` triggers `Demo_Start 0x33/0x34` and `SetEnemyFlag(0x6f, 1)`. |
| `0x3c` | `uEnemy3c` | Infected Bat (Giant Bat) | `game/em/em3c/em3c.arc` | `sound/se/enemy/em3c.arc` | **Boss** | 762×270×132 | `ch01` (1) | 7.6 m wingspan! Church nave (`ch01`, `1190×990×1655 cm`). Always targets Rebecca if present (`0x490df0`); summons `0x35` Small Bats. `ch01.bes2` gates progression on `EnemyDeathTypeAll(0x3c, 0)` and `SetEnemyFlag(0x53, 1)`. |
| `0x46` | `uEnemy46` | Queen Leech (Form 1) | `game/em/em46/em4600.arc` | `sound/se/enemy/em46.arc` | **Boss** | 317×246×55 (`em4600`) | `pl17` (1) | Non-standard arc path (`em\em%02x\em%02x00`). Bundles 6 models + 6 motion sets (`em4600` body + `em4601..em4605` tentacles). `pl17.bes2` gates progression on `EnemyDeathTypeAll(0x46, 0)` and plays `Demo_Start(0x7a)`. |
| `0x47` | `uEnemy47` | Queen Leech (Form 2) | `game/em/em47/em4700.arc` | `sound/se/enemy/em47.arc` | **Boss** | 672×223×704 (`em4700`) | `pl18` (1) | Non-standard arc path (`em\em%02x\em%02x00`). Huge 6.7m × 7.0m final boss; bundles `em4700` + `em4702`/`em4703` models and `em4700..03` motions. `pl18.bes2` runs the shutter/sunlight sequence (`Demo_Start 0x7c/0x82`). |

### Internal / sub-unit enemy classes (6 IDs — never place in `loctbl`)

| ID | Class | Role | Asset arc (`nativePC/arc/...`) | SE arc | Notes |
|----|-------|------|--------------------------------|--------|-------|
| `0x3b` | `uEnemy3bRebecca` | Captive Rebecca (Centurion fight) | Dynamic: Rebecca's active outfit (`game/em/em%02x/em%02x.arc`) via `cCharaResource3aRebecca` | — | Used only during `sh1d` Centurion (`0x3a`) fight; animation `motion\em\em3a\em3b` is bundled in `em3a.arc`. No `setAction` at vtable slot 63 (`0x48ac80`); no-op damage (`0x528ef0`). |
| `0x3e` | `uEnemy3e` | Centurion sub-class / motion helper | `game/em/em3e/em3e.arc` | — | Identical vtable methods to `uEnemy3a` except `getDTI`. `em3e.arc` contains **only** `motion\em\em3a\em3b` (214,232 bytes, byte-identical to `em3a.arc`, no model or textures). Never in `loctbl` or SE map. |
| `0x41` | `uEnemy41` | Leech (Mimicry Marcus spawn) | `game/em/em41/em41.arc` | `sound/se/enemy/em44.arc` (`SE[27]`) | Inherits `uLeechBase` (identical vtable methods to `uEnemy40`; `em41.mod` is byte-identical to `em40.mod`, separate `effect\epv\em\em41`). Mapped to `em44` SE bank at `.data 0x00db41e0`; spawned dynamically by `0x43`. |
| `0x42` | `uEnemy42` | Leech (secondary sub-unit) | `game/em/em42/em42.arc` | — | Inherits `uLeechBase` (identical vtable methods to `uEnemy40`; `em42.mod` is same dimensions `10×7×25 cm`, shares `motion\em\em40\em40`, no `epv` inside `em42.arc` despite `.rdata 0x00cc2238` string `effect\epv\em\em42`). Not in `loctbl` or SE map. |
| `0x44` | `uEnemy44` | Mimicry Marcus companion body | `game/em/em44/em44.arc` | `sound/se/enemy/em44.arc` (`SE[27]`) | Companion/disguise/morph model (`184×179×36 cm`, textures `em44_body/dmage/face/leg`, `BH_leech_FS_BM`, `motion\em\em44\em44`, no `epv`). Empty `update` (`0x9e2ac0`) and base no-op `damage` (`0x528ef0`); driven by `uEnemy43`. |
| `0x45` | `uEnemy45` | Leech cluster / pile | `game/em/em45/em45.arc` | — | Small leech mass (`42×22×44 cm`, uses `em40_body` texture, no `lmt`/`epv`). Base no-op `damage` (`0x528ef0`), empty `exec`/`think` (`0x9e2ac0`), custom `update` (`0x4b24f0`). Spawned by Mimicry Marcus (`0x43`) / leech effects. |

---

## Unused / legacy enemy IDs referenced in game data

These IDs have **no `uEnemy*` class** and **no `.arc`** under `nativePC/arc/game/em/` in the Jan 28 2025 build — do **not** emit them into `loctbl`:

| ID | Where referenced | Notes |
|----|------------------|-------|
| `0x13`, `0x65` | `.data 0x00db4138`, `0x00db4228` (SE map → `SE[19]` `em10`) | Unused zombie slots. |
| `0x2d`, `0x2e` | `dm08.bes2` (`EnemyDeathTypeAll(0x2d/0x2e, 0)`), `ingame.arc` → `weapon\wesker_attack` (`[Em2D]`, `[Em2E]`) | Cut Plague Crawler / insect variants. |
| `0x32` | `weapon\wesker_attack` (`[Em32]`) | Cut enemy slot between Stinger (`0x31`) and Giant Spider (`0x34`). |
| `0x3d` | `weapon\wesker_attack` (`[Em3D]`) | Cut enemy slot after Infected Bat (`0x3c`). |

---

## Non-enemy `emXX` archives (`nativePC/arc/game/em/`)

The `game/em/` directory also stores playable character, outfit, head, and hand models (21 folders, 24 `.arc` files). None of these are `uEnemy*` classes:

| Folder(s) | Purpose |
|-----------|---------|
| `em02` (`em02.arc`, `em02_common.arc`), `em08`, `em0b`, `em0c` | Rebecca Chambers (default S.T.A.R.S. 2002 body + common motions, cutscene head `em08`, left/right hands `em0b`/`em0c`). |
| `em05` (`em05.arc`, `em05_common.arc`), `em09`, `em0e`, `em0f` | Billy Coen (default Prisoner body + common motions, cutscene head `em09`, left/right hands `em0e`/`em0f`). |
| `em7d`, `em81`, `em83`, `em84`, `em91`, `em92`, `em77`, `em78` | Rebecca outfits/parts: Western (`em7d`), Leather (`em81` + hands `em83`/`em84`), Team Wesker (`em91` + head `em92` + hands `em77`/`em78`). |
| `em95` | Billy outfit: Jacket (`em95`). |
| `ema5` (`ema5.arc`, `ema5_common.arc`), `ema6`, `ema7`, `ema8` | Wesker Mode playable Albert Wesker (body + `ema5WkA` motions/effects, head `ema6`, hands `ema7`/`ema8`). |

Non-enemy unit kinds also appearing in `loctbl.arc` / `locfix00..03`: `0x02` (Rebecca spawn), `0x05` (Billy spawn), `0x70` (fixed room props/typewriters in `locfix`), `0x71` (floor items), `0x78` (18 markers at script-given item pickups, never spawned; see [Item Placement Format](Item-Placement-Format.md)).

---

## Per-room compatibility constraints

### 1. Asset and sound loading (good news for randomization)

* **Zero enemy assets are baked into room arcs**: scanning all `nativePC/arc/room/*/*.arc` files finds `0` enemy models, motions, or effects.
* **Enemy models/motions/effects load dynamically per type ID**: each `cCharaResourceEnemyXX` requests its self-contained archive (`arc\game\em\em%02x\em%02x` or `em\em%02x\em%02x00` for `0x46`/`0x47`) through `sGameChara` (`0xDCC0D0`, `requestSet 0x5203d0`) when the room loads its `loctbl` entries.
* **Enemy sound banks load dynamically per type ID**: `.bscn`'s `mSeTable` holds room/ambient/door sound entries, **not** enemy SE banks. Instead, `re0hd.exe` resolves each enemy's SE bank through the global table at `.data 0x00db4120` → `.data 0x00db5168` (`sound\se\enemy\...`) / `.data 0x00db5658` (`arc\sound\se\enemy\...`).
* **Proof from vanilla data**: Leech Hunter (`arrange\loctbl0300`) reuses the exact same Training Facility rooms (`sh01..sh1e`, `dm00..dm0b`) without modifying any room `.arc` or `.bscn`, yet spawns completely different enemy types there — e.g., Hunters (`0x2f`) in `sh18`, `sh1e`, `dm02`, `dm04`, Zombies in `sh0e`, `sh0f`, `dm05`, and Edward Dewey (`0x14`) in `dm07`.

### 2. Engine pool, unit, and memory limits

* **`sEnemy` (`0xDCDC78`) per-family pools**: `sEnemy+0x4b0` contains **7 fixed tables of 20 weak handles** (140 total slots; `sEnemy` ctor `0x416560`):
  * `+0x4b0` (`0x416c40`): Zombie family (`0x10..0x1a, 0x50, 0x51, 0x5a, 0x5b, 0x6a, 0x6b`) — max **20** simultaneous zombies.
  * `+0x5f0` (`0x416a00`): Cerberus (`0x2a`) — max **20**.
  * `+0x730` (`0x416b20`): Stinger (`0x31`) — max **20**.
  * `+0x870` (`0x4168e0`): Crow (`0x2b`) — max **20**.
  * `+0x9b0` (`0x416970`): Plague Crawler (`0x2c`) — max **20**.
  * `+0xaf0` (`0x416bb0`): Giant Spider (`0x34`) — max **20**.
  * `+0xc30` (`0x416a90`): Lurker (`0x30`) — max **20**.
* **`sGameChara` (`0xDCC0D0`) unit & resource slots**: `UnitObject` (`0x51fed0`) walks **90** unit entries; the global unit spawn registry at `[0xDCC010]` holds **1,000** `0x5c`-byte spawn records across the campaign.
* **Distinct enemy arcs per room (32-bit x86 RAM/VRAM budget)**: individual enemy `.arc` files are 2.3–17.9 MB compressed (bosses up to 31 MB). Vanilla Normal peaks at **5 distinct enemy IDs / 3 distinct families** in one room (`sh1c`: `0x12, 0x16, 0x19, 0x2f, 0x39`), and **30 enemies** total only for tiny Leeches (`pl09`, `pl0e`). Keep randomized rooms within ~1–3 enemy families and never replace a 15–30 Leech swarm 1-for-1 with full-size creatures (e.g., 30 zombies would overflow the 20-slot zombie pool!).

### 3. Physical size, corridors, ceilings, and collision (`*e.sbc`)

Every playable room (all 76 Normal enemy rooms) has both player (`<room>a.sbc`) and enemy (`<room>e.sbc`) collision meshes inside `nativePC/arc/scene/<room>.arc` (only demo rooms `d*` and `ch20` lack `*e.sbc`). Comparing enemy `MOD` AABBs against room `*e.sbc` AABBs reveals tight geometry constraints:

* **Narrowest Normal enemy rooms (`min(W, D)` of `*e.sbc`)**:
  * `sh17`: `220 × 860 cm` (`0x40`, `0x43`) — narrower than Plague Crawler (`282 cm`), Hunter (`263 cm`), Giant Spider (`253 cm`), and Lurker (`346 cm`).
  * `ch0c`: `340 × 865 cm` (`0x17`) — tight for wide crawlers/spiders/lurkers.
  * Train cars `tr08` (`455×920`), `tr09` (`465×820`), `tr0b` (`534×1715`), `tr07` (`540×1555`), `tr0f` (`560×1440`), and narrow corridors `dm03` (`470×590`), `sh16` (`485×875`), `pl0e` (`562×1400`), `dm0b` (`585×685`), `sh0c` (`605×1260`). Note that `tr*` train car interiors have even narrower walkable aisles between seats/compartments than their outer `*e.sbc` box!
* **Lowest-ceiling Normal enemy rooms (`Ymax` / height of `*e.sbc`)**:
  * `tr07` (`245 cm`), `tr09` (`245 cm`), `dm06` (`250 cm`), `tr0b` (`250 cm`), `tr02` (`270 cm`), `ch0c` (`270 cm`), `sh04` (`285 cm`), `ch09` (`285 cm`).
  * Tall bosses (`0x37`/`0x38` Proto-Tyrant `258 cm`, `0x3c` Infected Bat `270 cm`, `0x46` Queen Leech 1 `246 cm`) and high-flying spawns (`0x2b` Crow `Y=135..785`, `0x35` Small Bat `Y=228..532`) will clip or fail in low-ceiling rooms.
* **Wide ground creatures**:
  * **Plague Crawler (`0x2c`, `282×60×208 cm`)** and **Giant Spider (`0x34`, `253×65×222 cm`)** can jam in narrow train car aisles (`tr01..tr0f`), `sh17`, and `ch0c`.
  * **Lurker (`0x30`, `346×62×366 cm`)** is too large for most rooms and is tied to water basins (`pl0a`, `pl0c`, `pl0f`, `pl16`).
* **Doors**: RE0 enemies never open doors or follow players across room transitions, so door width is not an AI traversal constraint; however, spawning large or aggressive enemies (`0x2f` Hunter, `0x39` Eliminator, `0x43` Mimicry Marcus) directly on top of a room entry (`mEntry` in `.bscn`) can cause unavoidable damage on room load.

### 4. AI, navigation (`mEnemyPassPoint`), elevation, and spawn pose bytes

* **`mEnemyPassPoint` in `scene/<room>.bscn`**: present in 105 / 220 rooms (63 / 76 Normal enemy rooms). **13 Normal enemy rooms have 0 pass points** (`ch01`, `ch05`, `ch0c`, `dm08`, `pl06` [Hunters + Zombies], `pl09`, `pl0e`, `pl16` [Lurker], `pl18`, `sh10`, `sh17` [Mimicry Marcus + Leeches], `tr0b`, `tr0e`). Ground enemies do **not** require `mEnemyPassPoint` to spawn or chase in open/convex rooms, though rooms with walls/corners use ground waypoints (`Y=0`), and `sh09` uses elevated waypoints (`Y=160..950`) for Crows (`0x2b`).
* **Type-specific spawn pose / parameter byte (`loc2` entry offset `+0x05`)**:
  * Each 32-byte `loc2` entry carries enemy-specific pose/state bits at `+0x05` (and `+0x06`), which must be reset or mapped appropriately when swapping across families!
  * **Zombies (`0x10..0x1a, 0x50..0x6b`)**: use values like `0x00/0x01/0x0b` or `0x80..0x8f` (standing, lying/playing dead, eating, train-specific idle). Resetting to a valid standing state when changing family avoids invalid animation indices.
  * **Cerberus (`0x2a`)**: uses `0x04/0x07/0x08` (window jump / crouched ambush on train).
  * **Giant Spider (`0x34`)**: vanilla spawns use `0x10` (ceiling, `Y=295..300`) and `0x20` (wall, `Y=149..180`). Swapping a ground enemy into a Spider requires clearing ceiling/wall pose bytes (and verifying ground-idle works in-game); swapping a Spider into a ground enemy requires dropping `Y` to floor height (`Y=0` or room floor `Y`) so the replacement doesn't spawn mid-air!
  * **Crow (`0x2b`) & Small Bat (`0x35`)**: vanilla spawns sit at `Y=135..785` (Crow) and `Y=228..532` (Small Bat). Swapping them into ground enemies requires floor `Y`, and swapping ground enemies into Crows/Bats may require elevated `Y` / ceiling clearance (`Ymax >= 300`).
  * **Lurker (`0x30`)**: appears exclusively in 4 Treatment Plant rooms (`pl0a`, `pl0c`, `pl0f`, `pl16`) with water surfaces and `loc2` bytes `b2=0xaa` (in `pl0a/0c/0f`), `b3=0xc1..0xc4`. Keep Lurkers out of non-water rooms until verified in-game.
  * **Mimicry Marcus (`0x43`)**: dynamically spawns `uEnemy44`, `uEnemy45`, and `uEnemy41` leeches; always 1 per room in both Normal and Leech Hunter. Its partner-target selector (`0x4b15f0`) ignores the partner if `|ΔY| > 200.0`. Avoid placing more than 1 per room or placing in multi-tier rooms without testing.

### 5. Room script (`.bes2`) dependencies

Room scripts (`nativePC/event/<room>.bes2` / `arc/scene/<room>.arc`) interact with enemies via `SetEnemyFlag` (314 calls), `GetEnemyFlag` (10), `SetActFlag` (48), `ActFlagCheck` (6), `EnemyDeath` (4), and `EnemyDeathTypeAll` (12).

**Critical constraint — `EnemyDeathTypeAll(enemyTypeId, 0)` hardcodes the enemy type ID!** Changing the enemy type in these rooms without updating the script or keeping the enemy type breaks the check (usually BGM stop, or story progression in boss rooms):

| Room `.bes2` | Opcode & args | Vanilla enemy | Script effect / risk |
|--------------|---------------|---------------|----------------------|
| `tr02.bes2` | `EnemyDeath(2)` | `0x11` / `0x2a` | Stops combat BGM (`SetBGMFlag(0x13, 0)`) when spawn index 2 dies (type-agnostic). |
| `tr07.bes2` | `EnemyDeath(0)`, `GetEnemyFlag(0x1f)`, `SetActFlag(0x1f, 1)` | `0x14` Edward Dewey | Edward encounter script in train dining car (`tr07`); also initializes numerous campaign `SetEnemyFlag`s. Keep `0x14` (or test carefully). |
| `tr09.bes2` | `EnemyDeathTypeAll(0x2a, 0)` | `0x2a` Cerberus (×2) | Stops combat BGM (`SetBGMFlag(0x11, 0)`, `BGMStop(7)`). Changing `0x2a` breaks BGM stop unless patched. |
| `tr0b.bes2` | `EnemyDeath(0)` (×2) | `0x31` Stinger | **Boss progression**: unlocks both doors (`0x010c`, `0x0149`) and clears boss BGM. Keep vanilla. |
| `sh05.bes2` | `EnemyDeathTypeAll(0x43, 0)` | `0x43` Mimicry Marcus | Controls Mimicry Marcus BGM (`SetBGMFlag(0x2f, 1)`). |
| `sh13.bes2` | `EnemyDeathTypeAll(0x2b, 0)` | `0x2b` Crow (×4) | Stops combat BGM (`SetBGMFlag(0x14, 0)`). |
| `sh16.bes2` | `EnemyDeathTypeAll(0x43, 0)` | `0x43` Mimicry Marcus | Controls Mimicry Marcus BGM/state (`ActFlag 0x7b`). |
| `sh17.bes2` | `EnemyDeathTypeAll(0x43, 0)` | `0x43` Mimicry Marcus | Controls Mimicry Marcus BGM/state (`ActFlag 0x7d`). |
| `sh1b.bes2` | `EnemyDeathTypeAll(0x43, 0)` | `0x43` Mimicry Marcus | Controls Mimicry Marcus BGM/state (`ActFlag 0x7c`). |
| `sh1d.bes2` | `SetEnemyFlag(0x6f, 1)`, `Demo_Start(0x33/0x34)` | `0x3a` Centurion | **Boss progression** (Rebecca rescue). Keep vanilla. |
| `dm08.bes2` | `EnemyDeathTypeAll(0x2c/0x2d/0x2e, 0)` | `0x2c` Plague Crawler (×3) | Checks all three crawler IDs (`0x2c..0x2e`) to call subroutine `0x1d5` (room event/BGM). |
| `ch01.bes2` | `EnemyDeathTypeAll(0x3c, 0)` | `0x3c` Infected Bat | **Boss progression**: unlocks church exit / triggers `Demo_Start(0x5c)`. Keep vanilla. |
| `ch0b.bes2` | `EnemyDeathTypeAll(0x43, 0)` | `0x43` Mimicry Marcus | Controls Mimicry Marcus BGM (`SetBGMFlag(0x33, 1)`). |
| `bt02.bes2` | `SetActFlag(0x72, 1)`, `Demo_Start(0x66/0x67)` | `0x37` Proto-Tyrant 1 | **Boss progression**. Keep vanilla. |
| `pl13.bes2` | `GetEnemyFlag(0x74)`, `SetActFlag(0x74, 1)` | `0x38` Proto-Tyrant 2 | **Boss progression**. Keep vanilla. |
| `pl17.bes2` | `EnemyDeathTypeAll(0x46, 0)` | `0x46` Queen Leech 1 | **Boss progression**: triggers `Demo_Start(0x7a)` & exit. Keep vanilla. |
| `pl18.bes2` | `Demo_Start(0x7c/0x82)` | `0x47` Queen Leech 2 | **Final boss** shutter/sunlight script. Keep vanilla. |

### 6. Recommended randomizer pools (for M4)

| Tier | Enemy IDs | Per-room rules |
|------|-----------|----------------|
| **Safe universal pool** | All 15 Zombies (`0x10..0x1a`, `0x50`, `0x51`, `0x5a`, `0x5b`, `0x6a`, `0x6b`) | 100% interchangeable in any ground enemy slot (identical AI/size/SE). Keep `tr07`'s `0x14` Edward untouched unless `tr07.bes2` is verified safe. |
| **Standard creature pool** | Cerberus (`0x2a`), Eliminator (`0x39`), Hunter (`0x2f`), Plague Crawler (`0x2c`) | Reset family-specific `loc2` pose byte (`+0x05`). `0x2a` and `0x39` fit almost anywhere (including train cars). Keep `0x2c` (282 cm wide) and `0x2f` (263 cm wide) out of ultra-narrow corridors (`sh17`, `ch0c`, cramped train cars) and keep ≤ 2–3 distinct families per room. |
| **Special-handling pool** | Mimicry Marcus (`0x43`), Giant Spider (`0x34`), Crow (`0x2b`), Small Bat (`0x35`), Leech (`0x40`), Lurker (`0x30`; in game a second Lurker in a water room breaks both, #80) | `0x43`: max 1/room, watch `EnemyDeathTypeAll(0x43)` rooms. `0x34`/`0x2b`/`0x35`: normalize elevation `Y` and wall/ceiling/perch pose bytes when swapping with ground enemies. `0x40`: treat 15/30-leech swarms as a group (never turn 30 leeches into 30 large enemies). `0x30`: restrict to water rooms (`pl0a/0c/0f/16`) unless ground spawning is verified in-game. |
| **Excluded (keep vanilla)** | Bosses (`0x31`, `0x37`, `0x38`, `0x3a`, `0x3c`, `0x46`, `0x47`) and internal sub-units (`0x3b`, `0x3e`, `0x41`, `0x42`, `0x44`, `0x45`) | Tied to arenas, cutscenes, multi-part models, fixed character targeting, and progression scripts. |

---

## `re0hd.exe` addresses and data structures (Jan 28 2025)

### Core globals and functions

| Address | Symbol / purpose |
|---------|------------------|
| `0x00DCDC78` | `sEnemy*` singleton (7 × 20-slot enemy pool tables at `+0x4b0..+0xc30`, 16 bytes/entry `{vtable, next, prev, uEnemy*}`) |
| `0x00DCC0D0` | `sGameChara*` singleton (unit resource sets + 90-entry unit list walked by `UnitObject` `0x51fed0`; `requestSet` `0x5203d0`) |
| `0x00DCC010` | Unit spawn registry (1,000 × `0x5c`-byte spawn records; `EnemyCreate` `0x410bb0`) |
| `0x00CD57D8` | `.bes2` opcode table (312 × 12-byte rows `{handler, sigPtr, namePtr}`) |
| `0x00D98720` | Room index → script/base room code pointer table (175 entries, `0x00`..`0xae`) |
| `0x00DB4120` | Enemy ID → SE bank index table (36 × 8-byte `EnemySeMapEntry` pairs for `0x10..0x6b`) |
| `0x00DB5168` | Global SE bank path table (300 `const char*` entries; indices `11..29` are `sound\se\enemy\...`) |
| `0x00DB5658` | Global SE archive path table (parallel to `0x00DB5168`; indices `11..29` at `0x00DB5684..0x00DB56CC` are `arc\sound\se\enemy\...`) |

### Enemy ID → SE Bank map (`.data 0x00DB4120`)

```c
// Jan 28 2025 build, .data 0x00DB4120 (36 enemy entries: 0x00DB4120..0x00DB423F)
struct EnemySeMapEntry {
    int32_t enemyId;     // +0x00  e.g. 0x10..0x6b (also includes unused 0x13, 0x65)
    int32_t seBankIndex; // +0x04  index into sound path table at 0x00DB5168 / arc table at 0x00DB5658
};
```

Enemy SE bank indices (`0x00DB5168` / `0x00DB5658`): `11`=`em2a`, `12`=`em2ab`, `13`=`em2b`, `14`=`em2bb`, `15`=`em2c`, `16`=`em2f`, `17`=`em3a`, `18`=`em3c`, `19`=`em10`, `20`=`em10b`, `21`=`em30`, `22`=`em31`, `23`=`em34`, `24`=`em37`, `25`=`em39`, `26`=`em40`, `27`=`em44`, `28`=`em46`, `29`=`em47`.

### `uEnemy*` vtable table (`.rdata`, Jan 28 2025)

| ID | Class | vtable | `getDTI` (slot 4) | `start` (slot 32) | `damage` (slot 35) | `update` (slot 41) | `setAction` (slot 63) |
|----|-------|--------|-------------------|-------------------|--------------------|--------------------|-----------------------|
| `0x10` | `uEnemy10` | `0x00cbdcd8` | `0x0041ed00` | `0x00420ab0` | `0x004200c0` | `0x00420f70` | `0x004cc670` |
| `0x11`–`0x1a` | `uEnemy11`..`1a` | `0x00cc4f28`..`0x00cc5970` (+`0x178` step) | `0x004d9f50`..`0x004d9fc0` | `0x00420ab0` | `0x004200c0` | `0x00420f70` | `0x004cc670` |
| `0x50`–`0x6b` | `uEnemy50`..`6b` | `0x00cc5dd8`..`0x00cc6530` (+`0x178` step) | `0x004d9ff0`..`0x004da040` | `0x00420ab0` | `0x004200c0` | `0x00420f70` | `0x004cc670` |
| `0x2a` | `uEnemy2a` | `0x00cc3fe8` | `0x004d6730` | `0x004d75c0` | `0x004d7120` | `0x004d7a90` | `0x004cc670` |
| `0x2b` | `uEnemy2b` | `0x00cbf0d0` | `0x00437b30` | `0x00438f10` | `0x00438b00` | `0x004392a0` | `0x004cc670` |
| `0x2c` | `uEnemy2c` | `0x00cbf5f8` | `0x00442530` | `0x00443340` | `0x00442a60` | `0x00443610` | `0x004cc670` |
| `0x2f` | `uEnemy2f` | `0x00cbf9a0` | `0x0044d1a0` | `0x0044d4f0` | `0x0044d240` | `0x0044d740` | `0x0044d820` |
| `0x30` | `uEnemy30` | `0x00cbfbc8` | `0x00451b00` | `0x004536f0` | `0x00453150` | `0x00453b70` | `0x004cc670` |
| `0x31` | `uEnemy31` | `0x00cbfe58` | `0x0045a510` | `0x0045b0a0` | `0x0045a910` | `0x0045b600` | `0x004cc670` |
| `0x34` | `uEnemy34` | `0x00cc01a8` | `0x0045e3f0` | `0x00460dc0` | `0x00460b10` | `0x00461400` | `0x004650f0` |
| `0x35` | `uEnemy35` | `0x00cc0458` | `0x0046c900` | `0x0046ce10` | `0x0046cc30` | `0x0046cff0` | `0x004cc670` |
| `0x37` / `0x38` | `uEnemy37` / `38` | `0x00cc08c0` / `0x00cc5ae8` | `0x00474400` / `0x004d9fd0` | `0x00475600` | `0x00475330` | `0x004757a0` | `0x004cc670` |
| `0x39` | `uEnemy39` | `0x00cc0cb0` | `0x00480450` | `0x004808a0` | `0x00480570` | `0x00480b10` | `0x00480c20` |
| `0x3a` / `0x3e` | `uEnemy3a` / `3e` | `0x00cc13d8` / `0x00cc5c60` | `0x004869e0` / `0x004d9fe0` | `0x00487a80` | `0x00487600` | `0x00487ce0` | `0x004cc670` |
| `0x3b` | `uEnemy3bRebecca` | `0x00cc1618` | `0x0048ac70` | `0x0048adf0` | `0x00528ef0` | `0x0048af40` | `0x0048ac80` |
| `0x3c` | `uEnemy3c` | `0x00cc18e8` | `0x00490cc0` | `0x00491480` | `0x00491070` | `0x00491780` | `0x004cc670` |
| `0x40`–`0x42` | `uEnemy40`..`42` | `0x00cc1ce8` / `0x00cc1e60` / `0x00cc1fd8` | `0x0049cd70`..`90` | `0x0049f490` | `0x0049f230` | `0x0049f780` | `0x004cc670` |
| `0x43` | `uEnemy43` | `0x00cc25d8` | `0x004a8a90` | `0x004b05b0` | `0x004af1f0` | `0x004b0c40` | `0x004b17f0` |
| `0x44` | `uEnemy44` | `0x00cc2b38` | `0x004b2250` | `0x004b22f0` | `0x00528ef0` | `0x009e2ac0` | `0x004cc670` |
| `0x45` | `uEnemy45` | `0x00cc2f70` | `0x004b2440` | `0x004b24e0` | `0x00528ef0` | `0x004b24f0` | `0x004cc670` |
| `0x46` | `uEnemy46` | `0x00cc3248` | `0x004bae50` | `0x004bb1e0` | `0x004baf40` | `0x004bb4e0` | `0x004bbc70` |
| `0x47` | `uEnemy47` | `0x00cc3710` | `0x004c11f0` | `0x004c1d60` | `0x004c17b0` | `0x004c21e0` | `0x004cc670` |

### On-disk enemy placement format overview (`nativePC/arc/arrange/loctbl.arc`)

Full enemy spawn format research is tracked in `#10`; summary of the `loc2` layout observed while building this table:

```c
// Files: arrange\loctbl0000 (Easy), loctbl0100 (Normal), loctbl0200 (Hard),
//        loctbl0300..0304 (Leech Hunter), loctbl0400 / loctbl0500 (small/test tables)
struct Loc2Header {
    char     magic[4];   // +0x00  "loc2"
    uint32_t version;    // +0x04  1
    uint32_t roomCount;  // +0x08  e.g. 104 in loctbl0100
};

struct Loc2RoomBlock {
    uint16_t roomIndex;  // +0x00  0x00..0xae (matches 0x00D98720 / Room IDs)
    uint16_t entryCount; // +0x02
    Loc2Entry entries[entryCount];
};

struct Loc2Entry {       // 32 bytes (0x20)
    uint8_t  kind;       // +0x00  enemy ID (0x10..0x6b), player (0x02/0x05), item (0x71), prop (0x70), script item marker (0x78)
    uint8_t  subtype;    // +0x01  item ID for 0x71/0x78; 0x00 for enemies
    uint8_t  flagA;      // +0x02  enemy enable flag / spawn group (matches SetEnemyFlag)
    uint8_t  flagB;      // +0x03  act/trigger flag (matches SetActFlag)
    uint8_t  flagC;      // +0x04  auxiliary flag / spawn ID (matches bosses/scripts)
    uint8_t  poseParam;  // +0x05  initial pose/state/variant (e.g. spider 0x10 ceiling / 0x20 wall, zombie 0x80..0x8f)
    uint16_t extraParam; // +0x06  auxiliary spawn parameter
    float    pos[3];     // +0x08  world XYZ (cm)
    float    rot[3];     // +0x14  Euler XYZ (radians)
};
```

---

## Cross-check against [References](References.md) & verification status

* **Cross-checked against** [Precyse/Tether `RE0_NOTES.md`](https://github.com/Precyse/Tether/blob/HEAD/docs/RE0_NOTES.md) (`enemy_policy.h`, `game.h`), Resident Evil Modding Boards **RE0HD ARC LIST**, [SpeedrunTooling/SRTPluginProviderRE0](https://github.com/SpeedrunTooling/SRTPluginProviderRE0), and direct inspection of the Jan 28 2025 `re0hd.exe` `.rdata`/`.data`, `loctbl.arc`, all 61 `game/em/` arcs, all 20 `sound/se/enemy/` arcs, all 220 `.bscn` scene files, all `room/` arcs, and all `.bes2` room scripts.
* **Corrections vs Tether `RE0_NOTES.md`**: Tether's "Boss targets" table marked three identities as `(unverified)` with swapped labels (`0x31` as Proto-Tyrant, `0x37/0x38` as Stinger, and `0x34` as Cerberus). Direct inspection of `loctbl0100` rooms, `.mod` AABBs, and `.mrl`/`.tex` names confirms **`0x2a` = Cerberus**, **`0x31` = Stinger** (`tr0b`), **`0x34` = Giant Spider** (`dm00`/`dm09`, `em34_fang`/`em34_leg`), and **`0x37`/`0x38` = Proto-Tyrant 1st/2nd** (`bt02`/`pl13`).
* **Verification status**: All IDs, arc paths, SE mappings, vtables, model/room dimensions, and script references are **statically verified** from the Jan 28 2025 game files. **Cross-family swaps were verified in game** for Cerberus, Hunter, Plague Crawler, Eliminator and Lurker in zombie (and some Cerberus/Hunter) slots: see [Enemy Spawn Format § Cross-family swaps verified in game](Enemy-Spawn-Format.md#cross-family-swaps-verified-in-game-60) ([#60](https://github.com/biorand/re0/issues/60)).

### Cross-family behaviour seen in game (#60)

* Models, motions and SE banks of a family a room never had load by themselves. No room crashed on load in three seeds (about 300 swapped records).
* Live HP at unit `+0x1030` always fell in the new family's tier-0 range. Handgun hits did 15 damage. Dead units stay at floor height.
* **Lurker (`0x30`)**: the AI goes to the room's water anchor, ignoring the record's position. A second Lurker in a water room lands on the vanilla one, and both are pushed out (in `pl0f` they rose without stopping). Do not place a Lurker where one already is; the randomizer places none ([#80](https://github.com/biorand/re0/issues/80)).
* **Hunter (`0x2F`) / Plague Crawler (`0x2C`)**: they chase, attack and die in zombie slots, including `dm06` (250 cm ceiling) and `ch07` (610 cm wide). A zombie spot next to furniture can trap them: the `pl05/0` Hunter spawns inside the billiard table ([#82](https://github.com/biorand/re0/issues/82)). Hunter decapitation and Plague Crawler grabs kill through the debug menu's invincibility.
* **Cerberus (`0x2A`) / Eliminator (`0x39`)**: work in every slot tried, including train cars and the former Cerberus records in `tr02` (state reset to 0).
* Two enemy SE families in one room: only one bank loads (see [Enemy Spawn Format § sound banks](Enemy-Spawn-Format.md#2-enemy-sound-banks-nativepcarcsoundseenemy--automatic-single-slot-caveat)).
* The randomizer now always mixes families. The `enemies/cross-family` switch was removed, and the `enemies/distribution/*` weights pick each room's family, with zombie as one of the families ([#100](https://github.com/biorand/re0/issues/100); see [Enemy Spawn Format § Randomizer default](Enemy-Spawn-Format.md#randomizer-default-families-always-mix-100)).
