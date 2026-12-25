# Billy and Rebecca Splits

Verified breakdown of **Normal campaign** (`arrange\loctbl0100` + `arrange\locfix00`) story splits, rejoins, puzzle-forced traversal splits, character-only actions, co-op gates, item-transfer lockouts, dumbwaiters, and mapping to [Graph Design](Graph-Design.md) for **Resident Evil 0 HD Remaster**.

## 1. Build & Verification Scope

| Field | Value |
|-------|-------|
| Build | Steam **MasterRelease Jan 28 2025 16:45:59** (`re0hd.exe`, x86, image base `0x400000`, no ASLR) |
| Campaign Data | Normal (`nativePC/arc/arrange/loctbl.arc` -> `loctbl0100` + `locfix00`) |
| Script Verification | Static disassembly of all 109 Normal-campaign `.bes2` room scripts (`nativePC/event/*.bes2` verified identical to `nativePC/arc/scene/*.arc`: 218 comparisons, 0 differences), annotated with `msg_eng.arc` (`.gmd`), `maploc.arc` (room indices `0..174`), `re0hd.exe` opcode table (`0x00CD57D8`), and `.rdata` allowlists |
| Runtime Status | Static verification complete; in-game runtime verification pending |
| Co-op | Co-op action per split: [§8 Co-op policy](#8-co-op-policy) |

---

## 2. Engine Primitives

### `.bes2` Script Opcodes (`re0hd.exe` `0x00CD57D8`, 314 entries)

See [Room Script Format](Room-Script-Format.md) for the full opcode table (`0x000..0x139`) and trigger condition table (`0x00D97368`). Opcodes directly governing partner state, switching, timers, and forced splits:

| Opcode (Hex / Dec) | Name | Handler VA | Arguments / Semantics |
|--------------------|------|------------|-----------------------|
| `0x075` / `117` | `Sub_ReadyGetParam` | `0x568C20` | `U2S2` — prepare/inspect partner transfer state |
| `0x076` / `118` | `Sub_ReadySelect` | `0x568D30` | Open/trigger partner selection |
| `0x078` / `120` | `Sub_GetResult` | `0x568E30` | Read partner selection result |
| `0x079` / `121` | `Sub_GetItem` | `0x568EB0` | `U2U2` — retrieve item from partner/lift state |
| `0x07E` / `126` | `CharChange` | `0x5696C0` | Character switch |
| `0x07F` / `127` | `CharChangeNC` | `0x569750` | Character switch (no camera cut) |
| `0x080` / `128` | `CharChange2` | `0x5697D0` | Forced script character switch (used on splits) |
| `0x081` / `129` | `PlayerCheck` | `0x569C30` | Active character check (`0` = Rebecca, `1` = Billy) |
| `0x082` / `130` | `SubCheck` | `0x569CD0` | Partner presence check (`-1` if no partner) |
| `0x083` / `131` | `SubAreaCheck` | `0x569DA0` | Same-room partner check (`1` if partner is in the same room) |
| `0x084` / `132` | `TraceOff` | `0x569E80` | Disables AI partner following / leaves partner behind |
| `0x085` / `133` | `TraceOn` | `0x569F00` | Enables AI partner following |
| `0x086` / `134` | `TraceCheck` | `0x569F80` | Returns current follow (`Trace`) state |
| `0x090` / `144` | `TimeAttack` | `0x56AB70` | `S4S4` — countdown timer in 30 Hz ticks (`6300` = 3:30, `9000` = 5:00) |
| `0x091` / `145` | `TimeAttackEnd` | `0x56AC60` | Stops active `TimeAttack` timer |
| `0x094` / `148` | `SubMove` | `0x56AE20` | `U4` — moves/repositions partner entity |
| `0x0CE` / `206` | `SubDelete` | `0x56FDD0` | Removes partner entity from active party (`ch03` split) |
| `0x0D5` / `213` | `mes_blend` | `0x570800` | `U1U1` — displays partner message prompt |
| `0x11B` / `283` | `Alone` | `0x574DA0` | Solo timeout handler (called on `dm*`/`sh*` timer expiry in `T0`) |

### System Story Flags (`0x000 + flag`)

| Flag (Dec / Hex) | Meaning | Where Set (`= 1`) | Where Cleared (`= 0`) |
|------------------|---------|-------------------|-----------------------|
| `Flag 48` (`0x0030`) | Partner active / zapping enabled | `tr0f` T4, `sh1d` T9, `dm05` T5, `pl0f` T4 | Game start (`0`), `sh1d` T15, `dm02` T5, `ch03` T2 |
| `Flag 54` (`0x0036`) | Character switch locked | `tr00` T3, `sh1d` T15, `dm02` T5, `ch03` T2, `pl18` T2 | `tr00` T2, `sh1d` T9, `dm05` T5, `pl0f` T4 |
| `Flag 55` (`0x0037`) | Same-room physical separation (blocks in-room exchange) | Trigger `type=0x23` in 13 rooms (see §6) | Cleared on door exits or same-zone cuts |

### Pushable / Climbable Obstacle Permissions (`Loc2Record`, `0x40EB50`)

See [Executable](Executable.md) for the full `Loc2Record` struct layout in `arrange\locfix00`. For `uObstacle` records (`type == 0x70`), byte `b5` (`+0x05`) stores character interaction permissions:

| `b5` (`+0x05`) Bit | Meaning |
|--------------------|---------|
| `0x01` (`[R--]`) | Rebecca can push |
| `0x02` (`[-B-]`) | Billy can push |
| `0x04` (`[--C]`) | Climbable |
| `0x08` | Static prop |

All **13** non-static `uObstacle` (`type == 0x70`, `b5 & 0x07 != 0`) entries across `arrange\locfix00` (see [Room IDs](Room-IDs.md) for full stage tables):

| Room | Room ID | Kind (Model) | `b5` (`+0x05`) | Permissions | Notes |
|------|---------|--------------|---------------|-------------|-------|
| `sh09` | `45` | `0x02` (`na02`) | `0x07` | `[RBC]` | Pushable by either character, climbable |
| `sh0f` | `51` | `0x03` (`na03`) | `0x07` | `[RBC]` | Pushable by either character, climbable |
| `sh10` | `52` | `0x04` (`na04`) | `0x02` | `[-B-]` | **Billy-only** pushable bookshelf/block |
| `sh12` | `54` | `0x0c` (`na0c`) | `0x03` | `[RB-]` | Chess piece; both characters can push |
| `sh12` | `54` | `0x05` (`na05`) | `0x03` | `[RB-]` | Chess piece; both characters can push |
| `sh12` | `54` | `0x07` (`na07`) (×2) | `0x03` | `[RB-]` | Two chess pieces; both characters can push |
| `sh12` | `54` | `0x06` (`na06`) | `0x03` | `[RB-]` | Chess piece; both characters can push |
| `pl0c` | `153` | `0x58` (`na58`) | `0x04` | `[--C]` | Forklift pallet (climbable) |
| `pl0d` | `154` | `0x09` (`na09`) (×3) | `0x07` | `[RBC]` | Three crates; pushable by either character, climbable |
| `pl0d` | `154` | `0x0a` (`na0a`) | `0x06` | `[-BC]` | **Billy-only** pushable metal crate, climbable |

---

## 3. Story-Forced Splits & Rejoins (11 Events)

Ordered chronologically through the Normal campaign (see [Room IDs](Room-IDs.md) for every room index):

| # | Event | Room(s) | Verified Room ID | Trigger / Gate | Flags Changed | Script Sequence |
|---|-------|---------|------------------|----------------|---------------|-----------------|
| 1 | **Start (Solo Rebecca)** | `tr07` (Dining Car 1F) -> `tr08` | `tr07`: `7` (`0x07`), `tr08`: `8` | `tr07` T7; `tr08` T11/T13 | `Flag 48 = 0`, `Flag 63 = 1` (`tr07` T7); `Flag 85 = 1`, `Flag 64 = 0` (`tr08` T11/T13) | Rebecca starts solo (`Flag 48 = 0`). Meeting Billy in `tr08` sets `Flag 85 = 1` while `Flag 64 = 0` (partner control not yet active). |
| 2 | **Rejoin 1 (Train Partner Activation)** | `tr0f` (Dining Car 2F) | `15` (`0x0F`) | T4 | `Flag 98 = 1`, `Flag 48 = 1`, `Flag 64 = 1` | `PlayMovie 3/4`, `SubMove [0]`, `Flag 48 = 1`, `Flag 64 = 1`, `TraceOn`, `Demo_Start 26`, grants `Player's Manual 2` (item `151`). Zapping enabled. |
| 3 | **Forced Split 1 (Train Brake)** | `tr00` (Front Car) -> `tr0a` (Rear Deck) | `tr00`: `0` (`0x00`), `tr0a`: `10` (`0x0A`) | Gated by `tr02` T1 (`SubAreaCheck` + `TraceCheck`) & `tr01` T1 (`TraceOn`); starts in `tr00` T3; card in `tr0a` T4/T5 | `Flag 109` (`0` = Billy stays / Rebecca runs, `1` = Rebecca stays / Billy runs), `Flag 54 = 1`, `Flag 121 = 1`; `tr0a`: `Flag 112 = 1`, `Flag 113 = 1` | `tr00` T3 chooses who stays vs. runs, runs `CharChange2`, `TraceOff`, `Flag 54 = 1`, `Flag 121 = 1`, `TimeAttack [6300, 0]` (3:30). Runner uses `Magnetic Card` (`77`) in `tr0a` T4/T5 (`Flag 112 = 1`) -> sets `Flag 113 = 1` and `CharChange2` returns control to the front-car character for `tr00` T2. |
| 4 | **Rejoin 2 (Train Crash)** | `tr00` -> `sh1e` (Train Wreckage) | `tr00`: `0` (`0x00`), `sh1e`: `66` (`0x42`) | `tr00` T2 | `Flag 108 = 1`, `Flag 54 = 0` | `tr00` T2 sets `Flag 108 = 1`, calls `TimeAttackEnd`, `Flag 54 = 0`, `SubMove [0]`, `TraceOn`, `PlayMovie 7`, moving the party into `sh1e`. |
| 5 | **Forced Split 2 (Centurion)** | `sh1d` (Animal Culture Hall) | `65` (`0x41`) | `sh1d` T8 (Billy winch + `TraceOff`) -> T15 (`type=0x11 p1=0x44`, Rebecca takes `Facility Key` `68`) | `Flag 185 = 1` (T8), `Flag 178 = 1`, `Flag 48 = 0`, `Flag 54 = 1` | Billy operates winch (`T8`, `TraceOff`); when Rebecca takes `Facility Key` (`68`, `p1=0x44`) in `T15`, `Demo_Start 51`, `CharChange2` switches to Billy (`Flag 48 = 0`, `Flag 54 = 1`). |
| 6 | **Rejoin 3 (Centurion Dead)** | `sh1d` (Animal Culture Hall) | `65` (`0x41`) | `sh1d` T9 (`type=0x27 p1=0x3a`) | `Flag 177 = 1`, `Flag 48 = 1`, `Flag 54 = 0` | Centurion defeat triggers `Demo_Start 52`, `Flag 48 = 1`, `Flag 54 = 0`, `TraceOn`. |
| 7 | **Puzzle Split -> Forced Split 3 (Basement Air Vent & Trapdoor)** | `dm0b` (B1F Air Vent Room) -> `dm02` (B1F Torture Room) | `dm0b`: `97` (`0x61`), `dm02`: `88` (`0x58`) | `dm0b` T5 (`SubAreaCheck` -> `dm02`); `dm02` T5 (5-switch 70V panel, `PlayerCheck == 1` exits) | `dm0b` T5: `Flag 204 = 1`; `dm02` T5: `Flag 10 = 1`, `Flag 135 = 1`, `Flag 192 = 1`, `Flag 48 = 0`, `Flag 54 = 1`; `sh*`/`dm*` T1: `Flag 284 = 1` | `dm0b` T5 sets `Flag 204 = 1`, `CharChange2` to Rebecca, `TraceOff`, `door -> dm02`. Completing the 5-switch 70V panel in `dm02` T5 triggers `PlayMovie 17/18`, `Demo_Start 57`, `TraceOff`, `Flag 192 = 1`, `Flag 48 = 0`, `Flag 54 = 1`, `CharChange2` to Billy. All 42 `sh*`/`dm*` T1 (`0x0b p1=0xa p2=0x11c`) triggers activate `Flag 284 = 1` + `TimeAttack [9000, 1]` (5:00; `T0` calls `Alone`, `Demo_Start 63`, `GameOver`). |
| 8 | **Rejoin 4 (Basement Rescue)** | `dm05` (Basement 2F) | `91` (`0x5B`) | `dm05` T5 (`PlayerCheck == 0` exits) | `Flag 197 = 1`, `Flag 48 = 1`, `Flag 54 = 0` | Billy reaches `dm05` and rescues Rebecca (`T5`): `TimeAttackEnd`, `Demo_Start 59/61/62`, `PlayMovie 19/20`, `Flag 48 = 1`, `Flag 54 = 0`, `TraceOn`. |
| 9 | **Forced Split 4 (Cable Car Bridge Collapse — Long Solo Rebecca)** | `ch03` (Lab Cable Car Platform) | `102` (`0x66`) | `ch03` T2 (requires `Flag 216 = 1` + `SubAreaCheck`) | `Flag 217 = 1`, `Flag 239 = 1`, `Flag 48 = 0`, `Flag 54 = 1`; clears `Flag 23`, `Flag 216`, `Flag 224` | `Demo_Start 90`, `PlayMovie 21`, `PlayerCheck == 1 -> CharChange2` (forces Rebecca), `SubDelete` (deletes Billy entity from active party). Solo Rebecca traverses Lab (`ch03 -> ch05 -> ch0c`), Factory (`bt00..bt04`), and Treatment Plant (`pl00..pl0f`). |
| 10 | **Rejoin 5 (Treatment Plant Reunion)** | `pl0f` (B8F Bone Disposal Corridor) | `156` (`0x9C`) | `pl0f` T4 (entered via `pl10` T2 unlocking `Flag 407 = 1`) | `Flag 258 = 1`, `Flag 48 = 1`, `Flag 54 = 0` | `PlayMovie 31`, `Flag 48 = 1`, `Flag 54 = 0`, `TraceOn`. |
| 11 | **Forced Split 5 (Queen Leech Form 2)** | `pl18` (Surface Helipad) | `165` (`0xA5`) | Gated by `pl20` T4 (`SubAreaCheck` + `TraceOn`); fires in `pl18` T2 | `Flag 54 = 1`, `Flag 377 = 1`, `Flags 378..381` | `TimeAttack [9000, 0]`, `PlayerCheck == 0 -> CharChange2` (forces Billy), `Flag 54 = 1`, `Flag 377 = 1`. AI Rebecca turns the 4 roof shutter valves (`Flags 378..381`), calling `TimeAttackEnd` -> `PlayMovie 29/35`, `Demo_Start 130`. |

---

## 4. Puzzle-Forced `TraceOff` Splits

Even while both characters can zap freely (`Flag 48 = 1`, `Flag 54 = 0`), certain transitions and lifts call `TraceOff` to leave the partner behind:

| Room | Trigger | Mechanism & Result |
|------|---------|--------------------|
| `tr06` | T4 | `Hookshot` (`104`) grapple from `tr06` -> `tr0e`; calls `TraceOff` so partner stays in `tr06`. |
| `tr0e` | T2 | Drops down / sets `Flag 90 = 1`; leaves partner behind (`TraceOff`). |
| `tr11` (`17`) | T3 | Power cable drop (`Flag 92 = 1`) calls `TraceOff`. |
| `sh0e` (`50`) | T10 | 3F lift (`Flag 146 = 1`): calls `TraceOff` so operator stays behind. |
| `sh1a` | T6, T7, T12, T13 | Taking `Battery` (`94`) in the alcove sets `Flag 154 = 0` and `TraceOff` (door closes; Billy can also reset via `T7`). |
| `dm0a` | T6, T8, T15, T16 | Separates characters across zones with `TraceOff`. |
| `ch00` | T2 | Gate transition while `Flag 213 == 0` calls `TraceOff`. |
| `ch01` | T2 | `Hookshot` (`104`) grapple from `ch01` -> `ch02` calls `TraceOff`. |
| `ch0d` (`112`) | T2 | `Hookshot` (`104`) grapple from `ch0d` -> `ch0b` calls `TraceOff`. |
| `ch03` (`102`) | T3 | `Hookshot` (`104`) grapple from `ch03` -> `ch05` calls `TraceOff`. |
| `bt02` | T6 | 1-person lift (`mes[13]`): forces `TraceOff` if partner is present. |
| `pl01` | T7 | Platform lift calls `TraceOff` if partner is off the platform. |
| `pl0b` | T3 | Lift calls `TraceOff` if partner is off the platform. |
| `pl0b` -> `pl11` | `pl0b` T4 | **Rebecca-only** Gondola ride to `pl11` leaves partner behind (`TraceOff`). |
| `pl13` | T4 | Platform lift calls `TraceOff` if partner is off the platform. |

---

## 5. Character-Only Actions, Co-op Gates & Non-Restricted Myths

### Billy-Only Actions

| Action / Location | Room | Verified Room ID | Verification (Trigger / `Loc2` / Flags) | Notes |
|-------------------|------|------------------|---------------------------------------|-------|
| Use `Lighter` (`105`/`106` + `Lighter Fluid` `63`) | `sh0e` | `50` | `sh0e` T8, sets `Flag 33 = 1` | Personal item (`105`/`106`); Rebecca cannot hold/use Lighter. |
| Use `Lighter` (`105`/`106` + `Lighter Fluid` `63`) | `dm04` | `90` | `dm04` T16–21, sets `Flag 11 = 1` -> `dm07` | Must light in sequence to unlock `dm07`. |
| Push heavy bookshelf/block (`na04`) | `sh10` | `52` | `locfix00`: `type=0x70`, `kind=0x04`, `b5=0x02` (`[-B-]`) | Only `0x02` push bit set; Rebecca cannot push. |
| Push heavy metal crate (`na0a`) | `pl0d` | `154` | `locfix00`: `type=0x70`, `kind=0x0a`, `b5=0x06` (`[-BC]`) | Billy-only push; either character can climb (`0x04`). |
| Operate 3F lift winch | `sh0e` | `50` | `sh0e` T10 (`PlayerCheck`), sets `Flag 146 = 1` | Partner rides up; Billy stays at winch. |
| Play piano | `sh1a` | — | `sh1a` T5 (`PlayerCheck`) | Opens Battery alcove (`Flag 154 = 1`). |
| Operate Centurion room winch | `sh1d` | `65` (`0x41`) | `sh1d` T8 (`PlayerCheck`), `Flag 185 = 1`, `TraceOff` | Billy lowers cage for partner; `T15` then swaps control back to Billy. |
| Rescue Rebecca | `dm05` | `91` (`0x5B`) | `dm05` T5 (`PlayerCheck == 0` exits) | Scripted rescue ending Split 3 (`Flag 197 = 1`). |
| Solo Centurion fight | `sh1d` | `65` (`0x41`) | `sh1d` T15 -> T9 (`Flag 48 = 0`, `Flag 54 = 1`) | Control forced to Billy via `CharChange2`. |
| Solo Queen Leech Form 2 fight | `pl18` | `165` (`0xA5`) | `pl18` T2 (`Flag 54 = 1`, `Flag 377 = 1`) | Control forced to Billy via `CharChange2`. |
| Billy-specific closet inspect message | `tr0d` | — | `tr0d` (`mes[7]`) | Text branch only; not a progression gate. |

### Rebecca-Only Actions

| Action / Location | Room(s) | Verification (Trigger / Flags / Item IDs) | Notes |
|-------------------|---------|-------------------------------------------|-------|
| Herb mixing | Inventory (any room) | [Item IDs](Item-IDs.md): recipes `43..51` | Only Rebecca can combine herbs. |
| Collect Red Chemical via `Mixing Set` (`123`) | `ch04`, `ch06`, `pl02` | `ch04` T11, `ch06` T6, `pl02` T4 (`134`) | `Mixing Set` (`123`) is Rebecca's personal item. |
| Collect Blue Chemical via `Mixing Set` (`123`) | `pl10` | `pl10` T5 (`135`) | Yields Blue Chemical (`135`). |
| Collect Green Chemical via `Mixing Set` (`123`) | `sh0d`, `ch08` | `sh0d` T5, `ch08` (`107`) T6 (`136`) | Yields Green Chemical (`136`). |
| Chemical mixing recipes | Inventory (any room) | [Item IDs](Item-IDs.md): `137 + 117 -> 71`, `128 + 139 -> 140`, `129 + 140 -> 95` | `Empty Battery` (`129`) + `140` -> `Hi-Power Battery` (`95`). |
| Air Vent -> Torture Room | `dm0b` (`97`) -> `dm02` (`88`) | `dm0b` T5 (`SubAreaCheck`), `Flag 204 = 1`, `CharChange2` to Rebecca | Enters `dm02`. |
| 5-switch 70V panel | `dm02` (`88`) | `dm02` T5 (`PlayerCheck == 1` exits), `Flag 10 = 1`, `Flag 135 = 1`, `Flag 192 = 1` | Only Rebecca is inside `dm02` before the fall. |
| Ride Gondola | `pl0b` -> `pl11` | `pl0b` T4 | Solo segment or with `TraceOff` if partner present. |
| Boosted shelf climb (`Empty Battery` `129`) | `pl14` | `pl14` T4 | Co-op boost to reach `Empty Battery` (`129`). |
| Lab -> Factory -> Treatment Plant solo stretch | `ch03` (`102`) `..` `pl0f` (`156`) | `ch03` T2 (`SubDelete`), rejoined in `pl0f` T4 | Mandatory Rebecca-only stretch (`ch03 -> ch05 -> ch0c`, `bt00..bt04`, `pl00..pl0f`). |
| *Deduced passenger roles* (`sh0e` 3F lift, `sh1a` Battery alcove, `sh1d` cage `Facility Key` `68`) | `sh0e` (`50`), `sh1a`, `sh1d` (`65`) | Deduced from Billy-only operator `PlayerCheck` checks in `sh0e` T10, `sh1a` T5, `sh1d` T8/T15 | Billy remains at the winch (`sh0e`, `sh1d`) or piano (`sh1a`), so Rebecca enters / collects the item (`Battery` `94` in `sh1a` can be put back by Billy via `T7` to reset). |
| Rebecca-specific closet inspect messages | `tr0d` | `tr0d` (`mes[4..6]`) | Text branch only; not a progression gate. |

### Co-op (`together`) Gates Verified in Scripts (15 Locations)

| Room | Trigger(s) | Co-op Requirement |
|------|------------|-------------------|
| `tr02` | T1 | `SubAreaCheck` + `TraceCheck` before `tr00` Split 1 (`tr01` T1 forces `TraceOn`). |
| `tr0a` (`10`) | T2, T3, T8 | Train Brake rear card terminal coordination (`Magnetic Card` `77`). |
| `tr00` (`0`) | T3 | Front car brake trigger starts Split 1. |
| `sh0b` | T11, T12, T24 | Co-op two-character trigger sequence. |
| `sh0e` (`50`) | T10 | 3F lift winch (Billy) + passenger (Rebecca). |
| `sh1a` | T5, T6, T7 | Piano (`T5`) + `Battery` (`94`) alcove (`Flag 154`, `T6/T7`). |
| `sh1d` (`65`) | T8, T15, T17 | Centurion winch (`T8`) + cage `Facility Key` (`68`, `T15`). |
| `dm0b` (`97`) | T5 | `SubAreaCheck` required to send Rebecca into air vent (`-> dm02`). |
| `dm0a` | T6, T8 | Co-op trigger sequence across separated zones. |
| `ch00` | T2, T5, T11 | Co-op shutter/gate sequence while `Flag 213 == 0`. |
| `ch03` (`102`) | T2 | Cable Car boarding (`Flag 216 = 1` + `SubAreaCheck`) required to start Split 4. |
| `pl0c` (`153`) | T4, T6, T7 | Forklift room lift (`na58`): operator + passenger. |
| `pl14` | T4 | Co-op shelf boost for `Empty Battery` (`129`). |
| `pl17` | T2, T4, T5, T6, T7 | Co-op trigger sequence. |
| `pl20` | T4 | Gate/elevator before `pl18` requires `SubAreaCheck` + `TraceOn`. |

### Non-Restricted Actions (Verified Myths)

| Action | Room(s) | Script / `locfix00` Evidence | Reality |
|--------|---------|-------------------------------|---------|
| `Panel Opener` (`82`) & Train crawl space | `tr08` (`8`) -> `tr09` | No `PlayerCheck` in crawl or `Panel Opener` triggers | Either character can use `Panel Opener` (`82`) and crawl between `tr08` and `tr09`. |
| Roof power cable collapse | `tr11` (`17`) T3 | Only sets `Flag 92 = 1` and calls `TraceOff` | Either character can trigger `tr11` T3. |
| Pushable boxes / chess pieces / crates | `sh09` (`45`), `sh0f` (`51`), `sh12` (`54`), `pl0d` (`154`) | `locfix00`: `sh09` `na02` (`0x07`), `sh0f` `na03` (`0x07`), `sh12` 5 chess pieces (`0x03`), `pl0d` 3× `na09` (`0x07`) | Both Rebecca and Billy have the push bit (`0x01 \| 0x02`) on all of these; only `sh10` `na04` (`0x02`) and `pl0d` 1× `na0a` (`0x06`) are Billy-only. |
| Operating the Forklift controls | `pl0c` (`153`) | `scene_pl0c_eng[5]` string in `.gmd` is unused by character gating; script has no `PlayerCheck` restriction | Either character can operate the controls while a partner rides `na58`. |
| Operating the Floodgate Lever | `pl11` | No `PlayerCheck` on lever | Either character can pull the Floodgate Lever in `pl11`. |
| Shooting `Hookshot` (`104`) | `tr06`, `ch01`, `ch03` (`102`), `ch0d` (`112`) | No `PlayerCheck` in grapple triggers | Either character can carry and use `Hookshot` (`104`). |
| Animation-only `PlayerCheck` branches | `sh19`, `pl04`, `tr0b`, `ch01`, `ch0e` | `PlayerCheck` selects character-specific camera/reaction only | No item, door, or flag gating depends on which character triggers these. |

---

## 6. Item Transfer Restrictions & Dumbwaiters

### Direct Exchange & Floor Dropping Conditions

Direct inventory exchange between Billy and Rebecca requires all three conditions:
1. `SubAreaCheck == 1` (both characters are in the same room).
2. `Flag 48 == 1` (partner system active).
3. `Flag 55 == 0` (no same-room physical separation barrier active).

> [!WARNING]
> **Personal Items & `SubDelete` Lockout**: Personal items cannot be given, dropped, or placed in dumbwaiters: Rebecca's `Mixing Set` (`123`) and chemicals (`134..140`), and Billy's `Lighter` (`105`/`106`). During Split 4 (`ch03` T2 -> `pl0f` T4), `SubDelete` (`0x0CE`) removes Billy and **every item in his inventory** from active play until `pl0f`.

### Same-Room Physical Separation Barriers (`Flag 55`, `type=0x23`)

In rooms with separated zones, `type=0x23` camera/zone triggers set **`Flag 55 (0x0037) = 1`**, blocking same-room item exchange until cleared on door exits or same-zone cuts. Verified across **13 rooms**:

| Room | Trigger IDs (`type=0x23`) | Zone Masks |
|------|---------------------------|------------|
| `tr0c` | T12, T13 | `0x3`, `0xc` |
| `tr0e` | T10, T11 | `0x3`, `0xc` |
| `tr11` (`17`) | T9, T10 | `0x7`, `0x18` |
| `sh00` | T27 | `0x1a779` |
| `sh09` (`45`) | T19, T20 | `0x20ff`, `0x1f00` |
| `sh0e` (`50`) | T25, T26 | `0x3f`, `0x7c0` |
| `sh1a` | T12, T13 | `0x4f`, `0x30` |
| `dm0a` | T15, T16 | `0xe07`, `0x71f8` |
| `ch00` | T13, T14 | `0x47ff`, `0x3800` |
| `ch04` | T14, T15, T16 | `0x7`, `0x38`, `0x1c0` |
| `ch05` | T12, T13, T14 | `0x7`, `0x78`, `0x80` |
| `bt02` | T20–T24 | `0x7`, `0x18`, `0x7e0`, `0x3800`, `0xc000` |
| `pl01` | T14, T15 | `0x3f`, `0x7c0` |

### Dumbwaiter / Item-Lift Transfers & Allowlists

RE0 has two item lifts governed by fixed allowlists in `re0hd.exe` `.rdata` (see [Item IDs](Item-IDs.md) for item names). Each lift holds **1 item**, rejects all **2-slot items** (`0x00CE20C8`, showing `status_msg_22`), and rejects personal items:

| Lift | Connected Rooms | Scripts / Flags / `EventParam` | `.rdata` Allowlist VA | Allowed Item IDs | Key Exclusions |
|------|-----------------|--------------------------------|-----------------------|------------------|----------------|
| **Train Service Lift** | `tr08` (`8`) T8 <-> `tr11` (`17`) T5 | `Flag 84 (0x54)`, `EventParam 2/3` <-> `Flags 288/304` | `0x00CC6F20` | `36` IDs: `3,4`, ammo `31-38,40`, herbs/spray `42-53`, `55`, `57,58,64,65,75,77,103,107,113,114,122,125,141` | Excludes `Panel Opener` (`82`), `Briefcase` (`59-62`), `Lighter Fluid` (`63`), `Knife` (`2`), `Gas Tank` (`39`), `Hookshot` (`104`), and all 2-slot items (`0x00CE20C8`). |
| **Lab Item Chute** | `ch08` (`107`) T3 <-> `ch0d` (`112`) T3 | `Flag 227 (0xE3)`, `Flag 228 (0xE4)`, `EventParam 7/8` <-> `Flags 432/448` | `0x00CC7158` | `62` IDs: 1-slot weapons `2,3,4,10,14,17,19,22`, `26`, ammo `31-38,40,41`, herbs/spray `42-53`, `55`, keys `64-68,70-76,78,92,93,96,97,102,103,107,108,110-115,117,118,127,128,141` | Excludes `Battery`/`Empty`/`Hi-Power` (`94/95/129`), `Crank` (`86`), `Handle` (`87`), `Tablets` (`79-81`), `MO Disk` (`124`), `Iron Needle` (`126`), `Hookshot` (`104`), and all 2-slot items (`0x00CE20C8`). |

---

## 7. Mapping to [Graph Design](Graph-Design.md) Schema

### Character Join Nodes & `character(...)` Requirements

- **Character join rooms** (`characters.<name>.join`):
  - `characters.rebecca.join = "tr07"` (game start, `Flag 48 = 0`).
  - `characters.billy.join = "tr0f"` (`tr0f` T4 sets `Flag 48 = 1`, `Flag 64 = 1`; meeting Billy in `tr08` does not activate partner play).
- **`character(billy)` edges/items**: `sh0e` T8 & `dm04` T16–21 (`Lighter` `105`/`106` + `Lighter Fluid` `63`), `sh10` `na04` (`b5=0x02`), `pl0d` `na0a` (`b5=0x06`), `sh1a` T5 piano, `sh0e` T10 winch, `sh1d` T8/T15..T9 Centurion winch & fight, `dm05` T5 rescue, `pl18` T2 solo fight.
- **`character(rebecca)` edges/items**: herb mixing (`43..51`), all 6 chemical tanks (`sh0d`, `ch04`, `ch06`, `ch08`, `pl02`, `pl10`) & mixing (`137+117->71`, `128+139->140`, `129+140->95`), `dm0b` T5 -> `dm02` T5 vent & 70V panel, `pl0b` T4 -> `pl11` Gondola, `pl14` T4 shelf boost (`Empty Battery` `129`), deduced passenger roles (`sh0e` 3F lift, `sh1a` `Battery` `94` alcove, `sh1d` cage `Facility Key` `68`), and solo `ch03 -> ch05 -> ch0c -> bt00..bt04 -> pl00..pl0f`.
- **Do NOT tag with `character(...)`**: `tr08`/`tr09` crawl & `Panel Opener` (`82`), `tr11` roof drop, `sh09`/`sh0f`/`sh12`/`pl0d` (`na09`) pushables, `pl0c` forklift operator controls, `pl11` Floodgate Lever, and `Hookshot` (`104`) uses.

### Voluntary Solo Areas (`Flag 48 = 1`, `TraceOff`)

Where `Flag 48 = 1` and `TraceOff` splits characters voluntarily, items/progress can cross freely except where one-way doors, `TraceOff` barriers, or lift allowlists (`0x00CC6F20`, `0x00CC7158`) block transport:
- `tr06` (`T4` `Hookshot` -> `tr0e` -> `tr11` `T3`), `sh0e` 3F (`T10`), `sh1a` alcove (`T6` closes door until `T5`/`T7`), `dm0a` (`T6/T8`), `ch00` (`Flag 213 == 0`), `ch01` (`T2` `Hookshot` -> `ch02`), `ch0d` (`T2` `Hookshot` -> `ch0b`), `bt02` (`T6` `mes[13]`), `pl01`/`pl0b`/`pl13` platform lifts, `pl0b -> pl11` Gondola (`T4`).

### Story Splits in [Graph Design](Graph-Design.md) (`splits.<name>` & `together(split)`)

| Split Name | `from` | `requires` | Sides | Rejoin / `together(split)` | `Flag 54` |
|------------|--------|------------|-------|-----------------------------|-----------|
| `train_brake` | `tr00` (`T3`) | `room(tr02)` + `SubAreaCheck` | Front (`tr00`) / Rear (`tr00 -> tr0a`, `Magnetic Card` `77`) | `tr00` (`T2`) -> `sh1e` (`Flag 108 = 1`) | `1` |
| `centurion` | `sh1d` (`T8 -> T15`) | `character(billy)`, `character(rebecca)`, `item(68)` pickup | Billy (`sh1d` arena, `Flag 48 = 0`) / Rebecca (cage) | `sh1d` (`T9`, `Flag 177 = 1`) | `1` |
| `basement_trapdoor` | `dm0b` (`T5`) -> `dm02` (`T5`) | `SubAreaCheck` (`dm0b`), `character(rebecca)` (`dm02`) | Billy (`sh*`/`dm*` on 5:00 `TimeAttack`, `Flag 284 = 1`) / Rebecca (trapped in `dm05`) | `dm05` (`T5`, `Flag 197 = 1`) | `1` |
| `cable_car` | `ch03` (`T2`) | `Flag 216 = 1`, `SubAreaCheck`, `character(rebecca)` | Rebecca (`ch03 -> ch05 -> ch0c -> bt00..bt04 -> pl00..pl0f`) / Billy (`SubDelete`) | `pl0f` (`T4`, `Flag 258 = 1`) | `1` |
| `queen_leech_2` | `pl18` (`T2`) | `room(pl20)`, `SubAreaCheck` + `TraceOn` | Billy (`pl18`) / AI Rebecca (4 roof valves `Flags 378..381`) | Ending (`TimeAttackEnd`, `PlayMovie 29/35`) | `1` |

### Solo vs. Co-op Door Randomizer Considerations

- **Solo-compatible segments**: `tr07..tr0f`, `sh1d` Centurion arena (`Flag 48 = 0`), `dm02`, `dm05` timer run, `ch03 -> pl0f` (`SubDelete`), `pl18`.
- **Co-op-required gates**: `tr02/tr00/tr0a`, `sh0b`, `sh0e`, `sh1a`, `sh1d` (`T8/15/17`), `dm0b`, `dm0a`, `ch00`, `ch03` boarding, `pl0c`, `pl14`, `pl17`, `pl20`.
- **Lift allowlist constraints**: Do not assume any item outside `0x00CC6F20` (Train) or `0x00CC7158` (Lab) — or any 2-slot item (`0x00CE20C8`) — can cross between `tr08`/`tr11` or `ch08`/`ch0d` without carrying it manually.

### Schema Caveats for [Graph Design](Graph-Design.md)

> [!IMPORTANT]
> Two behaviors of RE0's engine require special handling in [Graph Design](Graph-Design.md):
> 1. **One-sided `SubDelete` split (`ch03 -> pl0f`)**: `ch03` T2 calls `SubDelete`, removing Billy and **all items he is carrying** until `pl0f` T4. The randomizer graph must ensure no item required anywhere in `ch03 -> pl0f` can be stranded inside Billy's inventory at `ch03` (or treat Billy's side as frozen/inaccessible across `cable_car`).
> 2. **`Hookshot` (`104`) spans across `cable_car` (`ch03 -> pl0f`)**: `Hookshot` (`104`, 2-slot) is used before `ch03` (`tr06 -> tr0e`, `ch01 -> ch02`) **and inside** the solo `ch03 -> pl0f` segment (`ch03 -> ch05`), as well as `ch0d -> ch0b`. Because `Hookshot` is 2-slot and excluded by both dumbwaiter allowlists (`0x00CC6F20`, `0x00CC7158`, `0x00CE20C8`), Rebecca must hold `Hookshot` (`104`) (or reach it on her side) when boarding `ch03`.

