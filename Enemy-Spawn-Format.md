# Enemy Spawn Format

All executable addresses, tables, and binary formats on this page apply to the Steam **Jan 28 2025** build of `re0hd.exe` (`MasterRelease Jan 28 2025 16:45:59`, image base `0x400000`, no ASLR; see [[Executable]]).

Related pages: [[Enemy IDs]], [[Item Placement Format]], [[Room IDs]], [[Room Script Format]], [[Game Data Layout]], [[ARC Format]].

---

## Verification status

### Statically verified

Verified from unpacked `.text` disassembly of the **Jan 28 2025** `re0hd.exe` binary alongside full parsing of `nativePC/arc/arrange/loctbl.arc` (all 14 `.loc2` files), all `nativePC/arc/game/em/` archives, `nativePC/arc/sound/se/enemy/`, `.bscn` scene schemas, and all 218 `.bes2` room scripts in `nativePC/arc/scene/*.arc`:

* **On-disk source**: Every room enemy spawn is stored in unified `rArrange` (`.loc2`, type hash `0x059BC928`) files inside **`nativePC/arc/arrange/loctbl.arc`**. Neither `.bscn` (`rSceneInfo`) nor `.bes2` (`rEventScript`) defines new spawn records; dynamic child spawns (Centurion's captive Rebecca `0x3b`, Infected Bat's Small Bats `0x35`, Mimicry Marcus's leech units `0x41`/`0x44`/`0x45`) are spawned directly in C++ via `sGameChara::create` (`0x51FA40`).
* **On-disk & runtime structs**: Exact 32-byte (`0x20`) little-endian `Loc2Entry` layout (`rArrange::load` `0x40EB50`, `rArrange::save` `0x40EF00`), the in-memory `state`/`param` field swap, and the `0x5C`-byte `ArrangeNode` runtime/save record inside `sArrange` (`[0xDCC010]`, 1,000 serialized slots + 256 fixed slots).
* **Automatic asset & sound loading**: `sArrange::preloadRoom` (`0x411A70`) / `sArrange::preloadForFlag` (`0x411720`) call `sGameChara::requestResource` (`0x5203D0`) to load `emXX.arc` models, motions, effects, and child dependencies automatically; `sGameChara` (`0x51F570`) calls `sSound::requestEnemySEBank` (`0x645790`) + `sSound::commitBankRequests` (`0x647E60`) via `0xDB4120` to load `sound\se\enemy\emXX.arc`.
* **No edits needed outside `.loc2`**: Scanning all 32 placeable `nativePC/arc/game/em/emXX/*.arc` archives confirms each bundles its own `.mod`, `.lmt`, and `.epv`; all 230 `arc/room/*/*.arc` and 220 `arc/scene/*.arc` archives contain `0` enemy assets or SE strings; and scanning all 312 `.bes2` opcodes at `0x00CD57D8` confirms only the 7 documented enemy/flag opcodes exist. Changing an enemy's type therefore requires no changes outside `.loc2` inside `loctbl.arc` (subject to the caveats below).
* **Cross-family swap caveats**: Single-slot enemy SE bank allocation (slot `6`), `Enemy_Life_tbl` (`0xD79E78`) HP tier bounds (`param`), class-specific `state` values, `0x3e` lacking a model, pool caps, and `.bes2` `EnemyDeathTypeAll` coupling.

### Verified in game

Tested on Windows through the `dinput8.dll` overlay loader ([[Loader]]) with a `loctbl.arc` rebuilt by `ArrangeFile` + `ArcFile.Builder` (biohazard-utils `re0` branch, [#18](https://github.com/biorand/re0/issues/18)). Only `arrange\loctbl0100` (Normal) was changed; a new game on Normal starts in `tr07`.

**Changing an enemy's type to a family whose assets the room does not normally load works; the game loads the assets by itself.**

| Run | Record changed (`tr07`, entry 5, offset `0x054C`) | Result |
|---|---|---|
| Vanilla (control) | `50 00 23 07 00 86 00 00` (`0x50`, `enemyFlag 0x23`, `actFlag 0x07`, `state 0x86`, `param 0`), pos (490, 0, 341) | Entering `tr07` opens `em02`, `em08`, `em50` and `em51` (`arc\game\em\...`) plus `sound\se\enemy\em10`. **`em16.arc` is not opened.** |
| B1 | type `0x50` → **`0x16`** (Tactical Vest Zombie), `enemyFlag 0x23` → `0x00` (spawn without the script flag), `state 0x86` → `0x00`, pos → (1300, 0, 210) in the aisle. `actFlag` kept at `0x07`. | On room entry the game opens `arc\game\em\em16\em16.arc` with no other change. The `em16` model (tactical vest, fully textured) stands in the aisle with an idle animation and does not react to the player. No crash. |
| B2 | Same as B1 but `actFlag 0x07` → `0x00` | Same asset load. The zombie walks around the car on its own (it wandered between the seats towards the player). |

So:

* `sArrange::preloadRoom` really does load the `arc\game\em\emXX\emXX.arc` of any enemy type found in the room's active records (seen in the loader log). A room needs no `.bscn` or `.bes2` change to host a zombie type it never had. Only the room-entry path (`enemyFlag = 0`) was tested; spawns gated by `SetEnemyFlag` (`preloadForFlag`) were not.
* `actFlag` (`+0x03`) behaves as documented: with a non-zero value whose flag (`0x612 + n`) is not set yet, the enemy is spawned but stays passive.
* Sound was not checked. `em16` shares the `em10` SE bank with the `tr07` zombies, so this test does not cover the single-slot SE caveat for cross-family swaps.
* Cross-family swaps were checked later with the randomizer; see [Cross-family swaps verified in game](#cross-family-swaps-verified-in-game-60).

### Cross-family swaps verified in game (#60)

Tested on Windows with the Jan 28 2025 exe and `staging` at `d72607a`. Three local seeds were generated with the former **Mix enemy families** switch on (`{"enemies/cross-family":true,"enemies/rooms":1.0}`; the switch has since been removed, see [below](#randomizer-default-families-always-mix-100); for 71002 and 71003 also zombie weight 0 and the other families at 1) and `--spoiler-json`.

**Records (`tools/verify-seed.ps1`):**

| Seed | Rooms reached | Records | Mismatches | Swapped enemies spawned | Cross-family edits |
|---|---|---|---|---|---|
| 71001 | 90/90 | 350 | 0 | 75 | 103 |
| 71002 | 90/90 | 353 | 0 | 78 | 137 |
| 71003 | 89/89 | 352 | 0 | 79 | 136 |

* Every swapped record that spawned had the spoiler's type, `state` (0 after a cross-family swap) and `param` (0).
* The live HP read at unit `+0x1030` was always inside the new family's tier-0 range from [`Enemy_Life_tbl`](#hp-values-per-tier-enemy_life_tbl-jan-28-2025-static-read): Cerberus 30–40, Hunter 110–130, Plague Crawler 100–150, Eliminator 100–150, Lurker 100–130.
* No room crashed on load, including rooms that load a family's `emXX.arc` and SE bank for the first time.
* The only failure was the known `pl11` warp hang (see [Loader § How the warp works](Loader#how-the-warp-works)).

**Behaviour.** In these runs the debug menu's invincibility was on, the handgun fired with Shift+Space, and unit HP and position were read from memory every ~2 s. Gated records were spawned by setting their enemy flag in memory before warping in (see [Loader § Room tracking](Loader#room-tracking-always-on) for the flag layout).

| Room (vanilla) | New family | Result |
|---|---|---|
| `sh14` (4 zombies) | Hunter | Three Hunters chase, leap (y +120 then back to floor), attack (a Hunter decapitated Rebecca through invincibility), take 15 HP per handgun hit and die (body stays at floor height). `sh14/0` never moved in four launches; a Cerberus on the same record (seed 71003) did not move either, so that record is an idle spot, not a geometry problem. Two Hunters stand next to entry 0 on arrival. |
| `ch07`, `ch08`, `tr06`, `sh14` | Cerberus | Move, attack, die. `ch07/1` has act flag 164 and still engaged. |
| `sh19`, `pl03`, `dm06` (250 cm ceiling), `ch07` (610 cm wide) | Plague Crawler | Take damage and die at floor height. They move in `dm06` and `ch07`. In `sh19` (`sh19/1`) and `pl03` (`/3`, `/4`) some never moved within 60 s, and `sh19/1` was not visible from the camera next to it. Vanilla Plague Crawlers in `sh15` (state 0) closed in and grabbed Rebecca within 25 s, through invincibility. |
| `pl03`, `ch08` | Hunter | Move towards the player, take damage. |
| `pl05` (`pl05/0`, zombie state `0x80`) | Hunter | **Stuck**: spawns inside the billiard table and never moves, even next to the player ([#82](https://github.com/biorand/re0/issues/82)). |
| `tr02` (`/0` zombie, `/1` and `/2` Cerberus with state `0x08`/`0x04`) | Eliminator | Flags 24/10/11 set. All three spawn with state 0. `/0` attacks and dies. `/1` and `/2` stay passive until act flags 9/10, as in vanilla. Story triggers `T06`/`T10`/`EnemyDeath(2)` were not played through. |
| `tr06` waves | Eliminator (71002), Cerberus (71003) | `tr06/0..2` and `/9..11` spawn on entry. The Cerberus wave fights and dies. |
| `tr01`, `tr07/4..6` | Eliminator | Spawn passive (act flags 22, 7, 120), as the vanilla zombies do. |
| `tr07` with flags 1, 2, 31 | Eliminator next to fixed Edward | **Mixed sound banks**: only `em39.arc` loaded, and the game re-requested `em10` about once a second (`sound\se\enemy\em10\em10.srqr` probes, 118 in one fight) without loading it. No crash; Edward takes damage. Fixed by keeping `tr07` zombie ([#81](https://github.com/biorand/re0/issues/81)). |
| `pl0a/1` (zombie), `pl0f/2` (Hunter) | Lurker | **Broken**: the Lurker goes to the room's water anchor, not to the record's position, and lands on the kept vanilla Lurker. In `pl0f` both rose without stopping (y up to 104,690). The vanilla control stayed at y = 150. Lurkers are now never placed ([#80](https://github.com/biorand/re0/issues/80)). |
| `dm0a`, `pl14` | — | Kept vanilla by #70: `dm0a/0,1` are `0x2F` (flags 100/101) and `pl14/0,1` are `0x2C` (flag 91). |

**Which families are safe** (with [#84](https://github.com/biorand/re0/pull/84) and the [#82](https://github.com/biorand/re0/issues/82) clearance check):
* **Cerberus and Eliminator**: safe in every room the randomizer allows, including train cars and tight zombie spots.
* **Hunter and Plague Crawler**: work in open rooms; rooms where any replaceable record has `< 50 cm` horizontal clearance in `<room>a.sbc` (`ch09`, `dm01`, `pl02`, `pl03`, `pl05`, `sh05`) are excluded. Hunters placed by the door can still kill on entry.
* **Lurker**: excluded.
* **Mixed sound families in one room**: avoided (`tr07` stays zombie). Vanilla rooms that already mix families are unchanged.

#### Randomizer default: families always mix (#100)

The `enemies/cross-family` switch ("Mix enemy families") was removed in [#100](https://github.com/biorand/re0/issues/100). Before, it was off by default, so every enemy only changed to another variant of its own family, and the `enemies/distribution/*` sliders did nothing unless the switch was on. Beta seed 14137 is an example: its profile set the sliders and still got only zombies.

* Each randomized room is given one family by the `enemies/distribution/*` weights, chosen from the families that fit the room. Zombie is one of the families, so rooms given zombies still swap between zombie models, keeping `state` and `param`.
* Same-family variant swaps remain for records that can not change family, rooms no weighted family fits, and a distribution with every weight at `0`.
* An old profile that still sets `enemies/cross-family` (true or false) gives the same output as one without it, because the key is ignored.
* The rules above are now on the default path: script-coupled enemies stay ([#70](https://github.com/biorand/re0/issues/70)), no Lurkers and `tr07` stays zombie ([#84](https://github.com/biorand/re0/pull/84)), and no wide families in tight-clearance rooms ([#88](https://github.com/biorand/re0/pull/88)). The tests check them over 1000 default-config seeds.
* Default-config seeds 14137, 100 and 2024 give 133–142 edits each, with 26–28 rooms changed to Cerberus, Hunter, Plague Crawler or Eliminator (16–34 records per family) and 34–39 zombie-to-zombie swaps. In all three, `tr07` stays zombie and no Lurker is placed.

#### Per-record wide-enemy clearance audit (`biorand/re0#82`, Jan 28 2025 data)

To choose between excluding `state & 0x80` poses vs. checking collision geometry around each record, all `345` campaign records (`111` wide-eligible replaceable records across `35` rooms) and all `62` vanilla wide spawns (`14` campaign + `23` Leech Hunter `0x2F` Hunters; `16` campaign + `9` Leech Hunter `0x2C` Plague Crawlers) were audited against `<room>a.sbc` and `<room>e.sbc` (`SBC\xff`, `obj_cnt = 1`):

* **`<room>a.sbc` vs. `<room>e.sbc`**: Every campaign enemy room bundles byte-identical `scene\scr\<room>a.sbc` inside `arc/scene/<room>.arc` and loose `nativePC/scene/scr/<room>a.sbc`. **`<room>a.sbc`** is the simplified actor movement collision mesh in room-local coordinates matching `.loc2` `pos` (`layerMask`: `0x001` = primary movement floor/walls across all `166` rooms, `0x002` = stairs/ramps, `0x004` = enemy-only boundary walls in `30` rooms such as `sh05`, `pl04`, `sh1b`, `tr06`, `tr07`). **`<room>e.sbc`** is the denser effect/environment mesh (`643` vs. `76` faces in `pl05`): `pl05e.sbc` omits the `Z=470` movement boundary wall behind `pl05/0` (`58 cm` to table, `224 cm` span), whereas `ch07e.sbc` puts a non-blocking visual prop `0.7 cm` from `ch07/0` (`ch07a.sbc` is wide open and Plague Crawlers moved freely in `ch07` in game). In `pl05a.sbc`, `pl05/0` and `pl05/1` (`(573, 0, 425)`) sit in an `80 cm` pinch (`40.0 cm` half-width) between the billiard table (`Z=390`, `Y=0..90`, `35 cm`) and the room boundary wall (`Z=470`, `Y=0..370`, `45 cm`).
* **Why `state & 0x80` fails**: Among the `111` wide-eligible replaceable records, only `6` records across `2` rooms set bit `0x80`: `pl05/0..2` (`0x80`) and `ch00/5..7` (`0x81`). Filtering on `0x80` has false positives in the open `ch00` church courtyard (`65–150 cm` clearance) and misses `4` zombies spawned outside/behind solid `<room>a.sbc` walls (`state = 0x03`/`0x06`) plus two tight corridors/chutes (`pl02/0`, `sh05/2`).
* **Chosen rule (`WideClearance = 50 cm` radius / `100 cm` diameter)**: Extract floor-anchored wall segments from `<room>a.sbc` (`(layerMask & 0x5) != 0`, `|ny| <= 0.7`, `ymax >= y + 10 && ymin <= y + 55` to catch furniture like `pl05`'s `Y=0..90` billiard table and `dm01`'s `Y=0..65` desk while ignoring overhead beams like `sh10`'s `Y=100..200`). Clearance is `0` if outside walkable space, otherwise the largest wall-free horizontal disk radius (capped at `150 cm`) containing `(x, z)` reachable without crossing a wall. The measure is `IntelOrca.Biohazard.Mt.Collision.RoomCollision.MeasureClearance` in `lib/biohazard-utils` (the RE0 copy was removed in `biorand/re0#104`; algorithm in [[Collision Format]] §7). It is measured at the game's exact float position: `pl09/29` is `57.5 cm` there, but `58.0 cm` at the `0.1`-rounded `pos` stored in `enemies.json`.
  * **Vanilla wide baseline**: all `14` campaign Hunters (`>= 52.5 cm`, tightest `bt01/0`), all `16` campaign Plague Crawlers (`>= 120.5 cm`, tightest `sh0e/0`), and all `32` Leech Hunter wide spawns (`>= 52 cm`) pass `>= 50 cm`.
  * **Open spots verified in #60**: `sh14/0` (`66.5 cm`, `sh14`: `66.5–95.4 cm`), `sh19/1` (`68.5 cm`, `sh19`: `68.5–87.0 cm`), `dm06` (`56.7–99.5 cm`), `ch07` (`150.0 cm`), and `ch08` (`92.0–140.5 cm`) all pass (confirming `sh14/0` idle behaviour is not geometry-blocked).
  * **Tight spots excluded (`< 50 cm`, `8` wide-eligible records in `6` rooms)**: Because each tight record shares its `EnemyFlag` with the room's other replaceable records, `EnemyRandomizer.CanHostRoom` keeps `family.Wide` out of any room containing a replaceable record below `50 cm` so the room stays on one SE bank (#81):

| Room / entry | Vanilla type & `state` | `EnemyFlag` | `Clearance` (`<room>a.sbc`) | Why tight |
|---|---|---|---|---|
| `ch09/1` | `0x1A`, `0x03` | `0` | `0.0 cm` | `30.0 cm` outside walkable wall (`0x1`) |
| `dm01/1` | `0x6B`, `0x03` | `0` | `0.0 cm` | `7.0 cm` inside `Y=0..65` desk collision (`0x1`) |
| `pl02/1` | `0x5A`, `0x06` | `0` | `0.0 cm` | `19.3 cm` outside walkable wall (`0x1`) |
| `pl03/5` | `0x5A`, `0x03` | `0` | `0.0 cm` | `4.4 cm` behind wall (`0x1`) |
| `sh05/2` | `0x6A`, `0x0B` | `98` | `37.5 cm` | `75 cm` wide `0x4` enemy boundary chute |
| `pl05/0`, `pl05/1` | `0x5B`, `0x15` (`0x80`) | `173`, `174` | `40.0 cm` | `80 cm` billiard-table pinch (`Z=390` vs `Z=470`) |
| `pl02/0` | `0x5A`, `0x00` | `0` | `47.5 cm` | `95 cm` narrow corridor (`X=740..835`) |

### Original test plan (before the in-game checks)

The plan below was written on a Linux host without the game. The cross-family cases are now covered by the in-game results above; the byte-level tests A/B were not run as written:

1. Unpack **`nativePC/arc/arrange/loctbl.arc`** (for example with `IntelOrca.Biohazard.Mt.Arc.ArcFile` in `biorand/biohazard-utils`, `re0` branch).
2. Extract **`arrange\loctbl0100`** (Normal difficulty — note that byte offsets differ in `loctbl0000` Easy and `loctbl0200` Hard because floor item counts differ).
3. **Test A — Same-family zombie swap (`tr06`, room `0x0006`, room header at `0x0324`)**:
   * Edit `entry[0]` at decompressed offset **`0x0328`** (`type=0x10`, `ef=3`, `af=0`, `df=0`, `state=0x80`, `param=1`, Train Conductor Zombie): change byte `0x0328` from `0x10` to **`0x16`** (Tactical Vest Zombie).
   * Repack `loctbl.arc`, start a New Game on **Normal**, proceed into `tr06`, and confirm the first zombie spawns using the `em16` model with working animations, AI, and `em10` audio.
4. **Test B — Cross-family swap and slot-6 SE bank test (`tr06`, room `0x0006`)**:
   * **B1 (Uniform swap)**: Replace all three initial `tr06` zombies — `entry[0]` (`@0x0328`), `entry[1]` (`@0x0348`), and `entry[2]` (`@0x0368`) — by setting `type = 0x2A` (Cerberus), `state = 0x00`, and `param = 0x0000` (leaving `ef`, `af`, `df`, `pos`, and `rot` unchanged). Confirm Cerberus models (`em2a`), animations, AI, HP, and `em2a` sound effects all load automatically without touching `.bscn`, `.bes2`, or sound tables.
   * **B2 (Mixed-family SE eviction check)**: Repeat with **only** `entry[0]` (`@0x0328`) set to `type = 0x2A`, `state = 0x00`, `param = 0x0000` while leaving `entry[1]` (`0x50`) and `entry[2]` (`0x51`) as zombies, to verify in-game whether single-slot enemy SE allocation (slot `6` in `0x645790`) silences the earlier-spawned family when two different enemy SE families coexist in one room.

#### Static audit of cross-family cases (`biorand/re0#60`, Jan 28 2025 data)

Results in game are [above](#cross-family-swaps-verified-in-game-60). Before Windows testing, all 4 cross-family risk areas in `biorand/re0#60` were audited statically against `loctbl0100`, all 218 `.bes2` scripts, and room `*e.sbc` AABBs:

1. **Mixed SE families in one room (slot-6 eviction)**: `15` non-boss rooms mix vanilla SE families, `8` of which pair fixed enemies with replaceable records (`tr07`, `tr0f`, `sh05`, `sh1b`, `ch00`, `pl04`, `pl0a`, `pl0f`).
   * **Guaranteed simultaneous overlap (`tr07`)**: Fixed Edward (`entry[2]`, `0x14`, `EF = 31`, Zombie SE bank `19`) and replaceable `entry[3]` (`0x50`, `EF = 31`, `AF = 31`) share `EF 31` (`tr01` `0x015D`). Turning `tr07` into another family guarantees two active SE families simultaneously.
   * **Conditional overlap (`pl04`)**: Fixed Mimicry Marcus (`entry[0]`, `0x43`, `EF = 0`, `AF = 168`) and `entries[1..3]` (`EF = 169`, set in `pl0d` `0x09A6`) overlap once `EF 169` is set.
   * **Disjoint `SetEnemyFlag` lifetimes (`tr0f`, `sh05`, `sh1b`, `ch00`, `pl0a`, `pl0f`)**: Fixed and replaceable groups are gated by separate flags cleared/set in different story phases (e.g., `tr0f` `EF 27` cleared at `tr0f` `0x02B2` before `tr0b` `0x01FC` sets `EF 97`).
2. **Gated Cerberus records in `tr02`**: `entry[0]` (`0x11`, `EF = 24` set in `tr01` `0x0135`, `AF = 0`), `entry[1]` (`0x2A`, `EF = 10` set in `tr02` `T06` `0x0470` with `AF = 9` `0x0475`), `entry[2]` (`0x2A`, `EF = 11` set later in `tr07` `0x03D4` with `AF = 10` checked/set in `tr02` `T10` `0x0636`/`0x063E`). `tr02` `T13` uses slot-based `EnemyDeath(2)` (`0x06C7`, type-agnostic) to clear `SetBGMFlag(19, 0)`. `EF 10` and `EF 11` are normally active in separate phases (`T06` vs revisit after `tr07`). Needs in-game verification with `state` reset (`0x08`/`0x04` -> `0x00`) that `T06`/`T10` `AF 9`/`10` and `EnemyDeath(2)` behave cleanly.
3. **Hunters (`0x2F`) & Plague Crawlers (`0x2C`) in corridors**: All `7` `NarrowRooms` (`ch0c` `340 cm`, `dm03` `470 cm`, `dm0b` `585 cm`, `sh0c` `605 cm`, `sh16` `485 cm`, `sh17` `220 cm`, `pl0e` `562 cm`) and all `tr*` train cars already exclude wide enemies. Borderline wide-eligible corridors by `*e.sbc` short-side width to spot-check in game: `ch07` (`610×945 cm`), `sh05` (`620×826 cm`), `sh10` (`620×925 cm`), `ch06` (`690×1260 cm`), `ch08` (`705×1020 cm`), `pl05` (`725×995 cm`), `sh14` (`735×915 cm`), `sh03` (`750×795 cm`), plus low-ceiling `dm06` (`H = 250 cm`, `910×800 cm`).
4. **Script-spawned (`SetEnemyFlag`) waves in `tr06` / `tr07`**:
   * `tr06`: `entries[0..2]` (`EF 3/4/5`) spawn live on **`T08` (`cond=6` entry 0)** during `PlayMovie(2)` (`0x0348..0x0352`); `entries[5..8]` (`EF 63`, `tr00` `0x028E`) and `entries[9..11]` (`EF 120`, `tr07` `0x03F7`) are active on revisit; `entries[3..4]` (`EF 145`) replace `EF 4/5` on door triggers `T01`–`T03`.
   * `tr07`: `entry[0]` (`EF 2`) & `entry[1]` (`EF 1`) spawn live via **`T06` (`cond=14` zone 6)** (`0x0363..0x038F`); `entry[3]` (`EF 31`, `tr01` `0x015D`) is active on entry alongside Edward (`entry[2]`); `entries[4..6]` (`EF 35`) spawn on revisit (`tr07` `T07` `0x03DE`), with `entries[5..6]` gated by `AF 7` (`T10` `0x0676`). All live `SetEnemyFlag` paths invoke `sArrange::preloadForFlag` (`0x411720`) + `sArrange::createForFlag` (`0x4109F0`); mid-room live asset/SE loading in `tr06` `T08` and `tr07` `T06` awaits Windows verification.

---

## On-disk sources of enemy spawns

### 1. Unified room placement tables: `nativePC/arc/arrange/loctbl.arc`

`re0hd.exe` loads **`arc\arrange\loctbl`** at `0x59E105`. Inside this archive are **14** `rArrange` (`.loc2`, ARC resource type hash `0x059BC928`) entries, parsed by `rArrange::load` (`0x40EB50`) and requested by `sArrange::requestLoad(int mode)` (`0x411190`).

| Entry path in `loctbl.arc` | Decompressed size | Rooms | Total entries | Enemies (`0x10..0x6F`, excl. `0x3B`) | Trailing footer IDs | Usage |
|---|---:|---:|---:|---:|---|---|
| `arrange\loctbl0000` | 21,134 B | 104 | 647 | 345 | `0` (`[]`) | Mode `0` — **Easy** |
| `arrange\loctbl0100` | 19,278 B | 104 | 589 | 345 | `0` (`[]`) | Mode `1` — **Normal** |
| `arrange\loctbl0200` | 18,602 B | 103 | 568 | 345 | `0` (`[]`) | Mode `2` — **Hard** |
| `arrange\loctbl0300` | 8,594 B | 41 | 263 | 128 | `0` (`[]`) | Mode `3` — **Leech Hunter** variant 0 (`rng() % 5` at `0x4111DC`) |
| `arrange\loctbl0301` | 8,594 B | 41 | 263 | 128 | `0` (`[]`) | Mode `3` — **Leech Hunter** variant 1 |
| `arrange\loctbl0302` | 8,626 B | 41 | 264 | 128 | `0` (`[]`) | Mode `3` — **Leech Hunter** variant 2 |
| `arrange\loctbl0303` | 8,626 B | 41 | 264 | 128 | `0` (`[]`) | Mode `3` — **Leech Hunter** variant 3 |
| `arrange\loctbl0304` | 8,626 B | 41 | 264 | 128 | `0` (`[]`) | Mode `3` — **Leech Hunter** variant 4 |
| `arrange\loctbl0400` | 250 B | 2 | 7 | 2 | `2` (`[51, 30]`) | Mode `4` — Trial / demo mode |
| `arrange\loctbl0500` | 116 B | 1 | 3 | 1 | `1` (`[151]`) | Mode `5` — Trial / demo mode |
| `arrange\locfix00` | 3,110 B | 38 | 92 | 0 | `0` (`[]`) | Always loaded at `0x411232` / `0x4112B0` (only `0x70` `uObstacle`) |
| `arrange\locfix01` | 3,010 B | 37 | 89 | 0 | `0` (`[]`) | Unused on disk (not referenced by `re0hd.exe`) |
| `arrange\locfix02` | 3,010 B | 37 | 89 | 0 | `0` (`[]`) | Unused on disk |
| `arrange\locfix03` | 3,010 B | 37 | 89 | 0 | `0` (`[]`) | Unused on disk |

> [!NOTE]
> * All **345** enemy records across `arrange\loctbl0000` (Easy), `arrange\loctbl0100` (Normal), and `arrange\loctbl0200` (Hard) are **byte-for-byte identical** across **76** enemy rooms (only `0x71` floor item placements differ; enemy HP difficulty scaling is applied at runtime inside `calcEnemyHP` `0x4CA860`). Tools modifying campaign enemy spawns should patch all three difficulty `.loc2` files. Each enemy record also has the **same entry index** within its room record in all three tables (checked by `EnemyGameDataTests` in the randomizer), so an edit keyed by (room, entry index) applies unchanged to Easy, Normal and Hard.
> * All **128** enemy records across the five **Leech Hunter** variants (`arrange\loctbl0300`–`loctbl0304`, **36** enemy rooms, **17** distinct types) are likewise **byte-for-byte identical**. Note a vanilla Leech Hunter quirk: `0x2F` Hunter spawns in `sh08`, `sh18`, `sh1e`, and `dm04` carry `param = 1` (indexing into the adjacent `emTblNo = 7` Lurker row `[100..130]` at `0x00CBBC28`), and `0x39` Eliminators in `dm03`/`dm0b` use `param = 1..2`.

#### Difficulty tables: Easy, Normal, Hard ([#119](https://github.com/biorand/re0/issues/119))

The difficulty picked on the New Game menu selects the table: `sArrange::requestLoad(mode)` (`0x411190`) loads `arrange\loctbl0%d00` for mode `0` (Easy, `loctbl0000`), `1` (Normal, `loctbl0100`) or `2` (Hard, `loctbl0200`). Only one of them is loaded for a game, so a change made to one table only shows on that difficulty. Compared on the Jan 28 2025 data:

| | Easy `loctbl0000` | Normal `loctbl0100` | Hard `loctbl0200` |
|---|---:|---:|---:|
| Room blocks | 104 | 104 | 103 (no `sh07` block) |
| Enemy records | 345 | 345 | 345 |
| Item records (`0x71`) | 278 | 220 | 199 |

* **Enemies.** All 345 enemy records are byte-identical and at the same entry index in their room block, in all three tables. An enemy edit addressed as (room, entry index) applies unchanged to every difficulty. Since #119 the randomizer writes each enemy edit (type, state and param, checked against the vanilla values first) to all three tables. The test-only `--test-only-remove-enemies` edits also cover all three. HP differences come from `calcEnemyHP` (0.4x / 1.0x / 1.2x), not from the tables.
* **Items.** The item records are different per difficulty. 206 of the 220 Normal item records are byte-identical at the same index in Easy, and 168 in Hard. Matching by item, amount and position, 176 Normal records exist in both Easy and Hard. The other 44 are consumables: ammo, herbs, First-Aid Sprays and Ink Ribbons. They are missing on Easy or Hard or have a different amount there (e.g. `tr00/1` Handgun Ammo x15 is in neither, `ch09/3` and `ch09/4` are not on Hard). Easy adds extra pickups (e.g. `ch00` has six on Easy and one on Normal). Key items are in all three tables. The item randomizer still writes only `loctbl0100`. Writing items to Easy and Hard would need a mapping from Normal locations to Easy and Hard records, and key placement limited to locations that exist on every difficulty. So a seed's items and keys apply on Normal only, and seeds should be played on Normal. Randomizing items and keys on Easy and Hard is tracked in [#168](https://github.com/biorand/re0/issues/168), with the 44 differing records listed.
* **Verified in game (seed 11901, default config).** `tools/verify-seed.ps1 -Difficulty Easy|Normal|Hard -Rooms ch07,dm02,pl05,sh01,sh03,tr06` found the randomized type, state and param on every edited enemy record, on all three difficulties: 14 enemies spawned, 15 gated by a story flag, 0 mismatches. The spawn log shows that each run used its own table. In `sh01` (Plague Crawlers on all three), Normal had the randomized item 43 at record 5, Easy had its vanilla two Handgun Ammo x15 at records 5 and 6, and Hard had no item.

### 2. Dynamic / scripted non-`.loc2` enemy spawns

Scanning all callers of `sGameChara::create` (`0x51FA40`) and its enemy wrapper (`0x51FA20`) identifies two non-`.loc2` spawn paths (`arrangeIdx = -1`, so they are not persisted in `sArrange`):

* **Boss/enemy companion spawns** (spawned by parent enemy AI during combat):
  * **Mimicry Marcus (`0x43`)** spawns **`0x41`** (`0x4A71AC`, `0x4B07E6`), **`0x44`** (`0x4B06F9`), and **`0x45`** (`0x4A6F0F`, `0x4B074A`, `0x4B0D51`).
  * **Infected Bat (`0x3C`)** spawns **`0x35`** Small Bats (`0x490FEC`).
  * **Centurion (`0x3A`)** spawns **`0x3B`** `uEnemy3bRebecca` (`0x488F95`).
* **Scheduler cutscenes (`uCharaCreator`)**: Cutscene actors loaded from `.sdl` timelines call `sGameChara::create` at `0x621D2B`.

### 3. Role of `.bscn` and `.bes2` in `nativePC/arc/scene/*.arc`

* **`.bscn` (`rSceneInfo`, `typeHash = 0x0B2FACE7`, XFS)**: Does **not** contain enemy spawn records. Provides room geometry origin (`[room + 0x20..+0x28]`), cameras, shadows, entry points, `mEnemyPassPoint` / `mSubPassPoint` (AI navigation waypoints), `mSeGroup`, and `mSeTable`.
* **`.bes2` (`rEventScript`, `typeHash = 0x714EC77C`, big-endian bytecode)**: Does **not** create new enemy records; operates on existing `.loc2` records in `sArrange` via flags and checks enemy deaths using the 312-entry opcode table at `0xCD57D8` (dispatcher `0x57CE80`, arg decoder `0x57CCC0`):

| Opcode | Name | Signature | Handler (`re0hd.exe`) | Total `.bes2` hits (218 files) | Behavior |
|---|---|---|---|---:|---|
| `0x027` | `SetEnemyFlag` | `FnU1` | `0x577970` | 750 | Sets `sFlagManager` flag `0x312 + n`. Setting to `1` preloads (`0x411720`) and spawns (`0x4109F0`) matching `.loc2` records; clearing to `0` removes them (`0x411EC0`). |
| `0x028` | `GetEnemyFlag` | `Fn` | `0x577A20` | 13 | Reads `sFlagManager` flag `0x312 + n`. |
| `0x029` | `SetActFlag` | `FnU1` | `0x577AC0` | 80 | Sets `sFlagManager` flag `0x612 + n`; gates AI activation (`[uEnemy + 0x67C4]`). |
| `0x02A` | `ActFlagCheck` | `Fn` | `0x577B60` | 8 | Reads `sFlagManager` flag `0x612 + n`. |
| `0x0E1` | `SetDisplayFlag` | `FnU1` | `0x571710` | 15 | Sets `sFlagManager` flag `0x712 + n`; controls initial visibility at spawn (`0x410DF3..0x410E30`) and live toggling (`0x59BC82`). |
| `0x0B1` | `EnemyDeath` | `U4` | `0x56DCD0` | 8 | Checks death of enemy at room slot index via `0x40FF00` (`tr02`, `tr07`, `tr0b`, `tr10`, `tr16`, `tr1b`, `tr1f`). |
| `0x0B2` | `EnemyDeathTypeAll` | `U1U1` | `0x56DDB0` | 16 | Evaluates true when no active record matching `(type, subId)` is alive or dying (see [`.bes2` script coupling](#5-bes2-script-coupling)). |

---

## On-disk `.loc2` (`rArrange`) format

All fields in `.loc2` are **little-endian**. Parsed by `rArrange::load` (`0x40EB50`) and serialized back by `rArrange::save` (`0x40EF00`).

```c
// All fields little-endian.
// Reader: rArrange::load (0x40EB50), Writer: rArrange::save (0x40EF00)

struct Loc2Header {               // 0x0C (12) bytes at file offset 0x00
    char     magic[4];            // +0x00: "loc2" (0x32636F6C)
    uint32_t version;             // +0x04: 1
    uint32_t roomCount;           // +0x08: number of Loc2Room blocks
};

struct Loc2Room {
    uint16_t  roomId;             // +0x00: canonical room ID (0..174 / 0x00..0xAE; mapped via 0x61FF70)
    uint16_t  entryCount;         // +0x02: number of Loc2Entry records for this room
    Loc2Entry entries[entryCount];// +0x04: entryCount * 0x20 bytes
};

struct Loc2Entry {                // 0x20 (32) bytes on disk
    uint8_t  type;                // +0x00: charaId (0x02/0x05 players, 0x10..0x6B excl. 0x3B enemies, 0x70 obstacle, 0x71 item, 0x78 skipped)
    uint8_t  subId;               // +0x01: variation / itemId (always 0 for enemies in vanilla loctbl)
    uint8_t  enemyFlag;           // +0x02: non-zero => spawn gated by sFlagManager flag (0x312 + enemyFlag)
    uint8_t  actFlag;             // +0x03: copied to uEnemy+0x67C4; AI activation gate flag (0x612 + actFlag)
    uint8_t  displayFlag;         // +0x04: non-zero => initial/live visibility gated by flag (0x712 + displayFlag)
    uint8_t  state;               // +0x05: NOTE: loaded into rArrangeEntry+0x1C (swapped order vs param!); uEnemy+0x67C8
    uint16_t param;               // +0x06: NOTE: loaded into rArrangeEntry+0x18! Enemies: HP tier index; Items: quantity
    float    pos[3];              // +0x08: room-local X, Y, Z (room origin [room+0x20..+0x28] added on spawn at 0x61B2F9)
    float    rot[3];              // +0x14: Euler XYZ in radians (converted on populateFromLoc at 0x41226C..0x41228D)
};

struct Loc2Footer {               // at EOF after all Loc2Room blocks
    uint16_t count;               // +0x00: 0 in loctbl0000..0304 and locfix00..03; >0 in loctbl0400/0500
    uint16_t roomIds[count];      // +0x02: copied to rArrange+0x74 / sArrange+0x24FC4 when mode >= 4
};
```

### Field notes for enemy entries

| Disk offset | Type | In-memory (`ArrangeNode`) offset | Meaning for enemies (`0x10..0x6B`, excl. `0x3B`) |
|---|---|---|---:|
| `+0x00` | `uint8_t` | `+0x0C` (`uint32_t`) | **`type` (`charaId`)**: Enemy class DTI = `0x80000000 \| type` (see [[Enemy IDs]]). Records with `0` (dead/removed) or `0x78` are skipped by `sArrange::spawnUnit` (`0x410BB0`). |
| `+0x01` | `uint8_t` | `+0x10` (`uint32_t`) | **`subId`**: Variation ID (always `0` for enemies in all vanilla `.loc2` files). |
| `+0x02` | `uint8_t` | `+0x14` (`uint32_t`) | **`enemyFlag`**: If non-zero, `0x410C46..0x410C75` requires `sFlagManager::get(enemyFlag + 0x312) != 0` (`0x59B8D0`) before spawning. Used both when enemies unlock later and by `.bes2` triggers. |
| `+0x03` | `uint8_t` | `+0x18` (`uint32_t`) | **`actFlag`**: Copied to `[uEnemy + 0x67C4]` (`0x4CC1D0`). Gates AI activation via `sFlagManager` flag `actFlag + 0x612`. |
| `+0x04` | `uint8_t` | `+0x1C` (`uint32_t`) | **`displayFlag`**: If non-zero, `0x410DF3..0x410E30` hides the spawned unit (`0x6534F0`) unless `sFlagManager::get(displayFlag + 0x712)` is set; toggled live via `0x59BC82`. |
| `+0x05` | `uint8_t` | `+0x24` (`uint32_t`) | **`state`**: **Note field swap on load** (`0x40ED44` -> `+0x1C` in `rArrangeEntry`, `+0x24` in `ArrangeNode`). Initial pose / AI state passed to `uEnemy::setInitState` (`0x4CC1E0` -> `[uEnemy + 0x67C8]`). Updated from `uEnemy + 0x67C8` when leaving a room (`0x412C30`). |
| `+0x06` | `uint16_t` | `+0x20` (`uint32_t`) | **`param`**: **Note field swap on load** (`0x40ED4F` -> `+0x18` in `rArrangeEntry`, `+0x20` in `ArrangeNode`). For enemies, serves as the initial **HP table tier index** passed to `calcEnemyHP(emTblNo, tier)` (`0x4CA860`). |
| `+0x08` | `float[3]` | `+0x28` (`float[3]`) | **`pos`**: Room-local `(X, Y, Z)` coordinates. When spawned into a room (`0x61B2F9`), the room's world origin `[room + 0x20..+0x28]` is added; when leaving a room (`0x412D19..0x412D32`), `[room + 0x20..+0x28]` is subtracted back out. |
| `+0x14` | `float[3]` | `+0x34` (`float[3]`) | **`rot`**: Euler `(rx, ry, rz)` in radians. During `sArrange::initTable` (`0x41224A..0x41228D`), converted in-place via `0x40F580` (with 180-degree check using `180/pi` at `0xCBA218`) for players (`0x01..0x0F`, excl. `0x03`, `0x07`) and enemies (`0x10..0x6F`, excl. `0x3B`), or via `0x40F830` for obstacles/items/`0x03`/`0x07`/`0x3B`. |

### Room ID mapping

* `Loc2Room.roomId` indexes a room map resolved by `0x61FF70` (using the `std::map` at `[0xDCFFFC] + 0x28`), which translates aliased IDs to a canonical `roomIndex` (`0..0xAE`, 175 slots) or returns `roomId` unchanged if no alias applies.
* `0xD98720` holds the 175-entry `const char* roomNames[175]` table mapping `0..0xAE` to room strings (`0 = "tr00"`, `1 = "tr01"`, `6 = "tr06"`, `7 = "tr07"`, ..., `174 = "pl21"`; see [[Room IDs]]).

---

## Runtime & save-file format (`sArrange`)

`sArrange` (`[0xDCC010]`, total size `0x24FF8` bytes) stores all level placement state across the entire playthrough. Each record in `nodes[1256]` is **`0x5C` (92) bytes**: an 8-byte linked-list header followed by an **`0x54` (84)-byte `rArrangeEntry`**.

```c
// Jan 28 2025 re0hd.exe — sizeof(rArrangeEntry) == 0x54, sizeof(ArrangeNode) == 0x5C

struct rArrangeEntry {            // 0x54 (84) bytes (at ArrangeNode + 0x08)
    uint32_t roomId;              // +0x00 (node +0x08): Loc2Room.roomId
    uint32_t type;                // +0x04 (node +0x0C): charaId (0 = dead/removed, 0x78 = skipped)
    uint32_t subId;               // +0x08 (node +0x10): variation / itemId
    uint32_t enemyFlag;           // +0x0C (node +0x14): spawn flag (0x312 + n)
    uint32_t actFlag;             // +0x10 (node +0x18): AI gate flag (0x612 + n)
    uint32_t displayFlag;         // +0x14 (node +0x1C): visibility flag (0x712 + n)
    uint32_t param;               // +0x18 (node +0x20): from .loc2 +0x06 (HP tier / item count)
    uint32_t state;               // +0x1C (node +0x24): from .loc2 +0x05; saved from uEnemy+0x67C8
    float    pos[3];              // +0x20 (node +0x28): room-local X, Y, Z
    float    rot[3];              // +0x2C (node +0x34): converted Euler rotation (radians)
    uint8_t  scalePercent;        // +0x38 (node +0x40): init 100 (0x64); unit scale = scalePercent * 0.01f (0x410DDC)
    uint8_t  isDead;              // +0x39 (node +0x41): init 0; set to 1 at 0x412D7A when vtable+0x94 returns 1; blocks respawn at 0x410BFD
    uint16_t pad0;                // +0x3A (node +0x42)
    int32_t  hpOrCount;           // +0x3C (node +0x44): init from param (0x412298); overwritten with current HP on room exit (vtable+0x94)
    uint8_t  hpTierOrInitFlag;    // +0x40 (node +0x48): init from (u8)param (0x412295); set to 0xFF after first HP roll so revisit restores hpOrCount
    uint8_t  hasSavedState;       // +0x41 (node +0x49): init 0; set to 1 by sArrange::saveRoomState (0x412CE8)
    uint16_t pad1;                // +0x42 (node +0x4A)
    uint32_t savedVec[3];         // +0x44 (node +0x4C): copied from unit+0xC0..+0xC8 on room exit (0x412CEC)
    uint32_t enemyExtra;          // +0x50 (node +0x58): init 0; class-specific persistent bits (e.g., zombie anim variant uEnemy+0x6AB0)
};

struct ArrangeNode {              // 0x5C (92) bytes (at sArrange + 0x28 + idx * 0x5C)
    int32_t       next;           // +0x00: next slot index in room linked list or free list (-1 = end)
    int32_t       roomIndex;      // +0x04: canonical room index 0..0xAE (-1 = free)
    rArrangeEntry entry;          // +0x08..+0x5B
};

struct InitialTransform {         // 0x1C (28) bytes (at sArrange + 0x1C388 + idx * 0x1C)
    uint8_t  valid;               // +0x00: set to 1 when initialized by sArrange::initTable (0x4122D2)
    uint8_t  pad[3];              // +0x01
    float    pos[3];              // +0x04: converted initial room-local position
    float    rot[3];              // +0x10: converted initial rotation
};

struct sArrange {                 // size 0x24FF8 at [0xDCC010]
    uint8_t          header[0x20];         // +0x00000: base vtable / metadata
    void*            loctbl;               // +0x00020: loaded rArrange* (arrange\loctbl0X00)
    void*            locfix;               // +0x00024: loaded rArrange* (arrange\locfix00)
    ArrangeNode      nodes[1256];          // +0x00028: 0x4E8 slots (0..979 save pool, 980..999 overflow/save-restore, 1000..1255 fixed pool)
    InitialTransform initTransforms[1256]; // +0x1C388: 0x4E8 * 0x1C = 0x8960 bytes
    int32_t          roomHeads[175];       // +0x24CE8: per-room singly-linked list heads (-1 = empty)
    int32_t          freeHeadSave;         // +0x24FA4: free list head for saveable pool (0..979 / 0x3D3)
    int32_t          freeHeadFixed;        // +0x24FA8: free list head for non-saved locfix pool (1000..1255)
    int32_t          playerInfo[5];        // +0x24FAC..+0x24FBF: Rebecca/Billy current room & arrange IDs (saved at 0x4116CC..0x4116FC)
    int32_t          savedCount;           // +0x24FC0: dynamic overflow threshold (0x3D4 = 980; 980..999 used at 0x410880)
    uint32_t         footerRooms[10];      // +0x24FC4: demo/mode >= 4 room list from Loc2Footer
    uint32_t         footerCount;          // +0x24FEC
    uint32_t         mode;                 // +0x24FF0: current mode (0..5)
    uint32_t         leechHunterVariant;   // +0x24FF4: 0..4 (loctbl0300..loctbl0304)
};
```

* **Save-file serialization (`0x4115D0` / `0x4103E0`)**: Copies the first **1,000 (`0x3E8`)** `ArrangeNode` records (`0..999`, covering main pool `0..979` + overflow `980..999`), all 175 `roomHeads[0xAF]`, `freeHeadSave`, player/partner IDs (`+0x24FAC..+0x24FBC`), and `leechHunterVariant` (`+0x24FF4`). Fixed obstacle slots `1000..1255` (`locfix00`) are reloaded from disk instead of saved.
* **Unit linkage**: `sArrange::spawnUnit` (`0x410BB0`) stores the `sArrange` slot index (`0..1255`) inside the spawned `uUnit` / `uEnemy` via `0x5295C0` (`[uEnemy + 0xFF0]`; read by `0x526510`, `-1` for dynamic spawns).

### Key executable addresses (Jan 28 2025 build)

| Address | Symbol / Purpose | Notes |
|---|---|---|
| `[0x00DCC010]` | `sArrange*` | Global spawn table singleton (`0x24FF8` bytes) |
| `[0x00DCC014]` | `sFlagManager*` | Global flag manager (`0x312+n` EnemyFlag, `0x612+n` ActFlag, `0x712+n` DisplayFlag) |
| `[0x00DCC0D0]` | `sGameChara*` | Unit & character resource manager (`requestResource` `0x5203D0`, `create` `0x51FA40`) |
| `[0x00DCDC78]` | `sEnemy*` | Enemy manager singleton (7 × 20-slot pools at `+0x4B0..+0xC30`) |
| `[0x00DD20A0]` | `sSound*` | Sound manager singleton (enemy SE slot `6` at `+0x1EFC..+0x1F04`) |
| `0x00CD57D8` | `.bes2` opcode table | 312 × 12-byte `{handler, sigPtr, namePtr}` entries |
| `0x00D79E78` | `Enemy_Life_tbl[26]` | 26 pointers to `u16[16]` HP rows (`0x20`-byte tier stride) |
| `0x00D98720` | `roomNames[175]` | Room index `0..174` (`0..0xAE`) -> ASCII name (`"tr00"`..`"pl21"`) |
| `0x00DB4120` | `EnemySeMap[36]` | 36 × `{i32 charaId, i32 bankId}` entries (`0xDB4120..0xDB423F`) |
| `0x00DB5168` | `SEBankSoundPaths[300]` | `sound\se\...` bank paths (`11..29` = enemy banks) |
| `0x00DB5658` | `SEBankArcPaths[300]` | `arc\sound\se\...` archive paths (`11..29` = enemy banks) |
| `0x0040EB50` | `rArrange::load` | Parses `.loc2` into room map of `0x54`-byte `rArrangeEntry` vectors |
| `0x0040EF00` | `rArrange::save` | Serializes `rArrange` back to `.loc2` binary stream |
| `0x0040F580` | `convertCharaRot` | Euler conversion for enemies (`0x10..0x6F`, excl. `0x3B`) & players |
| `0x0040F830` | `convertObjRot` | Euler conversion for obstacles/items/`0x03`/`0x07`/`0x3B` |
| `0x004103E0` | `sArrange::loadFromSave` | Deserializes 1,000 `ArrangeNode`s + metadata from save buffer |
| `0x004107B0` | `sArrange::reloadOnLoadGame` | Reloads `.loc2` + `locfix00` and restores saved state |
| `0x004109F0` | `sArrange::createForFlag` | Spawns room records gated by `enemyFlag` when flag turns `1` |
| `0x00410BB0` | `sArrange::spawnUnit` | Instantiates unit from `ArrangeNode`, checks `type`, `isDead`, `enemyFlag`, `displayFlag` |
| `0x00411190` | `sArrange::requestLoad` | Selects `loctbl0X00` / `loctbl030X` + `locfix00` for mode `0..5` |
| `0x004115D0` | `sArrange::saveToSave` | Serializes first 1,000 `ArrangeNode`s + `roomHeads` to save buffer |
| `0x00411720` | `sArrange::preloadForFlag` | Preloads resources (+ `0x35` for `0x3C`) when an `enemyFlag` is set |
| `0x00411A70` | `sArrange::preloadRoom` | Preloads all active `sArrange` record resources (+ `0x35` for `0x3C`) for a room |
| `0x00411EC0` | `sArrange::removeGroup` | Removes active enemies/objects when `SetEnemyFlag(n, 0)` runs |
| `0x00412110` | `sArrange::initTable` | Populates `sArrange.nodes` from `rArrange`, swaps/converts fields & rotations |
| `0x00412C30` | `sArrange::saveRoomState` | Saves unit room-local pos, rot, `state` (`+0x67C8`), HP, and `isDead` on room exit |
| `0x00414C70` | `cCharaResource::load` | Requests `.arc` (`arc\game\...`) and `.mod` (`model\...`), then `loadExtra` + `getDeps` |
| `0x00416FF0` | `charaIdToEmTblNo` | Maps `charaId` -> `Enemy_Life_tbl` index (`0..25`) via jump table `0x417120` |
| `0x004171A0` | `getEnemyLifeRow` | Returns `Enemy_Life_tbl[emTblNo] + param * 0x20` |
| `0x004CA860` | `calcEnemyHP` | Picks random `u16[16]` HP entry (`rng() & 0xF`) and applies `0.4f`/`1.0f`/`1.2f` |
| `0x004CC0F0` | `cCharaResourceEnemy::loadExtra` | Loads `motion\em\em%02x\em%02x` and `effect\epv\em\em%02x` using `vtable+0x28` |
| `0x004CC1E0` | `uEnemy::setInitState` | Stores initial/saved `state` into `[uEnemy + 0x67C8]` |
| `0x0051F570` | `sGameChara::attachResources` | Binds resource & loads enemy SE bank via `0x645790` + `0x647E60` (`0x51F670..0x51F6AE`) |
| `0x0051FA40` | `sGameChara::create` | Creates `uUnit`/`uEnemy` (DTI `0x80000000 \| type`), enforces 90-slot limits |
| `0x005203D0` | `sGameChara::requestResource` | Creates `cCharaResourceEnemyXX` (`0x81000000 \| type`) and recursive deps |
| `0x0061FF70` | `mapRoomId` | Resolves `.loc2` `roomId` via `[0xDCFFFC]+0x28` alias map |
| `0x00645790` | `sSound::requestEnemySEBank` | Queues enemy SE bank into slot `6` (`0xDB4120`) |
| `0x00647560` | `sSound::invalidateSlot` | Unloads (`0x64B970`) conflicting bank when slot is reassigned |
| `0x00647E60` | `sSound::commitBankRequests` | Commits queued bank loads into `[sSound + 0x6CC/+0x21C]` |

---

## What changing an enemy's type requires

### 1. Model, motion, and effect `.arc`s (`nativePC/arc/game/em/`) — **Automatic**

No manual `.arc` or `.bscn` preloading changes are needed when changing an enemy's `type` in `.loc2`:

1. On room entry, `sArrange::preloadRoom` (`0x411A70`) — or `sArrange::preloadForFlag` (`0x411720`) when a `.bes2` script turns an `enemyFlag` on — iterates active records in the room and calls `sGameChara::requestResource(type, subId, 0)` (`0x5203D0`).
2. `0x5203D0` instantiates `cCharaResourceEnemyXX` (`DTI = 0x81000000 | type`) and invokes `cCharaResource::load` (`0x414C70`):
   * Loads `arc\game\em\em%02x\em%02x.arc` and `model\em\em%02x\em%02x.mod` (`0x4C0DF0` substitutes `em\em%02x\em%02x00` for `0x46` and `0x47`).
   * Calls `cCharaResourceEnemy::loadExtra` (`0x4CC0F0`) to load `motion\em\em%02x\em%02x` (`.lmt`) and `effect\epv\em\em%02x` (`.epv`) using the class `getMotId` (`vtable+0x28`): all zombies (`0x10..0x1A, 0x50..0x6B`) resolve to `0x10` (`em10`), Proto-Tyrant 2 (`0x38`) resolves to `0x37` (`em37`), and Mimicry Marcus (`0x43`) uses `em44` motions.
3. Recursive child dependencies are also preloaded automatically:
   * `cCharaResource::load` invokes `vtable+0x24` (`getDeps`), populated into `this+0x1AD4` and queued by `0x5204D4..0x5204FB`: `0x3A` / `0x3E` preload `0x3B` (Rebecca's active outfit), and `0x43` preloads `0x41`, `0x44`, `0x45`.
   * Both `0x411D47` (`preloadRoom`) and `0x41199B` (`preloadForFlag`) explicitly preload `0x35` (Small Bat) whenever `type == 0x3C` (Infected Bat).

> [!WARNING]
> **`0x3E` (`em3e.arc`) has no model**: Inspecting `nativePC/arc/game/em/em3e/em3e.arc` confirms it contains only `motion\em\em3a\em3b` (214,232 bytes) and zero `.mod` files. Never emit `type = 0x3E` as a standalone spawn.

### 2. Enemy sound banks (`nativePC/arc/sound/se/enemy/`) — **Automatic, single-slot caveat!**

Enemy SE banks are **not** statically tied to rooms or `.bscn`. Every time `sGameChara::create` (`0x51FA40`) instantiates a unit whose `type` is in `0x10..0x6F` (excluding `0x3B`), `sGameChara::attachResources` (`0x51F570`, instructions `0x51F670..0x51F6AE`) maps `0x35 -> 0x3C` and calls:
1. `sSound::requestEnemySEBank(type)` (`0x645790`) — scans the 36-entry (`0x24`) table at `.data 0x00DB4120`:
2. `sSound::commitBankRequests()` (`0x647E60`) — loads `arc\sound\se\enemy\...` (`0xDB5658` via `0x64A270`) and `sound\se\enemy\...` (`0xDB5168` via `0x64A460`).

| `charaId` | Bank ID (`0xDB4120`) | SE archive (`0xDB5658`) | SE bank (`0xDB5168`) | Notes |
|---|---|---|---|---|
| `0x10`..`0x17`, `0x19`, `0x1A`, `0x50`, `0x51`, `0x5A`, `0x5B`, `0x65`, `0x6A`, `0x6B` | `19` (`0x13`) | `arc\sound\se\enemy\em10` | `sound\se\enemy\em10\em10` | All zombies (note unused `0x13`, `0x65` also listed) |
| `0x2A` | `11` (`0x0B`) | `arc\sound\se\enemy\em2a` | `sound\se\enemy\em2a\em2a` | Cerberus (`em2ab` / bank `12` in table) |
| `0x2B` | `13` (`0x0D`) | `arc\sound\se\enemy\em2b` | `sound\se\enemy\em2b\em2b` | Crow (`em2bb` / bank `14` in table) |
| `0x2C` | `15` (`0x0F`) | `arc\sound\se\enemy\em2c` | `sound\se\enemy\em2c\em2c` | Plague Crawler |
| `0x2F` | `16` (`0x10`) | `arc\sound\se\enemy\em2f` | `sound\se\enemy\em2f\em2f` | Hunter |
| `0x30` | `21` (`0x15`) | `arc\sound\se\enemy\em30` | `sound\se\enemy\em30\em30` | Lurker |
| `0x31` | `22` (`0x16`) | `arc\sound\se\enemy\em31` | `sound\se\enemy\em31\em31` | Stinger |
| `0x34` | `23` (`0x17`) | `arc\sound\se\enemy\em34` | `sound\se\enemy\em34\em34` | Giant Spider |
| `0x35`, `0x3C` | `18` (`0x12`) | `arc\sound\se\enemy\em3c` | `sound\se\enemy\em3c\em3c` | Small Bat remaps to `0x3C` at `0x51F695` |
| `0x37`, `0x38` | `24` (`0x18`) | `arc\sound\se\enemy\em37` | `sound\se\enemy\em37\em37` | Both Proto-Tyrants |
| `0x39` | `25` (`0x19`) | `arc\sound\se\enemy\em39` | `sound\se\enemy\em39\em39` | Eliminator |
| `0x3A` | `17` (`0x11`) | `arc\sound\se\enemy\em3a` | `sound\se\enemy\em3a\em3a` | Centurion |
| `0x40` | `26` (`0x1A`) | `arc\sound\se\enemy\em40` | `sound\se\enemy\em40\em40` | Leech |
| `0x41`, `0x43`, `0x44` | `27` (`0x1B`) | `arc\sound\se\enemy\em44` | `sound\se\enemy\em44\em44` | Mimicry Marcus & spawns |
| `0x46` | `28` (`0x1C`) | `arc\sound\se\enemy\em46` | `sound\se\enemy\em46\em46` | Queen Leech (Form 1) |
| `0x47` | `29` (`0x1D`) | `arc\sound\se\enemy\em47` | `sound\se\enemy\em47\em47` | Queen Leech (Form 2) |

*(Absent from `0xDB4120`: `0x2D`, `0x2E`, `0x3B`, `0x3E`, `0x42`, `0x45` — `0x645790` returns `-1` for these.)*

> [!WARNING]
> **Critical single-slot enemy SE bank caveat (`slot 6`)**: `sSound::requestEnemySEBank` (`0x645790`) hardcodes **bank slot `6`** (`[sSound + 0x1EFC..0x1F04]`, `minSlot = 6`, `maxSlot = 7`). Whenever a new enemy spawns with a different `bankId`, `sSound::commitBankRequests` (`0x647E60`) calls `0x647560(6)` -> `0x648A00` -> `0x647A10`, which **unloads (`0x64B970`)** the previous slot-`6` enemy bank!
> * Swapping **all** enemies in a room to a single new sound family works with audio automatically.
> * Mixing **two different SE families** in the same room causes the last-spawned family to evict the earlier family's SE bank (`sSound::playSE` at `0x644A00` -> `0x64A960` returns `-1`, muting the earlier family's sound effects unless patched at runtime).
> * **Seen in game** ([#81](https://github.com/biorand/re0/issues/81)): `tr07` with Eliminators (`em39`) and the fixed Edward (`em10`) live together. On room load only `arc\sound\se\enemy\em39.arc` was opened, and the game then probed `sound\se\enemy\em10\em10.srqr` about once a second for as long as the room was played, without loading `em10.arc`. The randomizer therefore keeps a room in the sound family of any kept record that spawns together with its replaceable records (only `tr07` in the vanilla data).

### 3. `param` (`+0x06`) HP-tier out-of-bounds pitfall

`calcEnemyHP` (`0x4CA860`) converts `charaId` to `emTblNo` via `0x416FF0` (`0x417120` jump table) and calls `getEnemyLifeRow(emTblNo, param)` (`0x4171A0`), indexing `Enemy_Life_tbl[emTblNo] + param * 0x20` (each tier is 16 `u16` values = `0x20` bytes; `calcEnemyHP` selects entry `rng() & 0xF` and multiplies by `0.4f` Easy / `1.0f` Normal / `1.2f` Hard).

Because `getEnemyLifeRow` does **not** bounds-check `param`, leaving `param = 1..3` from a zombie when swapping to a 1-tier enemy reads past that enemy's `0x20`-byte row into adjacent `.rdata` (next enemy's HP table, or past `emTblNo = 25` into ASCII strings):

| `emTblNo` | Mapped `charaId`(s) (`0x416FF0`) | `.rdata` row pointer (`0xD79E78`) | Byte size to next row | Valid `param` tiers | Vanilla `loctbl0100` `param` values |
|---:|---|---|---:|---:|---|
| `0` | Zombies (`0x10..0x1A, 0x50..0x6B`) + `0x33, 0x36, 0x3E, 0x3F` | `0x00CBBAE8` | `0x80` | **4** (`0..3`) | `0, 1, 2, 3` |
| `1` | `0x2A` (Cerberus) | `0x00CBBB68` | `0x20` | **1** (`0`) | `0` |
| `2` | `0x2B` (Crow) | `0x00CBBB88` | `0x20` | **1** (`0`) | `0` |
| `3` | `0x2C` (Plague Crawler) | `0x00CBBBA8` | `0x20` | **1** (`0`) | `0` |
| `4`, `5` | `0x2D`, `0x2E` (Unused) | `0x00CBBBC8`, `0x00CBBBE8` | `0x20` each | **1** (`0`) | — |
| `6` | `0x2F` (Hunter) | `0x00CBBC08` | `0x20` | **1** (`0`) | `0` |
| `7` | `0x30` (Lurker) | `0x00CBBC28` | `0x20` | **1** (`0`) | `0` |
| `8`, `9` | `0x31` (Stinger), `0x32` (Unused) | `0x00CBBC48` (shared) | `0x20` total | **1** (`0`) | `0` |
| `10` | `0x34` (Giant Spider) | `0x00CBBC68` | `0x20` | **1** (`0`) | `0` |
| `11` | `0x35` (Small Bat) | `0x00CBBC88` | `0x20` | **1** (`0`) | `0` |
| `12` | `0x37` (Proto-Tyrant 1st) | `0x00CBBCA8` | `0x40` | **2** (`0..1`) | `0` |
| `13` | `0x38` (Proto-Tyrant 2nd) | `0x00CBBCE8` | `0x20` | **1** (`0`) | `0` *(vanilla `0x0047570B` reads `emTblNo = 12` — see below)* |
| `14` | `0x39` (Eliminator) | `0x00CBBD08` | `0x80` | **4** (`0..3`) | `0` |
| `15` | `0x3A` (Centurion), `0x3B` | `0x00CBBD88` | `0x20` | **1** (`0`) | `0` |
| `16` | `0x3C` (Infected Bat) | `0x00CBBDA8` | `0x20` | **1** (`0`) | `0` |
| `17` | `0x3D` (Unused) | `0x00CBBDC8` | `0x20` | **1** (`0`) | — |
| `18..20` | `0x40, 0x41, 0x42` (Leech) | `0x00CBBDE8` (shared) | `0x20` total | **1** (`0`) | `0` |
| `21` | `0x43` (Mimicry Marcus) | `0x00CBBE08` | `0x40` | **2** (`0..1`) | `0, 1` |
| `22` | `0x44` (Mimicry companion) | `0x00CBBE48` | `0x40` | **2** (`0..1`) | — |
| `23` | `0x45` (Leech cluster) | `0x00CBBE88` | `0x20` | **1** (`0`) | — |
| `24` | `0x46` (Queen Leech 1) | `0x00CBBEA8` | `0x20` | **1** (`0`) | `0` |
| `25` | `0x47` (Queen Leech 2) | `0x00CBBEC8` | `0x20` (before `.rdata` strings) | **1** (`0`) | `0` |

**Always reset `param = 0`** (or clamp to the target's valid tier count) when changing an enemy's type.

#### HP values per tier (`Enemy_Life_tbl`, Jan 28 2025, static read)

Each tier row is 16 `u16` HP values; `calcEnemyHP` picks one with `rng() & 0xF` and then applies the difficulty multiplier. Values read from the rows listed above (mean in brackets):

| Family (`emTblNo`) | Tier 0 | Tier 1 | Tier 2 | Tier 3 |
|---|---|---|---|---|
| Zombies (`0`) | 85–118 (99) | 60–85 (70) | 150 (150) | 20–31 (25) |
| Cerberus (`1`) | 30–40 (36) | — | — | — |
| Crow (`2`) | 1 | — | — | — |
| Plague Crawler (`3`) | 110–150 (131) | — | — | — |
| Hunter (`6`) | 110–130 (119) | — | — | — |
| Lurker (`7`) | 100–130 (111) | — | — | — |
| Stinger (`8`) | 500 | — | — | — |
| Giant Spider (`10`) | 89–119 (102) | — | — | — |
| Small Bat (`11`) | 1 | — | — | — |
| Proto-Tyrant 1st (`12`) | 300 | 500 | — | — |
| Proto-Tyrant 2nd (`13`) | 300 | — | — | — |
| Eliminator (`14`) | 100–150 (125) | 300–360 (308) | 350–420 (359) | 400–480 (410) |
| Centurion (`15`) | 600 | — | — | — |
| Infected Bat (`16`) | 600 | — | — | — |
| Leech (`18..20`) | 1 | — | — | — |
| Mimicry Marcus (`21`) | 300 | 200 | — | — |
| Queen Leech 1 (`24`) | 500 | — | — | — |
| Queen Leech 2 (`25`) | 500 | — | — | — |

So the zombie tiers are not ordered by strength (weakest to strongest: 3, 1, 0, 2). The campaign tables only use Eliminator tier 0; Leech Hunter uses tiers 1–2 (`dm03`/`dm0b`). The randomizer's `enemies/difficulty` option picks among the zombie tiers in that order and writes tier 0 for every other family.

#### Boss HP & `calcEnemyHP` callers (Jan 28 2025, static read)

Disassembling decrypted `.text` confirms **all 21 `calcEnemyHP` (`0x004CA860`) callers** and **all 4 `getEnemyLifeRow` (`0x004171A0`) callers**:

* **`calcEnemyHP(emTblNo, param)`** picks `u16` slot `rng() & 0xF`, multiplies by `0.4f` (Easy, `0x00CBD1B8`) / `1.0` (Normal, integer pass-through) / `1.2f` (Hard, `0x00CBD1BC`), clamps `<= 0` to `1`, and callers pass the result to `uUnit::setLife` (`0x00529310`, storing `int32` at `[this + 0x1030]`, read via `uUnit::getLife` `0x00522DF0`).
* **Standard enemies (`uEnemy*::init`)**: Zombies (`0x00420D7E`), Cerberus (`0x004D785A` via `charaIdToEmTblNo` `0x004CA820`), Crow (`0x0043914E`), Plague Crawler (`0x0044356E`), Hunter (`0x0044D6A6`), Lurker (`0x004539A6`), Giant Spider (`0x00461002`), Small Bat (`0x0046CF46`), Eliminator (`0x00480A5A`), Leech (`0x0049F688`), Mimicry Marcus (`0x004B0ACC`, `0x004B0ADF` for split HP `[edi+0x6AB4]`, and `0x004B085A`). `uEnemy44` (`0x00CBBE48`) and `uEnemy45` (`0x00CBBE88`) have zero callers of `calcEnemyHP` or `getEnemyLifeRow`.
* **Stinger (`0x31`, `emTblNo = 8`, `0x00CBBC48`)**: `uEnemy31::init` (`0x0045B2A1`) calls `calcEnemyHP(8, param)`. No hardcoded HP override (`[esi+0x6A20] = 200` is a separate state counter). Note `emTblNo = 9` (`0x32`, unused) shares `0x00CBBC48`.
* **Centurion (`0x3A`, `emTblNo = 15`, `0x00CBBD88`)**: `uEnemy3a::init` (`0x00487C39`) calls `calcEnemyHP(15, param)` and caches initial `getLife()` into `[esi+0x6CC8]`.
* **Infected Bat (`0x3C`, `emTblNo = 16`, `0x00CBBDA8`)**: `uEnemy3c::init` (`0x0049157D`) calls `calcEnemyHP(16, param)`. Phase checks at `0x0049012D` (`0.7f * calcEnemyHP(16, 0)`, float `0x00CC03C0`) and `0x004903CA` (`0.3f * calcEnemyHP(16, 0)`, float `0x00CBFB38`) re-call `calcEnemyHP(16, 0)`, so all 16 slots of `0x00CBBDA8` should hold the same HP value when patched.
* **Proto-Tyrant 1st (`0x37`, `bt02`, `emTblNo = 12`, `0x00CBBCA8`) & Proto-Tyrant 2nd (`0x38`, `pl13`, `emTblNo = 13`, `0x00CBBCE8`)**:
  * `uEnemy38` (vtable `0x00CC5AE8`) inherits `uEnemy37::start` (`0x00475600`) and `uEnemy37::init` (`0x00475650`, vtable `+0x90`) from `uEnemy37` (`0x00CC08C0`).
  * `uEnemy37::start` (called during `sGameChara::create` at `0x0051FCD4` before `init`) already computes `[esi+0x67A0] = charaIdToEmTblNo(this)` (`12` for `0x37`, `13` for `0x38`).
  * **Vanilla bug**: `uEnemy37::init` at `0x0047570B` hardcodes `push 0x0C` (`6A 0C`) before `call 0x004CA860`, ignoring `[esi+0x67A0]`. Because both `bt02` and `pl13` have `param = 0` across `loctbl0000/0100/0200`, both fights read `emTblNo = 12` tier 0 (`0x00CBBCA8`, `300` HP) in vanilla and `0x00CBBCE8` (`emTblNo = 13`) is unused.
  * **Patch**: Replacing the 31-byte span `0x0047570B..0x0047572A` (`push 0x0C` through `ret 4` + 4 `0xCC` padding bytes) with `push dword ptr [esi+0x67A0]` (`FF B6 A0 67 00 00`) and shifting the epilogue +4 bytes into `0x00475726..0x00475729` (adjusting the two `rel32` calls by `-4`; zero branches target `0x00475700..0x0047572F`) makes Proto-Tyrant 2nd read `emTblNo = 13` (`0x00CBBCE8`).
* **Queen Leech Form 1 (`0x46`, `emTblNo = 24`, `0x00CBBEA8`)**: `uEnemy46::init` (`0x004BB3F7`) calls `calcEnemyHP(24, param)`. The 50% phase transition (`0x004B9D79`) reads `getEnemyLifeRow(24, 0)[0]` multiplied by difficulty (`0.4f`/`1.0f`/`1.2f` at `0x00CC3A48..0x00CC3A50`) and `0.5f` (`0x00CBA410`), so uniform 16 slots keep the threshold aligned with spawned HP.
* **Queen Leech Form 2 (`0x47`, `emTblNo = 25`, `0x00CBBEC8`)**: `uEnemy47::init` (`0x004C1F96`) calls `calcEnemyHP(25, param)` for Phase 1 HP. Phase 1 damage (`0x004C18DD`) clamps life to `>= 1` until `0x00583F6D` checks `getLife() <= 1` to advance to the roof-valve sequence (flag `0x179`, bit 6 `0x40` of `[edi+0x6A18]` at `0x004C4768`, with a separate valve-phase flinch accumulator `[edi+0x6A5C] > 100` at `0x004C4A6D`).

#### `Enemy_Life_tbl` patches verified in game ([#113](https://github.com/biorand/re0/issues/113), Jan 28 2025 exe)

Tested on Windows with a local loader build. The seeds were generated with every Health range pinned (`min = max`) so each family has a value you can recognise: zombie 211, Cerberus 77, Plague Crawler 222, Hunter 233, Giant Spider 255, Eliminator 266 (all four tiers), Stinger 777, Centurion 888, Infected Bat 1000, Proto-Tyrant 1st 444, Proto-Tyrant 2nd 555, Queen Leech 1 1234, Queen Leech 2 999. Each room was reached with the bot channel's `WarpRoom` from a new game, with invincibility on. Unit HP is the snapshot's `charas[].hp` (unit `+0x1030`), and the live table was read with `ReadProcessMemory`. Boss records gated by a flag were spawned by setting the flag with `SetFlag` before the warp (game flag = `0x312 + enemyFlag`, `0x612 + actFlag`, `0x712 + displayFlag`):

| Boss room | Flags set (`SetFlag` id) |
|---|---|
| `tr0b` (11) Stinger | act 14 (`1568`), display 14 (`1824`) |
| `sh1d` (65) Centurion | enemy 111 (`897`) |
| `ch01` (100) Infected Bat | enemy 83 (`869`) |
| `bt02` (134) Proto-Tyrant 1st | enemy/act/display 114 (`900`, `1666`, `1922`) |
| `pl13` (160) Proto-Tyrant 2nd | enemy/act/display 116 (`902`, `1668`, `1924`) |
| `pl17` (164) Queen Leech 1 | none |

**Loader.** With both switches on, `patches.dat` has 19 entries. The log shows `patch[0] 0x0047570B (31 bytes, .text): applied`, then 18 `.rdata` rows and `patches: applied all 19 patches`, with no expected-bytes mismatch. In memory, `0x0047570B` reads `FF B6 A0 67 00 00 E8 4A 51 05 00 …` and every row holds its pinned value in all 16 slots (and in every tier of the zombie, Proto-Tyrant 1st, Eliminator and Mimicry Marcus rows). A seed with both switches off has no `patches.dat` (`patches: no mod has a patches.dat`), and the table and `.text` keep their vanilla bytes.

**Spawned HP.** The game multiplies the table value and drops the fraction (`int(hp * 0.4)` on Easy, `int(hp * 1.2)` on Hard):

| Unit | Normal | Easy | Hard | Vanilla seed (Normal) |
|---|---|---|---|---|
| Zombie (tiers 0, 1 and 2) | 211 | 84 | 253 | tier 0: 94, 118; tier 1: 60, 68, 70; tier 2: 150 |
| Cerberus | 77 | 30 | 92 | 30, 40 |
| Plague Crawler | 222 | — | — | 120, 140, 150 |
| Hunter | 233 | — | — | 110, 120 |
| Giant Spider | 255 | 102 | 306 | 109, 119 |
| Eliminator | 266 | — | — | 150 |
| Stinger | 777 | 310 | 932 | 500 |
| Centurion | 888 | 355 | 1065 | 600 |
| Infected Bat | 1000 | 400 | 1200 | 600 |
| Proto-Tyrant 1st (`bt02`) | 444 | 177 | 532 | 300 |
| Proto-Tyrant 2nd (`pl13`) | 555 | 222 | 666 | 300 |
| Queen Leech 1 | 1234 | 493 | 1480 | 500 |
| Queen Leech 2 (`pl18`) | 999 | 399 | 1198 | 500 |

So the `0x0047570B` patch makes Proto-Tyrant 2nd read `emTblNo = 13` independently of the 1st. A health-off seed with `enemies/difficulty = Hard` gave tier-2 zombies 150 and tier-0 zombies 92 and 118 (`sh15`, `ch07`, `pl02`, `pl0b`, `pl15`), so the Zombie HP tiers still work when Health is off.

![Queen Leech in pl17](https://raw.githubusercontent.com/wiki/biorand/re0/images/enemy-hp/n-pl17.jpg)

**Infected Bat phases.** The 70% and 30% checks (`0x0049012D`, `0x004903CA`) compare `0.7f`/`0.3f * calcEnemyHP(16, 0)` with `getLife()`. When HP is below, they increment the bat's phase counter at unit **`+0x67C4`**. The checks run every frame, not only when the bat is hit, so writing HP is enough to trigger them. With 1000 HP on Normal (vanilla thresholds would be 420 and 180):

| HP written | `+0x67C4` |
|---|---|
| 1000, then 710 | 0 |
| 690 | 1 (the small-bat swarm starts) |
| 310 | 2 (the phase-1 step that ends when 8 small bats have spawned, not an HP check); stayed 2 for 5 s |
| 290 | 3 |

| HP 710 | HP 690 |
|---|---|
| ![bat at 710](https://raw.githubusercontent.com/wiki/biorand/re0/images/enemy-hp/p-phase-3c-710.jpg) | ![bat at 690](https://raw.githubusercontent.com/wiki/biorand/re0/images/enemy-hp/p-phase-3c-690.jpg) |

**Queen Leech Form 1, 50%.** The threshold is `(int)(getEnemyLifeRow(24, 0)[0] * difficulty * 0.5f)` (`0x004B9D79..0x004B9DF4`). When `getLife() <= threshold` and bit `0x20` of unit `+0x6CE8` is clear, it calls vtable `+0xFC` with `(1, 7, 0, 0)` (`0x004B9E1C..0x004B9E3C`). Unlike the bat, this check only runs on the damage path: writing 600 HP did nothing until she was shot. With 1234 HP on Normal (threshold 617; vanilla 250), handgun hits (5 HP each) from 640 to 622 did nothing. The hit that took her to **617** set `+0x6CE8` from `0x6` to `0x424` (bits `0x20` and `0x400`) and sub-state `+0x67A8` to 7. Unit fields seen: `+0x67A4` state 1, `+0x67A8` sub-state, `+0x67AC` step.

**Queen Leech Form 2 (`pl18`).** A debug warp to `pl18` from a new game crashes, because Billy is not in the party yet. With Billy, Form 2 spawns and the fight runs. Setup with the bot channel, from a new game in `tr07`, seed 11302 (Queen Leech 1 = 1234, Queen Leech 2 = 999, health/boss/random on, everything else default):

1. `SetInvincible 1`.
2. `WarpRoom 156 0` (`pl0f` entry 0). Its entry event, the plant rejoin, brings Billy into the party: the snapshot then shows `Billy.Present`, HP 250, and team mode 1. This is the same warp the loader's seed start uses (`kPartnerJoinRoom`, see [[Loader]]). Esc skips the short movie.
3. `WarpRoom 165 0` (`pl18` entry 0). No `SetFlag` is needed: the `0x47` record in `pl18` has no enemy, act or display flag.

Form 2 (`charas[]` id `0x47`) had **999** HP on Normal, **399** on Easy and **1198** on Hard, which is `int(999 * 0.4)` and `int(999 * 1.2)`. On Normal the partner AI kept shooting her (986, 972, ... 778 within 40 s), so HP goes down from the table value as expected. The control run was a new game warped straight to `pl18` with no Billy. Form 2 spawned with 999 HP, then the game exited about 4 s later, after it loaded `arc\sound\se\enemy\em47.arc`. So the earlier crash comes from the missing partner, not from the HP patch. Warping after Form 1 is killed does not help either, because Billy is still missing.

![Queen Leech Form 2 in pl18](https://raw.githubusercontent.com/wiki/biorand/re0/images/enemy-hp/n-pl18.jpg)

**Other things seen.** Enemy type edits only went into the Normal table (`loctbl0100`), so on Easy and Hard the rooms kept their vanilla enemy types (Easy `sh01` had zombies where Normal had Eliminators). Fixed in [#119](https://github.com/biorand/re0/issues/119), see [Difficulty tables](#difficulty-tables-easy-normal-hard-119). HP patches apply on every difficulty, because the HP table is not part of `loctbl`. Debug action `LoadSlot 0` from a new game crashed while it loaded `tr07`.

### 4. `state` (`+0x05`) and elevation compatibility

`state` is class-specific (`uEnemy::setInitState` `0x4CC1E0`). Observed vanilla values in `loctbl0100`:

| Enemy group | Vanilla `state` (`+0x05`) values in `loctbl0100` | Swap guidance |
|---|---|---|
| Zombies (`0x10..0x1A, 0x50..0x6B`) | `0x00..0x0F`, `0x45`, `0x64`, `0x80..0x90`, `0xC1`, `0xE1` | Reset to `0x00` (or desired zombie pose) when swapping; non-zombie states can select invalid animations/poses. |
| Cerberus (`0x2A`) | `0x04`, `0x07`, `0x08` | Reset to `0x00` when replacing a zombie/other enemy (vanilla states are scripted train jump/ambush poses). |
| Crow (`0x2B`), Plague Crawler (`0x2C`), Hunter (`0x2F`), Eliminator (`0x39`), Mimicry Marcus (`0x43`) | Crawlers/Hunters/Eliminators: `0x00..0x08`; Crows: `0x01, 0x03, 0x06`; Mimicry: `0x00..0x02` | Reset to `0x00` for neutral ground spawns; normalize `Y` to floor height when swapping Crows (`Y = 135..785`) into ground enemies. |
| Giant Spider (`0x34`) | `0x10` (ceiling), `0x20` (wall) | Adjust `Y` and reset `state = 0x00` if placing/removing ground vs wall/ceiling spawns. |
| Lurker (`0x30`), Small Bat (`0x35`), Stinger (`0x31`), Proto-Tyrants (`0x37/0x38`), Centurion (`0x3A`), Infected Bat (`0x3C`), Leech (`0x40`), Queen Leech 2 (`0x47`) | Lurker/Stinger/Tyrants/Centurion/Bat/QL2: `0x00`; Leech: `0x00, 0x06..0x08` | Use `0x00` (check water rooms for `0x30` Lurker and flying `Y` for `0x35` Small Bat). |
| Queen Leech 1 (`0x46`) | `0x01` | Keep `state = 0x01` if placed directly. |

### 5. `.bes2` script coupling

Both **`EnemyDeathTypeAll` (`0x0B2`, `U1U1`)** and trigger **`cond = 25` (`0x00565DF0`)** evaluate **true** when no record of `(type, subId)` is alive or dying in the room (returning false only while a matching record is alive or dying). Changing that enemy's `type` causes the check or trigger to fire **immediately** when reached (stopping combat BGM or unlocking doors/shutters/progression early), whereas **`ObjPosSetOff` (`0x0F1`, `0x572CA0`)** hangs the script VM if no matching arrange record exists:

| Affected `.bes2` rooms (218 scanned) | Room ID (canonical) | `EnemyDeathTypeAll(type, subId)` check | Script role |
|---|---|---|---|
| `tr09` | `0x09` (9) | `(0x2A, 0)` | Cerberus combat BGM stop |
| `sh05`, `sh16`, `sh17`, `sh1b`, `ch0b`, `ch1b` | `0x29` (41), `0x3A` (58), `0x3B` (59), `0x3F` (63), `0x6E` (110), `0x7E` (126 → `0x6E` via `bgchange.bct2` flag `0xE9`) | `(0x43, 0)` | Mimicry Marcus combat BGM / event state |
| `sh13`, `sh26` | `0x37` (55), `0x4A` (74 → `0x37` via `bgchange.bct2` flag `0x98`) | `(0x2B, 0)` | Crow combat BGM stop |
| `dm08` | `0x5E` (94) | `(0x2C, 0)`, `(0x2D, 0)`, `(0x2E, 0)` | Plague Crawler encounter check |
| `ch01`, `ch11`, `ch1f` | `0x64` (100), `0x74` (116 → `0x64` flag `0xD6`), `0x82` (130 → `0x64` flag `0xD5`) | `(0x3C, 0)` | Infected Bat boss progression / cutscene |
| `pl17` | `0xA4` (164) | `(0x46, 0)` | Queen Leech 1 boss progression (`Demo_Start`) |

* **Slot-based `EnemyDeath(slot)` (`0x0B1`)**: Used in `tr02`, `tr10`, `tr1b` (slot `2`) and `tr07`, `tr0b`, `tr16`, `tr1f` (slot `0`). Because `0x40FF00` checks the active unit by room slot order rather than `type`, swapping `type` preserves `EnemyDeath(slot)` as long as the room's entry ordering is preserved.
* **Trigger condition `cond = 25` (`0x00D97368[25] = 0x00565DF0`, `param1 = enemyType`, `param2 = subId`) & `ObjPosSetOff`**: Scanning all `218` `.bes2` scripts finds `18` triggers using `cond = 25` (`14` canonical rooms + `4` `bgchange` variants). Ten overlap `EnemyDeathTypeAll`, while the remaining scripts do **not** execute opcode `0x0B2`:
  * **`dm0a`** (`T08`/`T09`, `0x2F` Hunter): **freezes the game** (not just a softlock) if even one of the two `0x2F` Hunters is swapped. When the locker button (`T08`) is pressed, `dm0a` executes **`ObjPosSetOff(0x2F, 0, idx, ...)`** (`0x572CA0`) four times (`0x03FA`, `0x0414`, `0x04A4`, `0x04BE`; `idx` `0` and `1`) to drop the two Hunters from the cages onto the floor. `0x572CA0` looks up the arrange record by `(type, subId, index)`; if no record matches, it returns `1` without advancing the PC, so the script dispatch loop (`0x5835A0`, `do { r = dispatch(); } while (r == 1);`) executes `0x03FA` forever (even swapping a single Hunter leaves `idx 1` unmatched). `dm0a` `T09` (`cond = 25`, `0x565DF0`) also checks `Flag 205` & `!Flag 206` to set **`Flag 206 = 1`** (opening `T17` shutters and unlocking `T14`–`T16` cameras) and clear `SetBGMFlag(24, 0)`, which would otherwise fire immediately on `Flag 205 = 1`, except the `T08` freeze happens first (`biorand/re0#63` — keep `dm0a` `0x2F` fixed).
  * **`pl14` / `pl1e`** (`T07`, `param1 = 0x2C` Plague Crawler): checks `ResFlag(261)` & `GetBGMFlag(36)` and clears `SetBGMFlag(52, 0)` / `SetBGMFlag(36, 0)`. Swapping `0x2C` makes `T07` (`cond = 25`) fire **immediately** as soon as it is reached, stopping combat BGM early (`biorand/re0#63`).
  * `tr07` / `tr1f` (`T09`, `param1 = 0x14` Edward): checks `GetEnemyFlag(31)` and clears `SetBGMFlag(42, 0)` / sets `ActFlag(31, 1)` (already kept fixed).
  * `sh04` (`T11`, `param1 = 0x43`), `pl04` (`T07`, `param1 = 0x43`), `pl13` (`T06`, `param1 = 0x38`): already excluded (`SpecialCreature` / `Boss`).
  * By contrast, `cond = 38` (used in `tr06` `T09`/`T10`/`T11` slots `0..2` and `bt02` `T07`/`T08`) is slot-based / type-agnostic.
* See also [[Enemy IDs#5-room-script-bes2-dependencies]] for geometry/navigation (`*e.sbc` / `mEnemyPassPoint`) notes.

### 6. Unit and pool limits

* **`sGameChara` (`[0xDCC0D0]`)**: Maximum **90 (`0x5A`)** simultaneous character/unit instances (`0x51FE90`), with headroom reservations checked in `sGameChara::create` (`0x51FA40`: `35` reserved slots for general units, `31` for items/projectiles/players, `25` for demo actors; `0x41` and `0x45` reserve up to `15` additional free slots).
* **`sEnemy` (`[0xDCDC78]`)**: **7 family pools × 20 slots (`0x14`)** = 140 max handles (`+0x4B0` Zombies, `+0x5F0` Cerberus `0x2A`, `+0x730` Stinger `0x31`, `+0x870` Crow `0x2B`, `+0x9B0` Plague Crawler `0x2C`, `+0xAF0` Giant Spider `0x34`, `+0xC30` Lurker `0x30`). Never turn a 30-Leech swarm (`0x40` in `pl09`, `pl0e`) into 30 pooled enemies.
* **`sArrange` (`[0xDCC010]`)**: **980** persistent save slots (`0..979`), **20** overflow slots (`980..999`), and **256** non-saved fixed slots (`1000..1255`).
* **Measured in game** ([#102](https://github.com/biorand/re0/issues/102), see [[Enemy Count]]): a room stops creating enemies at about 53 (59 live units in `sh00`) and skips its remaining records, `locfix00` objects included. 45 Cerberus or 45 Plague Crawlers in one room make the game exit while the room loads; 24 of each, 50 Eliminators and 53 zombies or Hunters load fine.
* **Saves and added records**: `loadFromSave` (`0x4103E0`) restores all 1,000 nodes, `roomHeads` and the initial record count (`+0x24FAC`) from the save; only the spawn poses (`+0x1C388`, `0x410E90`) are rebuilt from the installed table. Details in [[Enemy Count#what-shifting-save-slots-actually-breaks]].
* **Rule for added records** ([#102](https://github.com/biorand/re0/issues/102), option A): the randomizer no longer keeps "records are never added". Enemy records may be appended at the end of a room's block in `loctbl0100` (never inserted or moved), so existing records keep their room index. The caps the enemy count option applies (16 added per room, 20 pooled per room, 53 records with `locfix00` per room, 880 records per table) are in [[Graph Design#enemy-count]].

---

## C# implementation (`biorand/biohazard-utils`)

Enemy placement read/write support is built on top of `IntelOrca.Biohazard.Mt.Arrange` ([`biorand/biohazard-utils#12`](https://github.com/biorand/biohazard-utils/pull/12) and [`biorand/biohazard-utils#15`](https://github.com/biorand/biohazard-utils/pull/15), `re0` branch):

* **Typed enemy properties** on `ArrangeEntry` and `ArrangeBuilderEntry`: `EnemySubId`, `EnemyFlag`, `ActFlag`, `DisplayFlag`, `EnemyState`, `EnemyParam` / `EnemyHpTier`, plus `LocTbl.Campaign` (`Easy`, `Normal`, `Hard`) and `ArrangeEntityType.InternalEnemies` (`0x3B`, `0x3E`, `0x41`, `0x42`, `0x44`, `0x45`).
* **Safe enemy construction & swapping**: `ArrangeBuilderEntry.CreateEnemy(...)` and `ArrangeBuilderEntry.SetEnemyType(newType, floorY, preserveState)` reject non-placeable / no-model classes (including `0x3E`), reset `EnemySubId = 0`, clamp `EnemyParam` to `HpTierCount` (preserving valid tiers while preventing `Enemy_Life_tbl` OOB reads), reset `EnemyState` to the target default (`0x01` for `0x46`, `0x00` otherwise) unless `preserveState` is `true`, lift ground-to-elevated swaps by `DefaultElevationOffset`, and leave `Position.Y` unchanged on elevated-to-ground (`0x2B`, `0x34`, `0x35`, `0x3C`) swaps unless `floorY` is supplied (while preserving flags and transforms).
* **Compatibility metadata & `.bes2` script couplings**: `ArrangeEnemyInfo` and `ArrangeEnemyScriptCheck` expose all 38 `uEnemy*` classes (32 placeable, 25 randomizable, 19 standard randomizable, 7 bosses, 6 internal), `HpTierCount`, `SeFamily` / `CausesSeBankEviction` / `GetSameSeFamily`, `sEnemy` 20-slot pools, `ChildDependencyTypes`, `ArcPath` / `SeArcPath`, and all 22 rooms (16 canonical + 6 `bgchange.bct2` variants) with `.bes2` enemy-type script couplings (`ArrangeEnemyScriptCheckKind`: `EnemyDeathTypeAllOpcode` `0x0B2` across 14 rooms in `EnemyDeathTypeAllRooms`, `EnemyDeathTypeAllTrigger` `cond = 25` across 18 rooms in `EnemyDeathTypeAllTriggerRooms`, and `ObjPosSetOffOpcode` `0x0F1` in 1 room `dm0a` via `ObjPosSetOffEnemyRooms`) via `ArrangeEnemyInfo.ScriptChecks`, `HasScriptCheck`, and `GetScriptChecks`. `IntelOrca.Biohazard.Mt.EventScript` also names `EventScriptConditionType.EnemyDeathTypeAll` (`25`) and formats its `param1` entity type in hex in disassembled trigger tables.
