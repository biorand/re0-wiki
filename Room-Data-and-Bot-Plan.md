# RE0 room data and test bot: plan

Goal: a bot that plays Resident Evil 0 HD (Steam, Jan 28 2025 build) with pad input only, so a randomized seed
is tested by a machine instead of a human. It is modelled on Arklay's RE1 bot. Later, the same room data is
exported into Arklay's room format (`.rdt` / `room.xml`) so Arklay's tools can use RE0 rooms as data, not to
play RE0 there.

Done means: one command takes a seed zip and reports, without a human, whether every door goes where the spoiler
says (step 4). A second command reports whether the bot can finish the seed (step 5). Issue #28 (full Normal
playtest) becomes a run of that command.

Not in scope: Leech Hunter and the other extra modes, difficulties other than Normal, and RE0 gameplay inside
Arklay. Step 6 exports room data for Arklay's tools and comes last.

---

## 0. Brief for the assigned agent

You are picking up the RE0 room data and test bot work. This file is the full plan. Each step in section 6 is one
GitHub issue. Work only on the issue assigned to you, and in step order unless the issue says otherwise.

1. Read `AGENTS.md`. Record every format, ID and address (Jan 28 2025 build) on the wiki
   (https://github.com/biorand/re0-wiki.git). Close each issue with a comment that links the wiki page you
   updated.
2. Branch from `origin/staging`. Most of what you build on (section 3) exists only there.
3. Before writing anything, read the items in section 3. Search `gh issue list -R biorand/re0 --state all` and
   `origin/staging` for anything newer that overlaps your issue, and extend that instead of duplicating it.
4. Arklay (`~/projects/arklay`) is a design reference only. Run `git fetch`, read `origin/main` (the local
   checkout is stale), and do not copy its code. Section 4 lists what to read.
5. The game runs on Windows. Drive it with `tools/Re0Harness.psm1` and `tools/boot-new-game.ps1`. Test hooks
   are on only when `<game>\enhanced-debug.ini` exists, and the mod builder refuses to put that file in a seed
   zip. Keep every new loader feature behind it.

---

## 1. How the pieces fit

```
game files ──► tools/rooms (step 1) ──► data/rooms/<scene>.json ──► viewer (step 2)
                                               │                └─► Arklay export (step 6)
                                               ▼
seed zip + spoiler ──► tools/bot (steps 4, 5) ◄──► loader bot channel (step 3) ◄──► re0hd.exe
                              │                         snapshot out, keys in
                              ▼
                     report.md / report.json (same report as tools/verify-seed.ps1)
```

* The bot's logic is C# that runs outside the game. The loader only exposes state and takes input. Arklay
  splits its bot the same way: a Lua planner on top of a Rust host.
* The bot only sends input. It never writes game memory. The single exception is set-up through the existing
  debug actions (warp, give item, save, and the flag set added in step 3) before a test starts, never while
  it plays.

---

## 2. Rules and conventions

* **Addresses**: Jan 28 2025 build only (`MasterRelease Jan 28 2025 16:45:59`, image base `0x400000`, no
  ASLR). Put every address in the code with a comment, and on the wiki pages `Loader`, `Executable` or
  `Debug-Menu`.
* **Coordinates**: use the game's world units and axes everywhere: Y up, floor at `Y = 0` on the ground floor
  of a room, the same values as `unit + 0x40` and `.bscn` `trans`. Step 2 confirms the axes, the unit
  (the enemy code treats it as cm), the sign of the facing angle, and how the `loctbl` `pos` relates to world
  space. Until then, record raw values next to converted ones.
* **Rooms**: use the scene code (`tr05`, `sh0e`). A `bgchange.bct2` variant is its own scene with a pointer to
  its base room. Door targets name the base room, as the opcodes do.
* **Generated data** is never edited by hand. Corrections go in an overrides file with a comment, as in
  `tools/map/overrides.jsonc`.
* **Tests**: every step adds tests to `test/BioRand.RE0.Tests`. Tests that need game files follow the existing
  `*GameDataTests` pattern and skip when the game folder is absent.
* **Commits and PRs**: one PR per issue, based on `staging`. The PR names the issue and the wiki page.

---

## 3. What exists already (on `origin/staging`)

| Piece | Where | Use it for |
|-------|-------|------------|
| `.sbc` collision parser: vertices, faces with normals, layer masks (`PrimaryWallMask 0x1`, `EnemyWallMask 0x4`), clearance measurement | `IntelOrca.Biohazard.Mt.Collision.RoomCollision` in `lib/biohazard-utils` (`FromSceneArc`, entry `scene\scr\<room>a.sbc`); the RE0 copy `src/BioRand.RE0/Randomization/RoomCollision.cs` was removed in `biorand/re0#104` | Step 1 floor and walls |
| `.bscn` XFS reader that only counts `mEntry` | `src/loader/src/enhanced/scene_format.h`, `src/loader/test/scene_format_test.cpp` | Step 1 (extend it, or port it to C#) |
| `mEntry` layout: three `(trans, rot)` pairs of `0x20` bytes (`float trans[3], u32 1, float rot[3], u32`), heading `= -rot0.y`, `trans2` = partner | wiki `Door-Target-Patching` §5 and the "`.bscn` mEntry in the file" note | Step 1 entries |
| Door tables and rules | `src/BioRand.RE0/Doors/DoorTable.cs`, `DoorRules.cs` | Steps 1 and 4 expected targets |
| `.bes2` header, trigger table, opcodes (`door 0x038`, `door_camera 0x039`, `door_no_fade_out 0x0CD`, `key_check 0x040`, flags), trigger conditions (`2` examine, `4` enter zone, `6` entry, `8` use item, `14` either character, `30` Hookshot, `31` door, `35` camera cut) | wiki `Room-Script-Format` §3–§5 | Step 1 zones |
| `.evc2` (XFS, triangles of 3 padded `vec4`; suffixes `b`, `c`, `d`, `f`; `b` = interaction and door zones), `.mloc`, `bgchange.bct2`, multi-zone rooms | wiki `Room-Script-Format` §7–§9 | Step 1 |
| Room graph: doors, locks, keys, splits, one-way doors, character-only areas | `src/BioRand.RE0/data/map.json` from `tools/map` (`overrides.jsonc`) | Steps 1, 4, 5 |
| Pickups and enemies (`loctbl0100`, record type `0x71` = item) | `ArrangeFile` / `LocTbl` in `lib/biohazard-utils` (`re0` branch, `src/IntelOrca.Biohazard/Mt/Arrange`) | Step 1 pickups |
| Loader room hooks: `room load: <code>`, `room=<code>` when playable; `cRoomPhaseMain::update` hook (sub-state `+0x08 == 2` = normal play) | `src/loader/src/enhanced/room.cpp`, wiki `Loader` | Step 3 |
| Debug options: `warp`, `warp_list` + F9, `warp_delay_ms`, `give`, spawn log (`spawn: rec <room>/<i> ... pos=x,y,z unit=...`) | `room.cpp`, `spawn.cpp`, wiki `Loader` § Debug options | Steps 3, 4 |
| F5 debug menu: room jump with entry check, save anywhere, invincibility, inventory edit | `debugmenu.cpp`, wiki `Debug-Menu` | Steps 3, 5 |
| Addresses already used: `sPlayer* 0xDCBF3C` (`+0x2C` controlled unit, `+0x3C` partner), unit `+0x40` position `float[3]`, `+0x1030` HP, `+0x68C4` flags; `sItem* 0xDCBF44` (bags `+0x20` Rebecca, `+0x60` Billy, items at bag `+4`); `sFlag* 0xDCC014` (`getFlag 0x59B8D0`); `sArrange* 0xDCC010`; `sGameChara* 0xDCC0D0`; `sRoomControl* 0xDCBEB4`; `sSaveManager* 0xDCC018` | `debugmenu.cpp`, `spawn.cpp`, wiki `Loader`, `Executable` | Step 3 snapshot |
| Input hook: `IDirectInput8::CreateDevice` wrapped; `GetDeviceState` (9) and `GetDeviceData` (10) replaced in the device vtable (the menu zeroes input there) | `proxy.cpp`, `debugmenu.cpp`, wiki `Debug-Menu` § How it works | Step 3 input |
| In-game seed check: installs a seed, warps through rooms with randomized pickups or enemies, compares the spawn log with the spoiler JSON, restarts after a crash, writes `report.md` / `report.json` (#72) | `tools/verify-seed.ps1`, wiki `Workflow` | Step 4 builds on it |
| Static playthrough check over the graph (1000 seeds in tests) | `test/BioRand.RE0.Tests/PlaythroughChecker.cs` | Step 5 compares with it |
| Harness: start, keys, screenshots, log | `tools/Re0Harness.psm1`, `tools/boot-new-game.ps1`, `tools/README.md` | All in-game steps |

Missing: nothing walks. The game never checks that a door leads where the seed says, that a pickup can be
reached, or that a seed can be finished. Door targets were checked by hand (wiki `Graph-Design`, "Verified in
game").

---

## 4. Arklay reference (read `origin/main`, don't copy code)

| What | Where | Take from it |
|------|-------|--------------|
| Bot overview | `mods/bot/README.md` (1746 lines). Read "Planner" (line 81), "Combat" (511), "Saving and reloading" (811), "Menu skills" (948), "API" (1363), "World model" (1428), "Room metadata" (1490), "Story parameters" (1552) | The overall design: a planner that only sends input, a priority order, room facts kept out of the code |
| Input-only rule | `mods/bot/README.md` intro; unit test `bot_ctx_has_no_state_changing_method_but_input` | A test that fails if the bot gets any method that writes state |
| Path finding | `src/engine/bot.rs` (A* over a 65x65 collision grid, `find_grid_path_with`, line smoothing) and `src/engine/bot/steer.rs` (cost per cell, enemy zones) | A* on a grid built from the `.sbc` floor |
| World model | `src/engine/bot/world.rs` (rules at the top of the file) | Seen, visited, traversed and locked doors; how a press is credited; when an item counts as taken; the frontier |
| Reaching a zone | `mods/bot/bot/nav.lua` | Approach points around a zone, facing it, pressing, giving up on one side and trying the next |
| Room facts | `mods/bot/room/<id>/bot.xml` (e.g. `101`), `mods/bot/params/re1.xml` | `avoid`, `revisit`, `fight`, `leave`, puzzle steps, story parameters |
| Combat data | `mods/bot/knowledge/re1.xml` | Data per enemy and per weapon, each with its source |
| Record and replay | `scripts/bot-room-record.lua`, `scripts/bot-room-play.lua`, `scripts/bot-rooms.py` | A save and the bot's memory at every room entry; replay one room over many seeds |
| Batch and coverage | `scripts/bot-batch.sh`, `bot-coverage.py`, `bot-routes.py` | Comparing over seeds, room coverage reports |
| Randomizer checks | `src/biorand/verify.rs`, `scripts/biorand-sweep.sh` | Plan-level sweep plus pack-level check |
| Room model (step 6) | `src/rdt2.rs`, `src/state.rs` (`Sca`, `ScaRect`, `Zone`, `ZoneGate`, `FootstepZone`), `src/room/xml.rs`, `src/door.rs` | Export target |

Differences to keep in mind:
* Arklay runs headless and much faster than real time (a game's 557 rooms replay in 16 s). RE0 runs in real
  time, one game per Windows machine. Use warps and room-entry saves so a test never walks more than it needs
  to.
* RE0 has no item box: items are dropped on the floor. It has two characters with six slots each, partner
  switching, hand-over, and forced splits. The bot needs skills for these that Arklay's bot doesn't have.

---

## 5. Room file schema (`data/rooms/<scene>.json`)

Version the format and document it on the wiki page `Room-Data-Format`. Fields:

```jsonc
{
  "format": 1,
  "scene": "tr05",                  // scene code
  "room": 5,                        // engine room id (0..174)
  "base": null,                     // base scene code when this is a bgchange variant
  "variantOf": [],                  // for a base room: [{ "scene": "tr1f", "flag": 123 }]
  "name": "Cabin",                  // from wiki Room-IDs / RoomIds.cs
  "bounds": { "min": [x, y, z], "max": [x, y, z] },
  "floors": [                       // walkable floor, grouped by height level
    { "level": 0, "y": 0.0, "triangles": [[[x,y,z],[x,y,z],[x,y,z]], ...] }
  ],
  "walls": [                        // vertical faces, with the raw layer mask
    { "mask": 1, "triangles": [...] }
  ],
  "grid": {                         // ready for A*: player-walkable cells
    "cell": 25.0, "origin": [x, z], "width": W, "depth": D,
    "levels": [{ "level": 0, "walkable": "<base64 bitmap>" }]
  },
  "entries": [                      // .bscn mEntry
    { "index": 0, "pos": [x,y,z], "rot": [x,y,z], "heading": 0.0,
      "partnerPos": [x,y,z], "partnerRot": [x,y,z], "demoOnly": false }
  ],
  "cameras": [                      // .bscn cuts + .mloc floor id
    { "index": 0, "floorId": 9, "pos": [x,y,z], "target": [x,y,z] }
  ],
  "zones": [                        // <scene>b.evc2 polygons, linked to .bes2 triggers
    { "index": 3, "triangles": [...], "center": [x,y,z],
      "triggers": [
        { "trigger": 7, "cond": 31, "kind": "door",
          "door": { "target": "tr06", "entry": 0, "model": 12, "dir": 0, "opcode": "door" },
          "key": 65,                // key_check item, or null
          "flagsRead": [94], "flagsSet": [], "character": "any" }
      ] }
  ],
  "otherZones": { "c": [...], "d": [...], "f": [...] },   // until their meaning is known
  "pickups": [                      // loctbl0100 type 0x71
    { "id": 4, "item": 32, "amount": 15, "pos": [x,y,z], "rawPos": [x,y,z],
      "spawnFlag": 0, "mapLocation": "tr05/4", "onFloor": true }
  ],
  "enemies": [                      // loctbl0100 enemy records (types 0x10..0x6F)
    { "id": 1, "type": 22, "pos": [x,y,z], "flag": 4 }
  ],
  "scriptPickups": [ { "trigger": 3, "item": 43 } ],      // items a .bes2 gives (map.json id 100 + trigger)
  "notes": []                       // what the generator could not resolve
}
```

* `kind` is one of `door`, `examine`, `use-item`, `enter`, `either-enter`, `hookshot`, `entry`, `camera`,
  `pickup` or `other`, and is derived from `cond` and the opcodes the trigger runs.
* Door triggers cover cond `31` (220 standard doors), `4` (walk-through and stairs), `2` (ladders, vents,
  gondola), `8` and `30` (item use, Hookshot) and `6` (`ch20` auto-exit).
* `character` comes from the character checks in the trigger's bytecode (`NotOnSomeBody` and related opcodes,
  wiki `Room-Script-Format` §4).

---

## 6. Steps (one issue each)

### Step 1. Room data extractor: `tools/rooms` → `data/rooms/<scene>.json`

Depends on: nothing.

Tasks:
1. **`.bscn`**: a C# XFS reader in `lib/biohazard-utils` (`Mt/Xfs`, `Mt/Scene`), ported from `scene_format.h`.
   Read every `mEntry` (three `(trans, rot)` pairs) and the camera cuts. Mark demo-only entries
   (`trans0 == (0, 0, -0.0)`, e.g. `tr02:5`, `sh00:9`). Wiki: new page `Scene-Format` with every field of the
   root, entry and camera classes, plus anything still unknown.
2. **`.sbc`**: move `RoomCollision` into `lib/biohazard-utils` (or reference it from there) and add a floor
   export: faces with `|normal.y| > 0.7` are floor, grouped into levels by height; the rest are walls. Build the
   walk grid by sampling floor at the cell centre and checking the player radius against walls (layer mask
   `0x1`). Find the player radius in the exe, or measure it in step 2. Wiki: new page `Collision-Format` with
   the header (`0xA4`), BVH (`0x80`), face (32 bytes), vertex (16), layer (32) and pair (10) records and the
   meaning of each mask bit found.
3. **`.evc2`**: read all four suffixes. Record `b` zones by index. For `c`, `d` and `f`, find what reads them
   (the exe or the scripts), then write it on the wiki under `Room-Script-Format` §7.
4. **Join zones, triggers and opcodes**: walk each trigger's code with the existing `.bes2` disassembler,
   following jumps and `gosub` and skipping unreachable blocks (wiki §3, "CFG reachability caveat"). Collect the
   door opcodes, `key_check`, the flags read and set, item gives and character checks. Assign each trigger to
   its zone through `param1`.
5. **Pickups and enemies** from `loctbl0100`, with raw and world positions, the `map.json` location id, and
   whether the position lies on the walkable floor.
6. **Variants**: one file per scene, including the `bgchange` variants, each linked to its base room.
7. **Generator** at `tools/rooms/generate-rooms.cs` (same CLI style as `tools/map`: `--game`, `--out`), with
   `tools/rooms/overrides.jsonc` for corrections and `tools/rooms/README.md`.

Done means:
* All 109 main-game scenes and their variants generate with no unexplained `notes`.
* Every door opcode in the 109 scripts belongs to exactly one zone in the right scene, and its target matches
  `map.json` / `DoorTable.cs`.
* Every non-placeholder pickup is on walkable floor, within the player's reach of a cell the A* grid can reach.
  Placeholders such as `bt02/5` are listed as such.
* Every door's arrival entry is on walkable floor in the target room.
* Tests: unit tests for each parser on small fixtures, plus game-data tests for the checks above. The same game
  files always produce byte-identical output.
* Wiki pages `Scene-Format`, `Collision-Format` and `Room-Data-Format` exist, and `Room-Script-Format` §7 is
  updated.

Can be split into: 1a `.bscn`, 1b `.sbc` and the grid, 1c `.evc2` and the zone/trigger/door join, 1d the
generator and its tests.

### Step 2. Room viewer and check against the game

Depends on: step 1.

Tasks:
1. `tools/rooms/render-room.cs --scene tr05 --out tr05.svg`: draw the room from above, with floor per level,
   walls, the grid, labelled zones (kind and target), entries with heading arrows, pickups and enemies. Also an
   index page with every room.
2. Check about 8 rooms in the game: a plain room, a stairs room, a room with two floors (`sh0e`), a variant
   (`tr1f`), a room with a ladder or vent, a room with only Billy's or only Rebecca's doors, a room where the
   characters are split, and a train car. For each:
   * Warp to each entry and compare the player position from the F5 menu with `entries[i].pos`.
   * Walk to each door until its prompt shows, read the position, and check it lies on the matching zone.
   * Read each pickup's position from the spawn log and compare it with `pickups[i].pos`.
3. From these checks, settle the coordinate system on the wiki (`Room-Data-Format` § Coordinates): axes, unit,
   heading sign, and the transform from `loctbl` `pos` to world space. Measure the player radius and the action
   reach: how far in front of the player a zone still fires.

Done means: the SVGs match the screenshots of the 8 rooms. The coordinate rules and the measured radius and
reach are on the wiki and written into the generator's constants.

### Step 3. Loader bot channel: snapshot out, input in

Depends on: nothing; can run alongside steps 1 and 2.

Tasks:
1. **Channel**: a named pipe `\\.\pipe\re0-enhanced-bot`, opened only when `enhanced-debug.ini` has `bot=1`. The game
   thread writes one snapshot per frame from the `cRoomPhaseMain::update` hook and from a hook that runs in
   every phase (title, menus, events, door scenes), so the bot always knows what is on screen. Use a binary
   format with a version and a frame counter, documented in `src/loader/src/enhanced/bot_format.h` and on the wiki page
   `Bot-Channel`.
2. **Snapshot fields**:
   * frame number, game phase, room phase sub-state, and whether the player is in control
   * scene code, room id and the `mEntry` the room was entered by (from the hook in the room change)
   * controlled character (Rebecca or Billy), both units' position, heading, HP, status (poison, dying), and
     whether the partner follows (TEAM mode, `sPlayer + 0x40`)
   * both bags (`id`, `count` × 6) and the equipped weapon for each character
   * the story flags (the whole `sFlag` bit array, or the ranges in use) and the enemy, act and display flags
   * live units from `sGameChara`: type, position, HP, state, arrange slot
   * pickups still in the room (arrange records with live units) and items dropped on the floor
   * UI state: message box open (with text id), a yes/no prompt and its cursor, the inventory screen and its
     cursor, the map, the file reader, the typewriter save screen, a door animation, a movie or cutscene
     (skippable or not), game over
   * the camera cut that is active
   Find each address in the exe, keep the reads under SEH like `spawn.cpp`, and document them on `Executable`.
3. **Input**: the bot sends the keyboard state it wants for the next frame. The loader puts it in through the
   existing `GetDeviceState` / `GetDeviceData` hooks, so the game window does not need focus. Set the game to
   the original "tank" controls, which do not depend on the camera, and record how on the wiki (config file or
   options screen).
4. **Debug actions on the channel**: warp (room and entry), give an item to a character, set or clear a flag
   (new: through the flag setter the `FlagSet` opcode uses), save to a slot, load a slot, and switch the
   controlled character. All of these are queued and run in the room hook, like the menu's actions. They are
   for test set-up only.
5. **Time**: the frame counter is the bot's clock. Optional, only if it is safe: a speed multiplier that runs
   more game frames per real frame. Investigate it, record what you find on the wiki, and keep it off by
   default.
6. A small C# client library, `tools/bot/Channel`, and a PowerShell wrapper in `Re0Harness.psm1`
   (`Get-Re0Snapshot`, `Send-Re0Input`).

Done means:
* In the harness, a script reads the snapshot every frame while a human plays and logs the values. Room,
  position, HP, bags, flags, enemies and every UI state match what is on screen in about 5 rooms, including a
  door, an item pickup prompt, the inventory and a cutscene.
* Keys sent through the channel move the character with the window unfocused.
* Each debug action works and is logged.
* With `bot=0`, or without `enhanced-debug.ini`, nothing is hooked.
* Wiki pages `Bot-Channel` and `Executable` are updated, and the loader unit tests cover the snapshot format.

### Step 4. Bot v0: door sweep (the first real time saver)

Depends on: steps 1, 2 and 3.

Tasks:
1. `tools/bot` (C#, .NET 10), command `door-sweep --seed <zip> [--rooms ...]`. Read the seed's door table
   (spoiler JSON and the `Doors` section of `log.txt` in `mods/biorand.zip`), `map.json` and `data/rooms/*.json`.
2. **Skills**, modelled on Arklay's `nav.lua`:
   * `walkTo(point)`: A* on the room grid at the player's floor level, then tank-control steering with checks
     on progress and on getting stuck
   * `pressZone(zone)`: approach points on each side of the zone, face its centre, press action, wait for a
     result (prompt, door animation, room change), and try the next side on failure
   * `answerPrompt(yes|no)`, `skipEvent()`, `waitForControl()`
3. **For each door of the seed**:
   1. Warp to the room's entry nearest the door.
   2. Set up whatever the door needs: give the key through the debug action, set the flags from `map.json`,
      switch to the right character.
   3. Walk to the zone, press, and confirm the key prompt.
   4. Compare the arrival with what the spoiler says: the room, then the entry (the nearest `mEntry.trans0`
      to the arrival position).
4. **Report**: one row per door with door, expected, arrived, ticks, result and failure reason (`unreachable`,
   `no prompt`, `wrong room`, `wrong entry`, `crash`, `timeout`). Add the rows to `tools/verify-seed.ps1`'s
   `report.md` / `report.json`, either as a `-Doors` mode that calls the bot or by having the bot reuse the
   script's install, boot, crash restart and clean-up.
5. Screenshots on failure, and the bot log next to the loader log.

Done means:
* A vanilla game sweeps every door with zero false failures, so the tool is believable.
* A door-randomized seed (coop and solo) sweeps fully, and any real failure is shown to be real.
* The run time per door is in the report. The wiki page `Workflow` § Verifying a seed explains how to run it.

### Step 5. Bot v1: explorer, playthrough and per-room replay

Depends on: step 4.

Tasks:
1. **World model**, after `src/engine/bot/world.rs`: rooms seen and visited, doors seen, locked and traversed,
   pickups seen and taken, and a frontier. Keys and locks come from `map.json` and the seed's spoiler.
   Arklay's bot has to discover them; ours knows the seed, which makes planning simpler. Pick the next goal by
   a route over the graph, like `PlaythroughChecker` does.
2. **Room facts** in `data/rooms/<scene>.bot.json`, for what the data can't tell the bot: puzzle steps (the
   tablets, the dial and the Hookshot spots), where to switch character, hand-overs, forced splits, rooms to
   avoid until a flag is set, and cutscenes that need input. Start from the comments in
   `tools/map/overrides.jsonc` and wiki `Billy-and-Rebecca-Splits`. Keep the format close to Arklay's `bot.xml`
   (`avoid`, `revisit`, `fight`, `leave`, `interact`, `use`, `answer`).
3. **Skills RE0 needs and Arklay doesn't**:
   * dropping items to make room, and remembering where they were dropped
   * handing items to the partner
   * switching character
   * partner follow and stay
   * walking each character separately during splits
4. **Survival and combat**: heal under a threshold, keep ammunition for bosses, and fight or run per enemy,
   from a `knowledge.json` like Arklay's `knowledge/re1.xml`. Each value says where it came from: the exe, the
   enemy data, or a measurement.
5. **Saving and reloading**: save at typewriters through the game's own screen. On death, reload the last save
   and remember where it died. With `--assist`, invincibility from the debug menu is allowed and the report
   says so.
6. **Record and replay**: during a full run, save to a slot at every room entry (through the debug save
   action) and write the bot's memory next to it. `replay --room sh0e --scenes ...` loads a scene and plays
   only that room, then reports ticks, damage, deaths and the exit taken.
7. **Commands**: `play --seed <zip>` (the full run and its report) and `replay`. Report the result, the rooms
   visited, the time, deaths and the reason for stopping.

Done means:
* The bot finishes a vanilla Normal game.
* It finishes 3 randomized seeds (items and enemies, plus doors in coop) without a human.
* The #28 playtest can be reproduced with `play`.
* Every failure in the report names its room and a reason.
* Wiki: new page `Bot` covering how it works, the room facts, the skills and how to run it.

### Step 6. Later: RE0 rooms as data in the Arklay system

Schema research, the field mapping and the decisions it needs are on [Arklay Export](Arklay-Export.md).

Depends on: step 1, with step 2's coordinate rules. Not urgent: do it after steps 1–5.

Purpose: Arklay's room tooling can use RE0's rooms as data: the room format, the debug views of cameras,
collision and zones, map and room graph data, and the bot's room facts and pathing data. This is not about
playing RE0 in Arklay. No `.bes2` VM, no RE0 enemies and no partner mechanics are needed.

Tasks:
1. `tools/rooms/export-arklay.cs`: write `room/<id>/room.xml` (and, if wanted, an RE2-dialect `.rdt` that
   Arklay's `src/rdt2.rs` reads):
   * floor and walls → SCA rectangles per floor level: cover the blocked cells of the grid with as few boxes
     as possible, and use triangles or rounded shapes where needed
   * cameras → RID records
   * camera switch zones → RVD records, derived from the cond `35` camera triggers or from which camera sees
     which cells
   * zones → Arklay's door and action zones
   * entries → door targets and spawn points
   * the HD backgrounds per camera cut → the cut images
2. Export the room graph and room facts as well: doors with targets and locks from `map.json`, and the bot's
   room facts from step 5, in the shapes Arklay uses (`biorand/map.xml` and `room/<id>/random.xml`, see
   `scripts/biorand-convert-rdt.py` and `crates/arklay-biorand/src/map.rs`; `mods/bot/room/<id>/bot.xml`).
3. Agree the room id mapping, the folder layout and which Arklay tools should read RE0 rooms with Arklay's
   maintainer before writing the exporter. Some may need a small change on Arklay's side to accept an RE0 room,
   such as `arklay verify`, the room debug views and the bot's room metadata reader.

Done means: Arklay's tools read every exported RE0 room without errors, and its debug views show the cameras,
collision, zones and door targets in the right places for the 8 rooms checked in step 2. Gameplay in Arklay is
not a goal.

---

## 7. Risks and open questions

| Risk or question | How to settle it | Step |
|------------------|------------------|------|
| Meaning of `.evc2` `c`, `d`, `f` | Find the code that loads each suffix, then test in game | 1 |
| Camera switch zones may not be stored as zones in RE0 | Read how a camera cut is chosen (cond `35`, the `.bscn` cameras) | 1, 6 |
| `loctbl` `pos` may not be in world units (spawn log shows `pos=231,42,28`) | Compare with the live unit position in step 2 | 1, 2 |
| Player radius and action reach unknown | Measure in game (step 2), then find them in the exe | 2 |
| Snapshot addresses for UI state (prompts, menus, cutscenes) | Ghidra on the Jan 28 2025 exe, following the phase objects | 3 |
| A game speed-up may be unsafe | Optional; off by default; record what you find | 3 |
| Real time is slow (about 30 frames a second, one game per machine) | Warps, room-entry saves, room replay, and a second test machine (#4) | 4, 5 |
| Warps skip the story, so some rooms load black or play an event (`tr0c:0`, `pl11:0`, `bt00`) | Warp to another entry, or set the room's flags first; list them in the room facts | 4 |
| Instant-kill attacks ignore invincibility (Hunter, Plague Crawler, #60) | The bot avoids them; the report never counts them as door failures | 4, 5 |
| Wine on Linux (#5) would allow more test machines | Out of scope; a later win | 4, 5 |

---

## 8. Issue list

| Step | GitHub | Title | Depends on | Labels | Assignees |
|------|--------|-------|------------|--------|-----------|
| 1 | [#93](https://github.com/biorand/re0/issues/93) | Room data: extract floor, walls, entries, cameras, zones and pickups to `data/rooms` | none (tracks `1a`–`1d`) | `area:formats`, `p1`, `epic` | Namsku |
| 1a | [#89](https://github.com/biorand/re0/issues/89) | `.bscn` XFS reader: `mEntry` and cameras (wiki `Scene-Format`) | none | `area:formats` | Namsku |
| 1b | [#90](https://github.com/biorand/re0/issues/90) | `.sbc` floor and wall export and walk grid (wiki `Collision-Format`) | none | `area:formats` | Namsku |
| 1c | [#91](https://github.com/biorand/re0/issues/91) | Join `.evc2` zones, `.bes2` triggers and door opcodes | [#89](https://github.com/biorand/re0/issues/89) | `area:formats`, `area:doors`, `blocked` | Namsku |
| 1d | [#92](https://github.com/biorand/re0/issues/92) | `tools/rooms` generator, overrides, game-data tests (wiki `Room-Data-Format`) | [#89](https://github.com/biorand/re0/issues/89), [#90](https://github.com/biorand/re0/issues/90), [#91](https://github.com/biorand/re0/issues/91) | `area:formats`, `blocked` | Namsku |
| 2 | [#94](https://github.com/biorand/re0/issues/94) | Room viewer (SVG) and in-game position check; settle coordinates | [#93](https://github.com/biorand/re0/issues/93) ([#92](https://github.com/biorand/re0/issues/92)) | `area:research`, `p1`, `blocked` | Namsku, IntelOrca |
| 3 | [#95](https://github.com/biorand/re0/issues/95) | Loader bot channel: snapshot, input, debug actions (wiki `Bot-Channel`) | none | `area:loader`, `p1` | Namsku, IntelOrca |
| 4 | [#96](https://github.com/biorand/re0/issues/96) | Bot v0: door sweep in `verify-seed.ps1` report | [#93](https://github.com/biorand/re0/issues/93), [#94](https://github.com/biorand/re0/issues/94), [#95](https://github.com/biorand/re0/issues/95) | `area:infra`, `area:doors`, `p1`, `blocked` | Namsku, IntelOrca |
| 5 | [#97](https://github.com/biorand/re0/issues/97) | Bot v1: explorer, playthrough, room replay (wiki `Bot`) | [#96](https://github.com/biorand/re0/issues/96) | `area:infra`, `blocked` | Namsku, IntelOrca |
| 6 | [#98](https://github.com/biorand/re0/issues/98) | Later: RE0 rooms as data in Arklay (`room.xml` / `.rdt`, graph, room facts) | [#93](https://github.com/biorand/re0/issues/93), [#94](https://github.com/biorand/re0/issues/94) | `area:formats`, `stretch`, `blocked` | Namsku |

Labels are the repo's existing ones. Steps 1 and 3 can run in parallel with two agents. Step 4 is where the bot starts saving time.