---

## 8. Co-op policy

Online co-op ([#139](https://github.com/biorand/re0/issues/139), M6) runs one PC per character. Each player keeps their own character, so every op that changes who is in play needs a co-op version. The table below is `SplitTable()` in `src/loader/src/enhanced/coop/story_sync.h`, generated from the code, and the code is the source to revise. The mechanism is in [Co-op Network#story-sync-design](Co-op-Network.md#story-sync-design).

* **Action**: what co-op does instead of the op. KeepOwn skips a character switch. Skip drops partner AI ops. PullOther warps the other player in (`SubMove`). BothPresent answers `SubAreaCheck` (and tr02 T1's `TraceCheck` gate) with "both players are in this room". NotFollowing answers the other `TraceCheck`s with 0: the other player never follows this PC's player through a door ([Co-op: partner checks](Co-op.md#partner-checks-tracecheck-at-the-doors-out-of-a-room-the-doors-into-tr08-dm02-t5-the-sweep-of-the-partner-checks-branch-t3coop-partner-checks)). SpectateBegin / SpectateEnd take a character out of play and put it back. HostTimer: the timer is the host's (`TimerSync`, [Co-op M8](Co-op.md#shared-countdown-timer-timersync-protocol-4)); the guest's timer shows the host's and never runs out, and the guest's own `TimeAttack` / `TimeAttackEnd` are sent to the host. EndBoth ends the game on both PCs.
* **Rebecca / Billy**: the role after the op. Play, Spectate (the character is out of play and its player watches the other one) or Wait (the character stays where the story leaves it). Empty = unchanged.
* **Until**: the split whose op ends the spectate or wait.
* **forces**: the character a `CharChange2` switches to in single-player. In co-op the script goes on only on that character's PC, and the other PC ends its copy of the script at the op.
* Rows with room `any` are the generic fallback for every other room.

**From the game (M6b, Jan 28 2025;** [Co-op#m6b-desync-after-the-join-direct-playback-splits-trades-pad-skip](Co-op.md#m6b-desync-after-the-join-direct-playback-splits-trades-pad-skip)**):**
* **A skipped `CharChange2` changes what `PlayerCheck` should say.** In single-player the script's later `PlayerCheck` sees the character that now has control (tr00 T3: the runner, which picks Demo 13 *Billy runs* or Demo 14 *Rebecca runs*). With KeepOwn each PC kept its own character, and the two PCs took different branches. The co-op glue now flips `PlayerCheck` in a thread whose character change it skipped.
* **First-entry demos are per character.** ch03 T6 (Flag 218) plays Demo 82 for Rebecca and Demo 81 for Billy (`PlayerCheck`). Both PCs now play their own version as one synced event (keyed by trigger and event number).
* ~~**tr00 T3's choice (`mes 1,0`, *Who will stay behind?*) shows on both PCs**, and each answer sets Flag 109 on its own PC. The host's answer should win (open).~~ (fixed in [Co-op M6c](Co-op.md#m6c-split-10-choice-authority-partner-only-triggers): the host answers, and since [M8](Co-op.md#a-choice-in-an-automatic-trigger-is-the-room-owners) the room owner answers a choice in an automatic trigger)
* **ch03 T2 is an Action trigger** (the door, cond 31): only the PC that opens it runs it. The other PC plays Demo 90 and Movie 21 directly and then runs the rest of T2, which ends on the Billy PC at `CharChange2`. `SubDelete` runs only on the Rebecca PC. The Billy PC hides its own Billy and controls Rebecca's unit, driven from the network, until pl0f T4.

**Corrections from the game (M6, Jan 28 2025;** [Co-op#m6-story](Co-op.md#m6-story)**):**
* **Billy joins in tr0f T05, T06 or T10, not T4.** T04 (type 14, zone 3) only sets Flag 98 and plays Movie 3 (Marcus). The join script (`0x02A3`) runs from whichever of these comes first: T05 (Marcus, enemy #0, is dead), T06 (Rebecca on the stairs, zone 4, with Flag 98 = 1) or T10 (her HP fell to 1..40 since T04). It sets **Flag 99** (the join flag; `FromFlags` uses 99, not 98), plays Movie 4, `SubMove 0`, `ChPosSet`, Flag 48, `TraceOn`, Flag 64 (the rooms become `tr21`/`tr1f`), Demo 26, `item_get 32,30`. The rows match tr0f with any trigger.
* **`SubMove` runs in co-op** whenever a partner unit exists. At the join it brings Billy's unit into the room for the first time (skipping it left no partner), and the network moves the puppet from the next frame on. PullOther still pulls the other player if it isn't in the room.
* In game: split 1 (the new-game spectate) and split 2 (the join) ran. ~~Splits 3–11 haven't run yet.~~ (done: every split ran in game by [Co-op M9](Co-op.md#m9-splits-5-6-7-and-11-timer-edge-cases-saving): 3 and 8 in M8, 4 in M7, 5–7 and 11 in M9, 9 and 10 in M6b/M6c; the Queen Leech and the valves in [M10](Co-op.md#m10-the-queen-leech-the-pl18-valves-and-the-ending-spectator-hand-off); all again with the roles swapped in [M11](Co-op.md#m11-role-swap-the-results-screen-and-the-clear-save-three-risks); 5, 6 and 11 again in both roles with a guest resync and rejoin in each, and a game over and Continue at split 5, in [Splits night 2](Co-op.md#splits-night-2-game-over-and-continue-at-the-splits-splits-5-6-and-11-in-both-roles-the-save-made-apart-15-dec-2026))

| Split | Room | Trigger | Op | Co-op action | Rebecca | Billy | Until | What |
|---|---|---|---|---|---|---|---|---|
| 1 PreJoin | `any` | any | `(new game / load)` | SpectateBegin | Play | Spectate | 2 TrainPartner | New game: the Billy player spectates Rebecca until Billy joins in tr0f (T5/T6/T10) |
| 2 TrainPartner | `tr0f` | any | `SubMove` | PullOther |  |  |  | Billy joins: his player's character is put next to Rebecca in tr0f |
| 2 TrainPartner | `tr0f` | any | `TraceOn` | SpectateEnd | Play | Play |  | Billy joins: the Billy player takes control of Billy (Flag 48 = 1) |
| 3 TrainBrake | `tr00` | T3 | `CharChange2` | KeepOwn | Play | Wait |  | Each keeps their own character: the runner (Flag 109 = 0: Rebecca) goes to tr0a, the other waits at the brake (roles swap if Flag 109 = 1) |
| 3 TrainBrake | `tr00` | T3 | `TraceOff` | Skip |  |  |  | No AI partner to leave behind |
| 3 TrainBrake | `tr00` | T3 | `TimeAttack` | HostTimer |  |  |  | 3:30 brake timer: the host's (TimerSync) |
| 3 TrainBrake | `tr0a` | T4 | `CharChange2` | KeepOwn | Play | Play |  | Card used (Flag 113): the waiting player is free; tr00 T2 runs on its own PC |
| 3 TrainBrake | `tr0a` | T5 | `CharChange2` | KeepOwn | Play | Play |  | Card used (Flag 113): the waiting player is free; tr00 T2 runs on its own PC |
| 4 TrainCrash | `tr00` | T2 | `TimeAttackEnd` | HostTimer |  |  |  | Stop the brake timer |
| 4 TrainCrash | `tr00` | T2 | `SubMove` | PullOther | Play | Play |  | Both players into tr00 before the crash movie |
| 4 TrainCrash | `tr00` | T2 | `TraceOn` | Skip | Play | Play |  | Rejoined |
| 5 Centurion | `sh1d` | T8 | `TraceOff` | Skip |  |  |  | Billy at the winch, Rebecca into the cage: both players walk there themselves |
| 5 Centurion | `sh1d` | T15 | `CharChange2` | KeepOwn | Spectate | Play | 6 CenturionDead | Rebecca is caged: her player spectates Billy's Centurion fight until T9 (forces Billy) |
| 6 CenturionDead | `sh1d` | T9 | `TraceOn` | SpectateEnd | Play | Play |  | Rebecca is free again |
| 7 BasementTrapdoor | `dm0b` | T5 | `SubAreaCheck` | BothPresent |  |  |  | Both players at the vent |
| 7 BasementTrapdoor | `dm0b` | T5 | `CharChange2` | KeepOwn |  |  |  | Only Rebecca enters the vent: the door runs on the Rebecca PC; on the Billy PC the script ends here (forces Rebecca) |
| 7 BasementTrapdoor | `dm0b` | T5 | `TraceOff` | Skip |  |  |  | No AI partner to leave behind |
| 7 BasementTrapdoor | `dm02` | T5 | `TraceOff` | Skip |  |  |  | No AI partner |
| 7 BasementTrapdoor | `dm02` | T5 | `CharChange2` | KeepOwn | Spectate | Play | 8 BasementRescue | Rebecca falls into dm05: her player spectates Billy's 5:00 run until dm05 T5 (forces Billy). On the Billy PC her unit stays parked below the floor with no AI; on hers the pauses T5 left are undone where its script ends ([Co-op, Splits night](Co-op.md#splits-night-the-basement-fall-the-cable-car-resync-with-the-players-apart-15-dec-2026)) |
| 8 BasementRescue | `dm05` | T5 | `TimeAttackEnd` | HostTimer |  |  |  | Stop the 5:00 timer |
| 8 BasementRescue | `dm05` | T5 | `TraceOn` | SpectateEnd | Play | Play |  | Rebecca is rescued |
| 9 CableCar | `ch03` | T2 | `SubAreaCheck` | BothPresent |  |  |  | Both players on the cable car |
| 9 CableCar | `ch03` | T2 | `CharChange2` | KeepOwn |  |  |  | Rebecca goes on; on the Billy PC the script ends here (forces Rebecca) |
| 9 CableCar | `ch03` | T2 | `SubDelete` | SpectateBegin | Play | Spectate | 10 PlantReunion | Billy is gone (with his bag) until pl0f T4: the Billy player spectates Rebecca from ch03 through bt00..bt04 and pl00..pl0f |
| 10 PlantReunion | `pl0f` | T4 | `TraceOn` | SpectateEnd | Play | Play |  | Billy is back: the Billy PC (already in pl0f, following Rebecca) puts him back in play next to her |
| 11 QueenLeech2 | `pl20` | T4 | `SubAreaCheck` | BothPresent |  |  |  | Both players to the lift |
| 11 QueenLeech2 | `pl20` | T4 | `TraceOn` | Skip |  |  |  | No AI partner to call |
| 11 QueenLeech2 | `pl18` | T2 | `TimeAttack` | HostTimer |  |  |  | 5:00 timer: the host's (TimerSync) |
| 11 QueenLeech2 | `pl18` | T2 | `CharChange2` | KeepOwn | Play | Play |  | Each keeps their own character: Billy fights, the Rebecca player turns the 4 valves (the AI's job in single-player) |
| PuzzleTraceOff | `tr06` | T4 | `TraceOff` | Skip |  |  |  | Hookshot to tr0e |
| PuzzleTraceOff | `tr0e` | T2 | `TraceOff` | Skip |  |  |  | Floor drop |
| PuzzleTraceOff | `tr11` | T3 | `TraceOff` | Skip |  |  |  | Power cable drop |
| PuzzleTraceOff | `sh0e` | T10 | `TraceOff` | Skip |  |  |  | 3F lift: the operator stays |
| PuzzleTraceOff | `sh1a` | any | `TraceOff` | Skip |  |  |  | Battery alcove (T6/T7/T12/T13) |
| PuzzleTraceOff | `dm0a` | any | `TraceOff` | Skip |  |  |  | Zones (T6/T8/T15/T16) |
| PuzzleTraceOff | `ch00` | T2 | `TraceOff` | Skip |  |  |  | Gate while Flag 213 = 0 |
| PuzzleTraceOff | `ch01` | T2 | `TraceOff` | Skip |  |  |  | Hookshot to ch02 |
| PuzzleTraceOff | `ch0d` | T2 | `TraceOff` | Skip |  |  |  | Hookshot to ch0b |
| PuzzleTraceOff | `ch03` | T3 | `TraceOff` | Skip |  |  |  | Hookshot to ch05 |
| PuzzleTraceOff | `bt02` | T6 | `TraceOff` | Skip |  |  |  | 1-person lift |
| PuzzleTraceOff | `pl01` | T7 | `TraceOff` | Skip |  |  |  | Platform lift |
| PuzzleTraceOff | `pl0b` | any | `TraceOff` | Skip |  |  |  | Lift (T3), Rebecca-only gondola (T4) |
| PuzzleTraceOff | `pl13` | T4 | `TraceOff` | Skip |  |  |  | Platform lift |
| CoopGate | `tr02` | T1 | `SubAreaCheck` | BothPresent |  |  |  | Before the brake split |
| CoopGate | `tr02` | T1 | `TraceCheck` | BothPresent |  |  |  | Before the brake split |
| CoopGate | `tr01` | any | `TraceOn` | Skip |  |  |  | tr01 T1 calls the partner |
| — | `any` | any | `CharChange` | KeepOwn |  |  |  | Each keeps their own character |
| — | `any` | any | `CharChange2` | KeepOwn |  |  |  | Each keeps their own character |
| — | `any` | any | `TraceOff` | Skip |  |  |  | No AI partner to leave behind |
| — | `any` | any | `TraceOn` | Skip |  |  |  | No AI partner to call |
| — | `any` | any | `SubPause` | Skip |  |  |  | The partner is a player: not paused |
| — | `any` | any | `SubContinue` | Skip |  |  |  | The partner is a player |
| — | `any` | any | `SubMove` | PullOther |  |  |  | Put the partner here: pull the other player into this room |
| — | `any` | any | `SubDelete` | SpectateBegin |  |  |  | Only in ch03: see CableCar |
| — | `any` | any | `SubAreaCheck` | BothPresent |  |  |  | Partner here = the other player is in this room |
| — | `any` | any | `TraceCheck` | NotFollowing |  |  |  | The other player doesn't follow through this PC's door (sh12 T4, dm0a T4) |
| — | `any` | any | `TimeAttack` | HostTimer |  |  |  | The host's timer (TimerSync) |
| — | `any` | any | `TimeAttackEnd` | HostTimer |  |  |  | The host's timer (TimerSync) |
| — | `any` | any | `GameOver` | EndBoth |  |  |  | Game over for both |

### Spectating

| Stretch | Who spectates | From | Until | Notes |
|---|---|---|---|---|
| Train, before Billy joins | Billy | New game (`Flag 98 = 0`) | `tr0f` T4 (`TraceOn`) | Billy is met in `tr08` but isn't a partner until `tr0f` T4. Making him playable from `tr08` (T11/T13) needs the game to show that his unit exists there. |
| Centurion cage | Rebecca | `sh1d` T15 (`CharChange2`, `Flag 178`) | `sh1d` T9 (`Flag 177`) | Rebecca stays in the cage, and her player watches Billy's fight. |
| Basement fall | Rebecca | `dm02` T5 (`CharChange2`, `Flag 192`) | `dm05` T5 (`Flag 197`) | Billy's 5:00 run. Rebecca's character waits in `dm05`. |
| **Cable car** | **Billy** | **`ch03` T2 (`SubDelete`, `Flag 217`)** | **`pl0f` T4 (`Flag 258`)** | **The design problem:** Billy and his bag are gone from `ch03` through `ch05`, `ch0c`, `bt00`..`bt04` and `pl00`..`pl0f`, the longest stretch of the game. The Billy player spectates the whole way: the Billy PC follows Rebecca room by room (`SpectatorWarp`) and plays again at the reunion. On the Billy PC, `SubDelete` must not run, because there it would delete Rebecca's puppet. On the Rebecca PC it runs and deletes Billy's puppet. Alternatives, none of them built: let the Billy player control Rebecca's partner camera or the inventory screens, or move the stretch's puzzles to two players (that changes the story). |

While it spectates, a PC holds its own characters still whenever the playing player's are (a menu, a message, a door, the pause menu, a load), and it can't open the inventory or the map; the pause menu stays ([Co-op, Test session fixes](Co-op.md#the-spectator-it-stops-with-the-other-player-gets-no-character-keys-the-switch-character-button-branch-t3coop-spectator)).

The train brake (`tr00` T3 → `tr0a` T4/T5) is a **wait**, not a spectate. Flag 109 picks the runner (0: Rebecca), and the other player's character stays at the brake in `tr00` until the card is used. `pl18` T2 keeps both players in play: Billy fights, and the Rebecca player turns the 4 valves that the AI turns in single-player.

A spectating player sees "Spectating *name*" at the top of the screen. Holding the switch-character button to swap characters with the other player is refused during every stretch above, the brake's wait included: both characters must have the role Play. The swap is allowed again once the split ends ([Co-op, Swap and spectating label](Co-op.md#swap-and-spectating-label-16-dec-2026)).
