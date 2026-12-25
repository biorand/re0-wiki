# Bot

Bot v0 ([#96](https://github.com/biorand/re0/issues/96), step 4 of [Room Data and Bot Plan](Room-Data-and-Bot-Plan.md)) is a door sweeper. It plays the game through the loader's [Bot Channel](Bot-Channel.md): for every door of a room it warps to an entry, walks Rebecca to the door's trigger zone with tank controls, presses F, and checks that she arrives in the room and at the entry the door should lead to. It is `tools/bot/Bot` (C#, .NET 10) and needs nothing but `data/rooms/` ([Room Data Format](Room-Data-Format.md)), a running game and, for a seed, its spoiler JSON.

Bot v1 (explorer, playthroughs, [#97](https://github.com/biorand/re0/issues/97)) builds on the same pieces. Its first part is the [playthrough](#playthrough) mode: it plays a whole seed from its spoiler, walking every door and taking every key, without warps.

## Running it

The game must run with the loader, `bot=1` in `<game>\enhanced-debug.ini`, and **Control Type: Original** (tank controls). `boot-new-game.ps1 -TankControls` picks it in Game Setup.

```powershell
Import-Module ./tools/Re0Harness.psm1
Set-Re0Debug -Bot
./tools/boot-new-game.ps1 -TankControls
dotnet run --project tools/bot/Bot -c Release -- door-sweep --rooms tr05,tr07 --out out/door-sweep
dotnet run --project tools/bot/Bot -c Release -- door-sweep --doors tr05/0,tr07/1 --spoiler out/biorand-re0-1234-spoiler.json
dotnet run --project tools/bot/Bot -c Release -- door-sweep --all --out out/door-sweep
dotnet run --project tools/bot/Bot -c Release -- door-sweep --rooms tr00,tr01 --out out/door-sweep --resume out/door-sweep/door-sweep.json --trace out/door-sweep/trace.txt
dotnet run --project tools/bot/Bot -c Release -- plan --all
dotnet run --project tools/bot/Bot -c Release -- measure --room tr02 --entry 0 --out out/movement
dotnet run --project tools/bot/Bot -c Release -- benchmark --report out/door-sweep/door-sweep.json --label after --append tools/bot/benchmarks.jsonl
```

* `--rooms` / `--doors` / `--all` choose the doors (`<room>/<doorId>`, `doorId` as in `data/rooms/<room>.json` `doors[]`, which is also the spoiler's `door`). Without them a `--spoiler` selects the rooms that have door changes.
* `--spoiler` overlays the seed's `doors[]` (`newTarget`, `newTargetEntry`, `sealed`) on the vanilla targets.
* `--no-teleport` reports a door that steering cannot reach as `Unreachable` instead of teleporting next to it.
* `plan` prints, without the game, which binding, zone, floor level, goal cells and entry route each door would use.
* `door-sweep.json` and `door-sweep.md` go to `--out`. Exit code 0: all good; 1: a door is broken or the sweep aborted; 3: the game needs a restart and doors are left.
* `--resume <door-sweep.json>` skips the doors that report already has, runs the rest (doors that crashed or softlocked the game once go first, for their second attempt) and merges the results into it.
* `--trace <file>` writes every key press and every snapshot (room, entry, flags, position, yaw, UI fields) for debugging.
* `measure` warps to a room, finds the longest straight run of floor, and times walk, run, back, turn, walk-turn, run-turn and quick-turn trials from per-frame snapshots (`movement.json`, `movement.md`). See [Movement model](#movement-model).
* `benchmark` turns a `door-sweep.json` into one row of the [benchmark](#benchmark) table and, with `--append`, one line of `tools/bot/benchmarks.jsonl`.

The bot plays at normal game speed. It never uses `SetSpeedMultiplier` (`bot_speed`): every gain comes from playing better.

In a seed check, `tools/verify-seed.ps1 -DoorSweep` runs it in extra launches and puts the results in `report.md` / `report.json` (see [Workflow](Workflow.md)). The script builds the bot once (`dotnet build -c Release`) before it installs the seed. When the seed has a start room (`start=` in `mod.ini`), each launch waits for the loader's last start warp (`start: warping to <room>:<entry>`, or `start: new game, solo, warping to …`) and the `room=` line after it before the bot starts, so the start warp cannot move the character in the middle of the first door (#124 review). While the bot exits with 3 (a door is left for the next launch) and the launch made progress (fewer doors left, or fewer never run), the script restarts the game and runs the bot again with `--resume`, up to `-DoorSweepLaunches` (6) launches. Doors still left at the end make the seed check fail (`doorsLeft` in `report.json`).

## How a door is swept

1. **Plan** (`DoorPlanner`). The door's trigger binding comes from `doors[].bindings[]` and its zone from `zones[]` (`b` layer) or `cameraZones[]` (`c`). `DoorInteract` and `ExamineZone` are pressed with F; `EnterZone` is walked into. `UseItemInZone`, `DirectUseItem` (Hookshot) and `RoomEntry` are skipped. The floor level is the one nearest the zone's height; for walk-in zones, which are mostly stair volumes above or below the floor, the levels are tried from the closest height band. Goal cells are the walkable cells within 55 units of the zone box (or the nearest ones plus a margin). Cells next to other doors' walk-in zones are avoided, so the route does not trigger another door. Every usable entry on that level (`hasPrimary`, not `demoOnly`) gets an A* route over the walk grid (8-connected, no corner cutting), smoothed by line of sight; the shortest route picks the entry.
2. **Warp** with the debug action `WarpRoom` to that entry, wait for a playable room (Esc on the first frame of a movie or a skippable event, F on the first frame of a message), and record how far the spawn is from the entry (`spawnError`). Then **check control** (below): if a message is open, F closes it; if the character still takes no input, the next route's entry is tried (up to 3), and the door is `Unreachable` when none gives control. Three doors in a row without control end the launch.
3. **Steer** (`TankSteering`, [Movement model](#movement-model)) from waypoint to waypoint. The route comes from an `IRouteProvider` keyed by room, entry and goal (`GridRouteProvider`: A* on the walk grid, smoothed by line of sight); a learned per-room route can replace it later. More than 120° off: **quick turn** (Back + Space). Between 4° and 60°: **curve**, Forward + Space + turn, when the turn radius fits the distance left (walk otherwise). Above 60° and when a curve does not fit: turn in place, without the wind-up frames when already turning or moving. Aligned: **run** (Forward + Space) in batches of up to 30 frames (`ttlFrames` = step + 2, so held keys do not drop between steps). The last waypoint, the approach to the door, is walked inside 70 units. If walking moves less than 6 units in 60 frames, the bot backs off, turns 60° (alternating sides), walks on and plans again; after 3 tries it gives up. Then it teleports to the goal cell next to the zone, facing it (`Teleported` in the report), unless `--no-teleport`.
4. **Press**: face the nearest point of the zone box, walk into the wall for a moment, face again and tap F (2-frame taps throughout). On every frame after it: a door animation or loading starts the arrival; a **paused room loop** (see [Checking control](#checking-control)) is a message or prompt. F goes in only while its page waits (`messagePhase` 2 or 4), with at least 6 frames between presses, and never while the message closes (`messagePhase` 7). These values are from the live trace of "It is locked" at `sh04/2` (#141, [Bot Channel](Bot-Channel.md#reliability-of-the-ui-fields-measured-jan-28-2025-exe)): `0` while the page types, `4` while it waits, `7` for the frames it closes. A tap during the close reaches the room loop, and with the character still facing the door it presses the door again: in `sh04/2` of seed 21249 that reopened "It is locked" about 600 times in 97 s (#141). Any other paused phase waits up to 60 frames before a press (a fallback for a message that never reads 2 or 4; the simulator tests it with a message that stays at 7). F answers the default, Yes. At most 24 such presses per door: then the door is `Error` with `stuck: true`, retried once in a fresh launch, and the launch ends if the game stays paused. 15 quiet frames after a message, or 30 without one, mean nothing started and the bot presses again. Then it faces the zone centre and pushes further, then steps back and tries once more. A door expected sealed that answers with a message is pressed only once (one message, dismissed once), unless the bot gave it key items, since the use-item prompt can unlock it. For a door with `keys` or `itemsChecked`, the bot first clears the bag and gives those items (debug actions `ClearBag`, `GiveItem`), so F at the use-item prompt opens the door. A room change into a room that is not in `data/rooms` (an event room, e.g. `0xB1`, `0xB2` in `tr08`) is an event, not the door: the bot waits it out (Esc when skippable) and, back in the same room, presses again.
5. **Arrive**: wait until the room is playable again, then compare the snapshot's scene, `roomId` and `entryIndex` with the expected target, and the position on the **first frame of the new room** with that entry's `pos` (`arrivalError`). Arrival scripts often move the character later (`tr0c/1` → `tr06:2` plays a movie and moves Rebecca 660 units), so the position is not taken from the playable frame.
6. **Settle**: wait until the character takes input again (up to 1200 frames). A movie or skippable event gets Esc on its first frame and a message F; when the room is playable but the character does not turn, Esc goes in at once and again every 10 frames (arrival scenes of `tr07/1` and `tr0f/0` end on one Esc). If it never does, the door keeps its result with `lostControl: true` and the launch ends (exit 3): the warps broke a story event and only a restart recovers the game.

### Waiting out events ([#124](https://github.com/biorand/re0/pull/124))

Every wait above (warp, walk, door press, event room, arrival, settle) is **event-aware**: frames with `eventActive` or `movieActive` set do not count against the wait's own limit, so a long unskippable scene is waited out instead of being reported as a softlock. The Rebecca-meets-Billy scene after `tr07/1` (about 3300 frames, `eventSkippable = 0` until its last frames) is the case that needed it. Bounds:

* One wait skips at most `MaxWaitFrames` (7200) event frames; past that the door is `Softlock` with "event did not end N frames after …" (the end of the arrival, the door press, the warp, the walk interruption).
* One walk skips at most `MaxWaitFrames` event frames in total, so a trigger that re-arms its event cannot keep the walk going; it then fails with "event time cap of 7200 frames reached during the walk".
* The teleport fallback is not used while an event plays ("no teleport during an event"); the door is `Unreachable`.
* Timeouts after an event count from the end of the event ("no control N frames after the event ended").
* Inside an unskippable event, F goes in only when a page waits for a press: `messagePhase` 2 or 4 and no live choice (`requestChoice = 0` with `choiceCount > 0`). `choiceCount` keeps its value after a yes/no prompt closes, so it alone does not mark a choice. See [Bot Channel](Bot-Channel.md) for the field values. A door that answers with such an event (`ch04/2`, the Marcus bust) is not pressed again: "not retried: the door press played an event with a message".

The first door of a launch also checks the control type: walking forward for 20 frames must move along the character's facing (dot product ≥ 0.8). A wall can deflect one sample (the character slides along it: `tr05/0` on seed 12401 read 0.79, the same check read 0.95 on the vanilla seed), so after a low reading the bot turns about 180° and samples again, up to 3 samples. The check fails on two low readings, or on one below 0 (moving against the facing is never a wall slide). Then the door stays not run ("not run: sweep aborted"), the launch ends with "set Control Type to Original", and the next launch checks again.

### Checking control

`messageVisible` and `requestChoice` read `1`, and `messageGroup` reads like a float (`0x41000000`/`0x40000000`/`0x3F2AAAAB`), whether or not a message is shown. `messagePhase` is `7` in normal play and changes only while a message is up (`0` typing, `2`/`4` waiting, `7` closing; [Bot Channel](Bot-Channel.md#reliability-of-the-ui-fields-measured-jan-28-2025-exe)), and `eventActive` is only set for some events. So none of them tells on its own whether the character takes input; the bot uses the snapshot flags and a turn probe below, and `messagePhase` only to time F on a message it already knows is up.

The snapshot flags tell a message apart on its first frame. While a message, a prompt or a movie is on screen the room loop does not run: only the late hook publishes (`flags` `0x10D`/`0x18D`: `FromLateHook`, no `FromRoomHook`, no `RoomPlayable`, no `RoomLoading`, `doorActive` 0). A door animation or loading always has `RoomLoading` and `doorActive` (`0x12D`), and the frames after a door or warp run the room loop without `RoomPlayable` (`0x10B`) before it turns playable (`0x11B`). So the bot presses F on a paused room loop, Esc when `movieActive` is set or `eventActive` with `eventSkippable`, and Esc when `pauseOpen`, `inventoryOpen`, `mapOpen` or `fileOpen` is set. The baseline sweep waited 450 frames on each key-door prompt because a paused room loop is not playable and was taken for a door starting; after the `tr06:1` warp a 900-frame movie (`movieActive`) played out under one F press.

When the room is playable the bot still checks control: it holds a turn key for up to 30 frames and watches the yaw. A turn starts on the 3rd frame of the press in open play, but right after a warp or a door it took up to 12 frames, so a short probe fails. No yaw change means no control: an unskipped scene or a broken game. Esc never closes an in-game message; F does.

## Movement model

Measured with `bot measure --room tr02 --entry 0` on the Jan 28 2025 exe (Control Type Original, default keyboard), from one snapshot per frame on a 750-unit straight of the `tr02` corridor. The game runs at 60 frames per second (16.67 ms per frame).

| Keys | Speed (units/frame) | Turn (°/frame) | Notes |
|---|---:|---:|---|
| W (walk) | 1.567 | – | moves from the 3rd frame of the press |
| W + Space (run) | 4.443 | – | 2.8× walking; from a walk the switch takes 1 frame |
| S (back) | ~0.32 | – | a backward step: about 13 units in the first 12 frames, then almost nothing |
| A / D (turn in place) | – | 2.571 | starts on the 3rd frame (no 12-frame wind-up); 180° takes 73 frames |
| W + A | 1.532 | 1.667 | turn radius 53 units |
| W + Space + A | 3.623 | 2.5 | turn radius 83 units |
| S + Space (quick turn) | – | – | a fixed 180° turn (clockwise) that ends on frame 46; a 4-frame tap is enough and other input is ignored until it ends. It does **not** trigger while running (W + Space released straight into S + Space) |

Space is run and, with S, the quick turn (DirectInput `0x39`, `BotKeys.Run` in `BotKeyMap`); Shift is aim. `TankSteering.Model` holds these values; the simulator in the tests moves with the same model. With them a 180° turn costs 46 frames instead of 73, and a 1000-unit straight 225 frames instead of 638.

## Benchmark

`tools/bot/benchmarks.jsonl` keeps one line per benchmark run (`bot benchmark --report <door-sweep.json> --append`). Fixed set: a new game on Normal, vanilla doors, the 40 doors of the 17 train rooms `tr00`–`tr11` (`--rooms tr00,tr01,…,tr0f,tr11`). Metrics: success rate (passes over doors attempted), mean and p95 game frames per passed door, frames in navigation, cinematics (`movieActive`/`eventActive`), menus and messages (paused room loop) and door animations/loading, stuck recoveries, distance travelled over the grid path length, and bot wall clock.

## Outcomes

| Outcome | Meaning | Counts as |
|---|---|---|
| `Pass` | Arrived at the expected room and entry; for a sealed door, nothing happened | pass |
| `WrongTarget` | Arrived in another room, or a sealed door opened | failure |
| `WrongEntry` | Right room, other entry, or more than 80 units from the entry's position | failure |
| `Softlock` | The door started but the game was not playable within 1800 frames (30 s). Retried once in a fresh launch, also when the game became playable again and the sweep went on | failure |
| `Error` | Warp failed, a message stayed open after 24 presses (`stuck: true`), the game closed (`the game closed`) or sent no frame for 5000 ms (`the game stopped sending frames`). The last three are retried once in a fresh launch (`attempts: 2`) | failure |
| `NoTransition` | F did nothing. A failure when the door has no `keys` / `itemsChecked` / `flagsRead`, a warning otherwise (the door needs story state the warp skipped) | failure or warning |
| `Unreachable` | Steering failed without teleport, or the zone is more than 55 units from any walkable cell (a door behind a story barrier, like `tr0c/3` behind the leech eggs) | warning |
| `Ambiguous` | Arrived where another door that shares the same trigger zone leads (`pl19` elevator, `ch0c`, `sh07`, `pl17`), or a sealed door gave a message and no transition when the vanilla door's own lock (`flagsRead`) gives the same message (`sh04/2`) | warning |
| `Skipped` | No supported binding or zone, a character-only door for the other character, or not run after an abort (including a failed control-type check) | — |

After a softlock or a stuck message the bot waits for any playable room; if there is none, the remaining doors are `Skipped` with "not run: sweep aborted" and the launch ends. The bot exits with 3 whenever a door is left for the next launch: not run yet, or a softlock, stuck message, crash or freeze on its first attempt. `--resume` runs those doors, the retries first. A retry that the next launch does not reach keeps its earlier result and attempt count. Exit code 1 means a failure or an aborted sweep with nothing left to run; 0, every door passed or is a warning.

## Report

`door-sweep.json` (`format: 1`): `summary` (`doors`, `pass`, `failures`, `warnings`, `skipped`, `notRun`, `remaining` (doors the next `--resume` launch runs: not run yet, or a second attempt), `launches`, `lostControlAfter`, `crashes`, `byOutcome`, `aborted`, `abortReason`) and `results[]` with `room`, `scene` (the scene actually loaded, e.g. a `bgchange` variant), `door`, `binding`, `expected` (`<room>:<entry>` or `sealed`), `vanilla`, `randomized`, `hasRequirements`, `outcome`, `arrived`, `fromEntry`, `spawnError`, `arrivalError`, `teleported`, `recoveries`, `frames` (game frames for the door, warp to settle), `navFrames`, `cinematicFrames` (`movieActive` or `eventActive`), `menuFrames` (paused room loop: messages, prompts, menus), `loadingFrames` (door animation and loading), `pathLength` (the smoothed route), `gridPathLength` (the A* route through cell centres), `travelled`, `skipPresses`, `messagePresses`, `wallMs`, `detail`, `lostControl`, `stuck`, `launch` and `attempts`. `door-sweep.md` starts with `## Door sweep`, lists broken doors, doors not verified, and a table of all doors.

## Playthrough

`playthrough` plays a seed from its start room to its end room, the route the playthrough checker proves, with no warps, teleports or given items. Start it once the seed's start sequence is over and the player stands in the start room (same game setup as above: loader, `bot=1`, `-TankControls`).

```powershell
dotnet run --project tools/bot/Bot -c Release -- route --spoiler out/biorand-re0-21249-spoiler.json
dotnet run --project tools/bot/Bot -c Release -- playthrough --spoiler out/biorand-re0-21249-spoiler.json --out out/playthrough --trace out/playthrough/trace.txt
dotnet run --project tools/bot/Bot -c Release -- playthrough --spoiler out/biorand-re0-21249-spoiler.json --from-step 7 --out out/playthrough
```

* `route` prints the step list without the game (`--json` for JSON).
* `playthrough` runs the steps in order and writes `playthrough.md` and `playthrough.json` to `--out`. It stops at the first step that does not pass and prints `resume: --from-step N`.
* `--from-step N` starts at step N. The player must already stand in that step's room (checked against the snapshot), with the items the earlier steps took: the bot does not restore the bag. A key missing at step N or any later step says so ("--from-step N does not restore the bag: take the route's earlier pickups first").

### Where the route comes from

The seed's map is rebuilt from the spoiler (`SeedLayout.FromSpoiler`, `src/BioRand.RE0/Randomization/SeedLayout.cs`): the vanilla map, the seed's `rooms`, `start` and `doors`, and `items` for the placements. A randomizable door side of a seed room that `doors` does not list was connected back to its vanilla target, with its requirements cleared, so the rebuild needs only the door pool (`DoorRules`). The randomizer builds its own map with the same function (`DoorRandomizer.BuildSeedMap`). A test checks that the rebuilt map serializes the same as the generator's map for 120 seeds.

The `PlaythroughChecker` (moved from the tests to `src/BioRand.RE0/Randomization/`) plays that map and records `Events` next to its log: `Enter` (room, the room it was entered from, the map door id, and `reversed` when the door is listed only on the entered room's side), `PickUp`, `Flag`, `NoReturn`, `Split`, `Drop`. The checker tests and the bot read the same events.

`RoutePlanner` (`tools/bot/Bot/Playthrough/`) turns them into steps:

| Step | Text | Expected |
|---|---|---|
| `Walk` | `Walk sh13/0 -> ch0e:0` | landing room and entry |
| `UseKey` | `UseKey pl17/1 [102,127] -> pl20:0` | the door's key items in a bag; landing; consumable keys leave the bag |
| `Pickup` | `Pickup ch0e/0 item 96` | the item reaches a bag |
| `Puzzle` | `Puzzle ch06 [96] -> flag chamber-sterilized` | always unplannable: with items, the bot does not drive the inventory menu (the use-item zone is in the room data); without, how an event sets the flag is not in the room data |
| `SwitchPartner` | `SwitchPartner billy` | `controlledChar` changes (debug `SwitchCharacter`) |
| `NoReturn` | `NoReturn pl20/2 -> pl18:0` | landing; every room behind is left |

* Rooms are entered in the checker's order, each through the door the checker used. Between them the bot walks the shortest way over doors already opened. A plain door, a door unlocked with a key (`unlock`) and a door opened from its own side (`unblock`) are open both ways once used; a `locked` or `blocked` door only the way it was used. Keys are taken as soon as the bot stands in their room. A door's first use with item requirements is a `UseKey`.
* The planner keeps each character's bag. Before a `UseKey` whose keys only the partner carries it adds a `SwitchPartner`, and so does a door of one character (`door.character`). The switch is planned only once the partner's join room (`characters.<name>.join`) has been entered, the same rule as the `character` requirement; before that the step is unplannable ("billy has not joined yet"), since `SwitchCharacter` fails. A character-only door whose key is in the other character's bag, or keys split between the two bags, is unplannable ("the bot does not trade items"). At run time a key found only in the partner's bag stops the step with `Error`.
* Fixed key locations (e.g. `ch0e/104`) are visited only for an item something on the route needs, and puzzles (`Puzzle`) only for a flag a door or key needs; a needed fixed key's own requirements count as needed too. Every needed flag gets a `Puzzle` step, with or without items (`floodgate`, `lab-power` and the ladders have none).
* Map door ids are the `doorId`s of `data/rooms` (checked for every door randomizer room). A door listed only on the other side is found by its target.
* Each step is checked against the room data: the door has a plan and a path from the entry the bot comes in by, and the item has a standing cell reachable from that entry. Otherwise the step carries `unplannable` and its reason. The bot stops there; do the step by hand and resume with `--from-step N+1`.

Seed 21249 (`doors/randomize`, `doors/rooms` 0.5) is 43 steps. Its rooms come in the checker's order sh13 → ch0e → sh04 → sh08 → sh01 → dm03 → sh16 → sh0f → sh17 → ch0f → pl06 → pl21 → ch06 → pl17 → sh03 → pl20 → pl18, with keys ch0e/0 (96), sh08/8 (127), sh01/5 (99), pl17/2 (102) and pl20/2 (100). Every step has a plan: Microfilm A at `sh01/5` lies on a table (level 1, y 80) and the bot takes it from the floor beside it. Over 60 seeds at 0.5 (2105 steps) none is unplannable; over 30 at 1.0 (1216 steps) 3 are, all the `chamber-sterilized` puzzle (item 96 at `ch06` `b[2]`).

### Pickups

`PickupPlanner` takes the item's position from the snapshot's `pickups[]` (same item id, nearest the room data position, current room first), or from `data/rooms` `pickups[].pos`. Script pickups (`scriptPickups[]`, location 100 and up) use their trigger zone like a door. Goal cells are the walkable cells on the item's floor level within 45 units of the item, or, when the nearest cell is farther than 45 (items on tables are up to 99 units from the grid), within 5 units of the nearest cell's distance (`PickupPlanner.FarBand`), so the first press comes from as close as the floor allows (sh1a/1 at 82.7, sh01/5 at 87). The bot walks there, faces the item, presses F, presses F through the take prompt (default Yes), and checks that a bag holds one more of the item. It tries 3 times (straight, a step forward, a step back).

* A full bag (no empty slot in the controlled character's 6; keys do not stack) is `Error` "bag full", before walking.
* An item missing from a non-empty `pickups[]` is `Unreachable` (`spawnFlag` in the detail when the room data has one: `pl17` items appear with flag 159).
* Routes change floor level only at the room data's join cells (`PathPlanner.FindPathAcrossLevels`; see [Room Data Format](Room-Data-Format.md#how-levels-connect-floorlevellinks)), and cross diagonal links like any diagonal. A balcony over a floor does not join it. A route starts on the level the player stands on (`WalkGrid.NearestLevel` of the snapshot's Y), so a player on a balcony goes down the stairs; items, zones and stand cells use `NearestReachableLevel`, which skips table tops.

### Watchdog

Every step runs under a `StepWatchdog` that sees every snapshot:

* frame budget 18000 frames (5 min, events included) and wall-clock budget 10 min;
* no progress for 900 frames: progress is a state the step has not been in yet (room, entry, 25-unit cell, 30° heading bucket, bag contents, controlled character, message open). A message page accepted (`messagePhase` 2/4 to anything else) also resets the 900 frames. Frames with `eventActive`/`movieActive`, `doorActive` or `RoomLoading` do not count;
* the same action (a door, an item) pressed more than 3 times without progress. Only a new state resets the press count, not an accepted page and not a message opening (the fingerprint holds the menu, not the paused-message bit), so 3 presses are allowed and a prompt that reopens on every press ends the step on the 4th ("door 1 pressed 4 times without progress"). A multi-page message after one press stays at one press;
* `deadActive` ends the step as `Error` "the character died";
* a message that reopens is still caught by the door sweeper's cap of 24 presses.

### Outcomes and exit codes

| Outcome | Meaning |
|---|---|
| `Pass` | The step did what it expects (landing, bag) |
| `WrongTarget` | A door led elsewhere or to another entry, or the player left the room on the way to an item |
| `Unreachable` | Unplannable, the door or item could not be reached, F did nothing, the item is not in the room, or the player is not in the step's room |
| `Stuck` | Watchdog, no control, or a message that never closes |
| `Error` | Bag full, a key item missing before `UseKey`, death, the bot channel failed, or the game is not in the start room |

Exit code 0: all steps passed; 1: `WrongTarget` or `Unreachable`; 4: `Stuck`; 5: `Error`; 2: usage. On any step that does not pass, `playthrough-dump-NNN.json` goes next to the report: the step, its result, the watchdog counters, the last 120 snapshots (room, position, yaw, message, event, door, death and bag fields) and the last 400 trace lines.

`playthrough.json`: `totalSteps`, `fromStep`, `completed`, `stoppedAt`, `resumeFrom`, `exitCode`, `summary` and `results[]` (`index`, `kind`, `step`, `outcome`, `arrived`, `detail`, `frames`, `wallMs`, `bags`, `dump`).

Not run in the live game yet (as of [PR #145](https://github.com/biorand/re0/pull/145) and [PR #146](https://github.com/biorand/re0/pull/146)); everything above is checked in the simulator. To check live:

* the press cap on a take or use-key prompt that reopens (4 presses, then `Stuck`);
* a route started with the player on a balcony or landing (start level from the snapshot's Y);
* walking back through a door the route unlocked (`unlock`) or opened from its own side (`unblock`);
* `SwitchPartner` before a `UseKey` whose keys the partner carries;
* walking through a diagonal link (sh1a's jog at z 570, sh1e's three links): the corner is as narrow as the player;
* take-prompt reach: the bot's stand cells may be up to `110` units from the item (`PickupPlanner.MaxGap`), the room data snaps pickups within `100` (`RoomDataGenerator.StandCellReach`); sh01/5 is taken from `87` units and sh1a/1 from `82.7` (plus up to 20 for the arrival tolerance and step correction). The distance at which the game still offers the take prompt is not measured.

## Planner coverage (Jan 28 2025 data)

Of the 245 canonical doors, `plan --all` finds a route from an entry for 238; 7 are skipped: `tr06/3` (`UseItemInZone`), `ch01/2`, `ch03/3`, `ch0d/5` (Hookshot `DirectUseItem`), `ch20/0` and `ch20/1` (`RoomEntry`), and `ch00/3` (the church doors: zone 2 units deep, no walkable cell near it on the ground floor).

## Tests

`test/BioRand.RE0.Tests/Bot/` runs without the game:

* `SimulatedGame` is an `IBotGame` with tank physics from `TankSteering.Model` on the real walk grids (walk, run, back, standing and moving turn rates, the turn wind-up, the Back + Space quick turn, wall sliding), messages that pause the room loop and take input after 6 frames, a 900-frame arrival movie that Esc skips, door triggers from `data/rooms` (an F probe 55 units ahead, walk-in zones), warps, teleports, messages that only F closes, use-key prompts, the constant message fields of the live game, redirected, sealed, softlocking and crashing doors, event rooms, arrival scripts that move the character, entries and arrivals that leave no control, and camera-relative controls.
* `FakeLoaderServer` answers the RBOT protocol over anonymous pipes from that simulation, so a sweep runs through `ChannelBotGame`, `BotGameplayClient` and `BotDebugSetupClient` byte for byte.
* `SweepBenchmarkTests` runs the 40 train-room doors in simulation twice (nearest entry, and farthest entry to exercise running, curves and quick turns) and fails when success drops or mean / p95 frames per door rise more than 2% over the last `simulated` line of `tools/bot/benchmarks.jsonl`, or the stuck count rises. A change that makes the bot faster appends a new line.
* `RoutePlannerTests`, `SeedLayoutTests`, `PickupPlannerTests`, `StepWatchdogTests`, `RouteProviderTests`, `FloorLevelTests` and `PlaythroughRunnerTests` cover the playthrough: the seed 21249 route and its spoiler rebuild (also in Solo mode), door ids, plannability over 90 seeds, walking back through opened doors, each character's bag, stand cells, floor levels and diagonal links, the start level, the watchdog rules, and the whole 21249 route in the simulator (seed door redirects, keys at their room data positions, a use-key prompt at `pl17/1`) with resume, a looping take prompt, a full bag, a missing item, a wrong door and a long event. The simulator models items on the floor (snapshot `pickups[]`, take prompt, bag slots) and `SwitchCharacter` for them.
* `DoorSweepTests` covers the walk grid, planner and steering conventions, spoiler overlays, each outcome, restarts and `--resume` merging (crash, freeze, stuck-message and softlock retries; a softlock the game recovered from, then a clean door, over two launches; a retry the next launch does not reach), the control check after a wall slide and on two low samples, the 60-frame press fallback on a message that stays at `messagePhase` 7, the report files, the CLI, and a sweep of all 245 canonical doors in simulation (no failures).

## Live results

See [Live sweeps](#live-sweeps) below.

### Live sweeps

Benchmark set (see [Benchmark](#benchmark)): a new game on Normal, vanilla doors, the 40 train-room doors, Jan 28 2025 exe at 60 fps.

| Run | Doors attempted | Success | Mean frames/door | p95 | Cinematic frames | Menu/message frames | Door/loading frames | Stuck | Bot wall clock |
|---|---|---|---|---|---|---|---|---|---|
| before (`1d733b6`, walk only, waits for messages) | 23 | 13/23 (57%) | 989 | 2817 | 7026 | 8160 | 7731 | 7 | 585 s, 4 launches |

The baseline was cut off after `tr09/0` (the game closed twice there); its phase frames are counted from the per-frame traces. Where its frames went: about 400–490 frames per door are the door animation (`doorActive`, not skippable), 450 frames per key-door or locked-door prompt waiting for a transition that never came, and 900 frames of the movie after the `tr06:1` warp.

Seen live with warps on a new game (vanilla game behaviour, not bot bugs):

* `tr01/0` → `tr00`: the screen stays black and the character takes no input, even after further warps; only a restart recovers.
* `tr09/0` and `tr09/2` → `tr08`: the game closes while loading `tr08`.
* `tr0b/1` → `tr0c`: endless loading.
* `tr08/0`: F plays event room `0xB2` instead of the door; once it ended in `dt02:0`.
* `tr11:0`: no control after the warp.
