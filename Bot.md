# Bot

Bot v0 ([#96](https://github.com/biorand/re0/issues/96), step 4 of [[Room Data and Bot Plan]]) is a door sweeper. It plays the game through the loader's [[Bot Channel]]: for every door of a room it warps to an entry, walks Rebecca to the door's trigger zone with tank controls, presses F, and checks that she arrives in the room and at the entry the door should lead to. It is `tools/bot/Bot` (C#, .NET 10) and needs nothing but `data/rooms/` ([[Room Data Format]]), a running game and, for a seed, its spoiler JSON.

Bot v1 (explorer, playthroughs, [#97](https://github.com/biorand/re0/issues/97)) builds on the same pieces.

## Running it

The game must run with the loader, `bot=1` in `<game>\biorand-debug.ini`, and **Control Type: Original** (tank controls). `boot-new-game.ps1 -TankControls` picks it in Game Setup.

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

In a seed check, `tools/verify-seed.ps1 -DoorSweep` runs it in extra launches and puts the results in `report.md` / `report.json` (see [[Workflow]]). While the bot exits with 3 and fewer doors are left than before, the script restarts the game and runs the bot again with `--resume`, up to `-DoorSweepLaunches` (6) launches.

## How a door is swept

1. **Plan** (`DoorPlanner`). The door's trigger binding comes from `doors[].bindings[]` and its zone from `zones[]` (`b` layer) or `cameraZones[]` (`c`). `DoorInteract` and `ExamineZone` are pressed with F; `EnterZone` is walked into. `UseItemInZone`, `DirectUseItem` (Hookshot) and `RoomEntry` are skipped. The floor level is the one nearest the zone's height; for walk-in zones, which are mostly stair volumes above or below the floor, the levels are tried from the closest height band. Goal cells are the walkable cells within 55 units of the zone box (or the nearest ones plus a margin). Cells next to other doors' walk-in zones are avoided, so the route does not trigger another door. Every usable entry on that level (`hasPrimary`, not `demoOnly`) gets an A* route over the walk grid (8-connected, no corner cutting), smoothed by line of sight; the shortest route picks the entry.
2. **Warp** with the debug action `WarpRoom` to that entry, wait for a playable room (Esc on the first frame of a movie or a skippable event, F on the first frame of a message), and record how far the spawn is from the entry (`spawnError`). Then **check control** (below): if a message is open, F closes it; if the character still takes no input, the next route's entry is tried (up to 3), and the door is `Unreachable` when none gives control. Three doors in a row without control end the launch.
3. **Steer** (`TankSteering`, [Movement model](#movement-model)) from waypoint to waypoint. The route comes from an `IRouteProvider` keyed by room, entry and goal (`GridRouteProvider`: A* on the walk grid, smoothed by line of sight); a learned per-room route can replace it later. More than 120° off: **quick turn** (Back + Space). Between 4° and 60°: **curve**, Forward + Space + turn, when the turn radius fits the distance left (walk otherwise). Above 60° and when a curve does not fit: turn in place, without the wind-up frames when already turning or moving. Aligned: **run** (Forward + Space) in batches of up to 30 frames (`ttlFrames` = step + 2, so held keys do not drop between steps). The last waypoint, the approach to the door, is walked inside 70 units. If walking moves less than 6 units in 60 frames, the bot backs off, turns 60° (alternating sides), walks on and plans again; after 3 tries it gives up. Then it teleports to the goal cell next to the zone, facing it (`Teleported` in the report), unless `--no-teleport`.
4. **Press**: face the nearest point of the zone box, walk into the wall for a moment, face again and tap F (2-frame taps throughout). On every frame after it: a door animation or loading starts the arrival; a **paused room loop** (see [Checking control](#checking-control)) is a message or prompt. F goes in only while its page waits (`messagePhase` 2 or 4), with at least 6 frames between presses, and never while the message closes (`messagePhase` 7). A tap during the close reaches the room loop, and with the character still facing the door it presses the door again: in `sh04/2` of seed 21249 that reopened "It is locked" about 600 times in 97 s (#141). Any other paused phase waits up to 60 frames before a press. F answers the default, Yes. At most 24 such presses per door: then the door is `Error` with `stuck: true`, and the launch ends if the game stays paused. 15 quiet frames after a message, or 30 without one, mean nothing started and the bot presses again. Then it faces the zone centre and pushes further, then steps back and tries once more. A door expected sealed that answers with a message is pressed only once (one message, dismissed once), unless the bot gave it key items, since the use-item prompt can unlock it. For a door with `keys` or `itemsChecked`, the bot first clears the bag and gives those items (debug actions `ClearBag`, `GiveItem`), so F at the use-item prompt opens the door. A room change into a room that is not in `data/rooms` (an event room, e.g. `0xB1`, `0xB2` in `tr08`) is an event, not the door: the bot waits it out (Esc when skippable) and, back in the same room, presses again.
5. **Arrive**: wait until the room is playable again, then compare the snapshot's scene, `roomId` and `entryIndex` with the expected target, and the position on the **first frame of the new room** with that entry's `pos` (`arrivalError`). Arrival scripts often move the character later (`tr0c/1` → `tr06:2` plays a movie and moves Rebecca 660 units), so the position is not taken from the playable frame.
6. **Settle**: wait until the character takes input again (up to 1200 frames). A movie or skippable event gets Esc on its first frame and a message F; when the room is playable but the character does not turn, Esc goes in at once and again every 10 frames (arrival scenes of `tr07/1` and `tr0f/0` end on one Esc). If it never does, the door keeps its result with `lostControl: true` and the launch ends (exit 3): the warps broke a story event and only a restart recovers the game.

### Waiting out events ([#124](https://github.com/biorand/re0/pull/124))

Every wait above (warp, walk, door press, event room, arrival, settle) is **event-aware**: frames with `eventActive` or `movieActive` set do not count against the wait's own limit, so a long unskippable scene is waited out instead of being reported as a softlock. The Rebecca-meets-Billy scene after `tr07/1` (about 3300 frames, `eventSkippable = 0` until its last frames) is the case that needed it. Bounds:

* One wait skips at most `MaxWaitFrames` (7200) event frames; past that the door is `Softlock` with "event did not end N frames after …" (the end of the arrival, the door press, the warp, the walk interruption).
* One walk skips at most `MaxWaitFrames` event frames in total, so a trigger that re-arms its event cannot keep the walk going; it then fails with "event time cap of 7200 frames reached during the walk".
* The teleport fallback is not used while an event plays ("no teleport during an event"); the door is `Unreachable`.
* Timeouts after an event count from the end of the event ("no control N frames after the event ended").
* Inside an unskippable event, F goes in only when a page waits for a press: `messagePhase` 2 or 4 and no live choice (`requestChoice = 0` with `choiceCount > 0`). `choiceCount` keeps its value after a yes/no prompt closes, so it alone does not mark a choice. See [[Bot Channel]] for the field values. A door that answers with such an event (`ch04/2`, the Marcus bust) is not pressed again: "not retried: the door press played an event with a message".

The first door also checks the control type: walking forward must move along the character's facing (dot product ≥ 0.8), otherwise the sweep stops with "set Control Type to Original".

### Checking control

The snapshot's message fields (`messageVisible`, `requestChoice`, `messagePhase`, `messageGroup`) read constant values on the Jan 28 2025 exe (`1`, `1`, `7`, `0x41000000`/`0x40000000`) whether or not a message is shown, and `eventActive` is only set for some events, so the bot does not use them.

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
| `Softlock` | The door started but the game was not playable within 1800 frames (30 s). Retried once in a fresh launch | failure |
| `Error` | Warp failed, the control check failed, a message stayed open after 24 presses (`stuck: true`, not retried), or the game closed (`the game closed`; retried once in a fresh launch, `attempts: 2`) | failure |
| `NoTransition` | F did nothing. A failure when the door has no `keys` / `itemsChecked` / `flagsRead`, a warning otherwise (the door needs story state the warp skipped) | failure or warning |
| `Unreachable` | Steering failed without teleport, or the zone is more than 55 units from any walkable cell (a door behind a story barrier, like `tr0c/3` behind the leech eggs) | warning |
| `Ambiguous` | Arrived where another door that shares the same trigger zone leads (`pl19` elevator, `ch0c`, `sh07`, `pl17`), or a sealed door gave a message and no transition when the vanilla door's own lock (`flagsRead`) gives the same message (`sh04/2`) | warning |
| `Skipped` | No supported binding or zone, a character-only door for the other character, or not run after an abort | — |

After a softlock the bot waits for any playable room; if there is none, the remaining doors are `Skipped` with "not run: sweep aborted" and the launch ends with exit code 3.

## Report

`door-sweep.json` (`format: 1`): `summary` (`doors`, `pass`, `failures`, `warnings`, `skipped`, `notRun`, `remaining` (doors still to run, including second attempts), `launches`, `lostControlAfter`, `crashes`, `byOutcome`, `aborted`, `abortReason`) and `results[]` with `room`, `scene` (the scene actually loaded, e.g. a `bgchange` variant), `door`, `binding`, `expected` (`<room>:<entry>` or `sealed`), `vanilla`, `randomized`, `hasRequirements`, `outcome`, `arrived`, `fromEntry`, `spawnError`, `arrivalError`, `teleported`, `recoveries`, `frames` (game frames for the door, warp to settle), `navFrames`, `cinematicFrames` (`movieActive` or `eventActive`), `menuFrames` (paused room loop: messages, prompts, menus), `loadingFrames` (door animation and loading), `pathLength` (the smoothed route), `gridPathLength` (the A* route through cell centres), `travelled`, `skipPresses`, `messagePresses`, `wallMs`, `detail`, `lostControl`, `stuck`, `launch` and `attempts`. `door-sweep.md` starts with `## Door sweep`, lists broken doors, doors not verified, and a table of all doors.

## Planner coverage (Jan 28 2025 data)

Of the 245 canonical doors, `plan --all` finds a route from an entry for 238; 7 are skipped: `tr06/3` (`UseItemInZone`), `ch01/2`, `ch03/3`, `ch0d/5` (Hookshot `DirectUseItem`), `ch20/0` and `ch20/1` (`RoomEntry`), and `ch00/3` (the church doors: zone 2 units deep, no walkable cell near it on the ground floor).

## Tests

`test/BioRand.RE0.Tests/Bot/` runs without the game:

* `SimulatedGame` is an `IBotGame` with tank physics from `TankSteering.Model` on the real walk grids (walk, run, back, standing and moving turn rates, the turn wind-up, the Back + Space quick turn, wall sliding), messages that pause the room loop and take input after 6 frames, a 900-frame arrival movie that Esc skips, door triggers from `data/rooms` (an F probe 55 units ahead, walk-in zones), warps, teleports, messages that only F closes, use-key prompts, the constant message fields of the live game, redirected, sealed, softlocking and crashing doors, event rooms, arrival scripts that move the character, entries and arrivals that leave no control, and camera-relative controls.
* `FakeLoaderServer` answers the RBOT protocol over anonymous pipes from that simulation, so a sweep runs through `ChannelBotGame`, `BotGameplayClient` and `BotDebugSetupClient` byte for byte.
* `SweepBenchmarkTests` runs the 40 train-room doors in simulation twice (nearest entry, and farthest entry to exercise running, curves and quick turns) and fails when success drops or mean / p95 frames per door rise more than 2% over the last `simulated` line of `tools/bot/benchmarks.jsonl`, or the stuck count rises. A change that makes the bot faster appends a new line.
* `DoorSweepTests` covers the walk grid, planner and steering conventions, spoiler overlays, each outcome, restarts and `--resume` merging (crash and softlock retries), the report files, the CLI, and a sweep of all 245 canonical doors in simulation (no failures).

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
