# Workflow

* **Tasks**: GitHub issues. Who works on what = **assignee** (`IntelOrca` or `Namsku`).
* **Labels**: `area:research`, `area:formats`, `area:loader`, `area:graph`, `area:items`, `area:enemies`, `area:doors`, `area:cloud`, `area:infra`; priority `p0` (must ship), `p1`, `stretch`; `blocked`; `epic`.
* **Milestones**: M0–M6, see [Plan](Plan.md).
* **Code**: short branches, then a PR to `staging` (the default branch; merging deploys to beta). Format code goes to `biorand/biohazard-utils` on the `re0` branch.
* **Knowledge**: findings go on this wiki. An issue's closing comment links to the wiki page it updated.
  * Agents edit the wiki through git: `git clone https://github.com/biorand/re0-wiki.git`
  * This repo is public; `biorand/re0` (source, issues, PRs) is private, so its links only open for the team.
  * Pages are plain Markdown files. Link them as `[Item Box](Item-Box.md#save-data)`, not `[[Item Box]]`, and list new pages in [README](README.md).
  * Tables (IDs, offsets) as markdown tables; formats as C-style struct definitions with offsets.
  * Always state the exe build (all addresses assume **Jan 28 2025**, image base `0x400000`, no ASLR).
* **Third-party code**: link it, learn from it, never copy it into our code.

## Verifying research

A research finding counts as verified once it has been demonstrated in-game. For example, edit one item pickup through a mod's arc and see it change in game. Write down how it was verified.

## .NET test suite

```sh
dotnet test biorand-re0.slnx
```

* Tests marked `[GameDataFact]` and `[Re0Fact]` read vanilla game files from `RE0_GAME_DIR` (skipped when unset). Tests marked `[LoaderFact]` require `src/BioRand.RE0/data/dinput8.dll` (built with `tools/build-loader.sh` (Docker/MinGW) or `src/loader/build.ps1` (Windows/MSVC); see [Loader § Building](Loader.md#building)); CI requires the embedded loader via `-p:RequireLoader=true` and `RE0_REQUIRE_LOADER=true`.
* **Multi-seed real-map tests** (`RealMapTests`, `DoorRandomizerTests`, `DoorSoundnessTests`, `RealMapAuditTests`) share the `[Collection(SeedTestCollection.Name)]` xUnit collection and iterate via `SeedParallel.For` rather than bare `Parallel.For(0, count, ...)` ([#78](https://github.com/biorand/re0/issues/78)).
  * `IntelOrca.Biohazard.BioRand.Common`'s `Graph.GenerateRoute` (`RouteFinder` / `RouteSolver`) is single-threaded and allocation-heavy across immutable state trees (hundreds of milliseconds per real-map seed).
  * Calling `Parallel.For` without `MaxDegreeOfParallelism` passes `int.MaxValue` replicas to .NET's `TaskReplicator`; combined with concurrent xUnit collections and single-heap Workstation GC, this triggers `PortableThreadPool` thread injection, stop-the-world Gen0/Gen2 GC thrashing, multi-GB RSS growth, and stalls on multi-core hosts.
  * `BioRand.RE0.Tests.csproj` enables `<ServerGarbageCollection>true</ServerGarbageCollection>` (DATAS in .NET 10), `SeedTestCollection` prevents overlapping multi-seed suites, and `SeedParallel` bounds workers via `Math.Clamp(Environment.ProcessorCount, 1, GCSettings.IsServerGC ? 8 : 4)`.
* **Line endings on Windows.** `.gitattributes` forces LF for the committed JSON under `data/`, `src/BioRand.RE0/data/` and `test/BioRand.RE0.Tests/data/` ([#117](https://github.com/biorand/re0/issues/117)). A checkout made with `core.autocrlf=true` before that change keeps its CRLF copies even though `git status` is clean, and `RoomDataGameDataTests.Generator_IsDeterministic_AndMatchesCommittedRoomData` fails with `Differs: …data\rooms\…`. Neither `git checkout -- <file>` on its own nor `git add --renormalize` rewrites them. To refresh them:
  1. List the affected files (the lines showing `w/crlf`): `git ls-files --eol -- data src/BioRand.RE0/data test/BioRand.RE0.Tests/data`
  2. Save local edits first: `git status --short -- <file>` must print nothing. If it lists the file, commit it or copy your version outside the repo, because the next step discards uncommitted changes.
  3. For each affected file, delete it and restore it: `rm <file>`, then `git checkout -- <file>`.

## In-game test harness

`tools/` in the repo lets an agent run and check the game on Windows without a human. PowerShell 7.

```powershell
$env:RE0_GAME_DIR = '<Resident Evil 0 install folder>'
$env:RE0_SHOT_DIR = '<screenshot folder>'      # default: ./shots
./tools/boot-new-game.ps1 -Walk -Close         # new game on Normal, screenshot of the first room
./tools/boot-new-game.ps1 -Warp tr05:0 -Close  # ... then warp to tr05 entry 0, screenshot warp-tr05.png
```

**Warping** needs the loader (`dinput8.dll`) in the game folder, e.g. from an extracted seed zip or a `src/loader/build.ps1` build. `-Warp <room>:<entry>` writes `<game>\enhanced-debug.ini`. The loader then changes room the way a door does, about 1.5 s after the new game's first room becomes playable. The script waits for the loader's `room=<room>` log line, takes the screenshot and deletes `enhanced-debug.ini` again. A boot plus warp takes about 50 s, and the target room has its normal scripts, enemies and pickups. For a warp hotkey (F9 cycles through a list) and giving items, call `Set-Re0Debug -WarpList ... -Give ...` before booting. See [Loader § Debug options](Loader.md#debug-options-enhanced-debugini).

`tools/Re0Harness.psm1` (`Import-Module ./tools/Re0Harness.psm1`):

| Function | What it does |
|----------|--------------|
| `Start-Re0 [-Warp <room>:<entry>]` | Launches `steam://rungameid/339340` (or `RE0_LAUNCHER`, see [below](#without-the-steam-client-windows)), waits for the `re0hd` window. Refuses to start a second instance. `-Warp` sets `warp=` in `enhanced-debug.ini` first and keeps its other options. |
| `Set-Re0Debug [-Warp] [-WarpList] [-Give] [-WarpDelayMs]` / `Clear-Re0Debug` | Write or delete the loader's `<game>\enhanced-debug.ini`. The loader reads it at launch. |
| `Wait-Re0Room [<code>] [-Skip n]` | Waits for the loader's `room=<code>` line (the room is playable) and returns the code. `-Skip` ignores earlier log lines. |
| `Stop-Re0` | Closes the window, kills the process after a timeout. |
| `Send-Re0Key <key> [-HoldMs] [-Count]` | Focuses the window and presses keys with `SendInput` hardware scan codes. DirectInput ignores window messages, so posting `WM_KEYDOWN` does not work. |
| `Save-Re0Screenshot <name> [-Scale 0.5]` | Copies the window's client area from the screen to `<name>.png`. Use `-Scale 0.25` for cheap checks. |
| `Get-Re0Brightness [-Region x0,y0,x1,y1]` / `Wait-Re0Brightness` | Mean luma, to wait for fades and black screens. |
| `Get-Re0RowBrightness`, `Get-Re0HighlightedRow`, `Wait-Re0Menu`, `Select-Re0MenuRow` | Find which menu row is highlighted (brightest text) and move the cursor to a row. |
| `Get-Re0Log [-Tail n]` / `Wait-Re0Log <regex>` | Read the loader's `enhanced.log` in the game folder. |
| `Start-Re0 -Instance A` / `-GameDir <dir>` | Co-op: starts `<RE0_COOP_ROOT>\A\re0hd.exe` (or `<dir>\re0hd.exe`) directly, next to other instances, and makes it the current instance. Only a running process from the same folder stops it. `-Arguments '--host 127.0.0.1:27350 --name A'` passes the game's command line (a co-op session); without `--host` / `--join` the folder's `enhanced-debug.ini` needs a `[coop]` section to run next to another instance. |
| `Use-Re0Instance -Instance B` / `-GameDir <dir>` / no argument | Switches the current instance. The other functions then use its folder (ini, log), its process and window (matched by exe path), and its bot pipe (`bot_pipe=` from its `enhanced-debug.ini`). Bot sessions are kept per pipe, so both instances can stay connected. |
| `Set-Re0WindowPosition -X -Y` | Moves the current instance's window (physical pixels), e.g. A at 0, 0 and B at 3840, 0 on a second monitor |
| `Set-Re0Debug -BotPipe <name>` / `Get-Re0BotPipeName` / `Get-Re0InstanceDir` | Writes `bot_pipe=` / reads it back / the folder of an instance |

Regions are fractions (0–1) of the client area, so they work at any 16:9 resolution.

### Two instances (co-op)

[Co-op](Co-op.md) tests run two game instances on one PC. Each instance gets its own folder: a copy of `re0hd.exe`, `steam_api.dll`, `steam_appid.txt` (`339340`), `nativePC` as a junction to the install, and the loader `dinput8.dll`. Keep the Steam install itself vanilla. The co-op session comes from the command line (`--host` / `--join`, [Co-op Network#settings](Co-op-Network.md#settings)); with it, or with a `[coop]` section in the folder's `enhanced-debug.ini` (the test switches, [Co-op#co-op-settings](Co-op.md#co-op-settings)), the loader renames the game's single-instance mutex `sGameMain` for each process. Give each folder a `enhanced-debug.ini` with `bot=1` and its own `bot_pipe=`:

```powershell
$env:RE0_COOP_ROOT = 'F:\re0-coop'           # holds A\ and B\
Import-Module ./tools/Re0Harness.psm1
Start-Re0 -Instance A -Arguments '--host 127.0.0.1:27350 --name A'; Set-Re0WindowPosition -X 0 -Y 0
Start-Re0 -Instance B -Arguments '--join 127.0.0.1:27350 --name B'; Set-Re0WindowPosition -X 3840 -Y 0
Use-Re0Instance -Instance B; Connect-Re0Bot; Get-Re0Snapshot   # \\.\pipe\re0-enhanced-bot-B
./tools/boot-new-game.ps1 -Instance A -Arguments '--host 127.0.0.1:27350 --name A'
./tools/boot-new-game.ps1 -Instance B -LoadSlot 5      # Load Game -> slot 5 -> Continue (reads the save only)
```

* An unfocused instance stops running unless a bot client is connected or it has a co-op session (`background=1` is a session default; `background=` in `enhanced-debug.ini [coop]` overrides it). Bot input still reaches it while it is unfocused. `Send-Re0Key` and screenshots focus the window first.
* Both instances share the user's Steam save. Load slots through the menus. Don't use the bot's `LoadSlot` on a branch without [#127](https://github.com/biorand/re0/pull/127): the old one calls `0x613CC0`, which overwrites the slot.
* `-LoadSlot N` loads a save through the menus. The load list ignores keys for a few seconds after it opens and needs ~600 ms between presses, and "Loading content" shows before Continue / Restart / Back; the script waits for both. Check `boot-load-slotN.png` if the wrong slot loads.
* A co-op session needs only `--host 127.0.0.1:27350` (A) and `--join 127.0.0.1:27350` (B) on the command line (`tools/coop-test.ps1`'s `Start-Pair` passes them). Test switches go in the `[coop]` section of `enhanced-debug.ini` (`Set-CoopDebug`). A status line at the bottom left shows the connection.
* PowerShell tool sessions that end close the bot pipe. Re-import the module and call `Use-Re0Instance` at the start of every script.
* **Aim, fire, inventory** (default keyboard, through the bot channel, also on an unfocused instance): hold `Shift` to aim (locks on the nearest enemy), `Shift`+`Space` to fire, `C` opens the status/inventory screen, `Esc` closes it. Tab, I and the pad's Start/Back/Y don't open it. The keys must be re-sent while held: `Send-Re0Hold -Keys Shift -Ms 700` sends them every 50 ms with a short TTL; `Send-Re0Fire -Count 3` aims and fires three times; `Open-Re0Inventory` / `Open-Re0Inventory -Close`. A grabbed or staggered character doesn't fire, so count the shots by the ammo in the bag (`(Get-Re0Snapshot).BillyBag.Slots`).
* Test setup for co-op combat: the bot's `SetInvincible -I0 1` on both, `WarpRoom` the host first (the host owns a room both are in), `SetBagSlot -I0 1 -I1 4 -I2 4 -I3 15` refills Billy's handgun (slot 4) in slot 5's bags.
* A Windows Firewall prompt (`PickerHost.exe`) takes the foreground, and focusing the game then fails. Cancel it with Esc (that keeps the block), and keep test programs on `127.0.0.1`.

### Without the Steam client (Windows)

The harness also runs on a Windows machine that has the game files but no Steam client. It uses the same [gbe_fork](https://github.com/Detanup01/gbe_fork) steamclient-mode emulator as [Linux and Wine](Linux-and-Wine.md) (same pinned release and sha256 as `tools/re0-wine.sh`); the exe stays unmodified. Set `RE0_LAUNCHER` to the emulator's loader, and `Start-Re0` (and so `boot-new-game.ps1` and `verify-seed.ps1`) starts that instead of `steam://`:

```powershell
$env:RE0_GAME_DIR = '<Resident Evil 0 install folder>'
$env:RE0_LAUNCHER = 'C:\biorand-steam\steamclient_loader_x86.exe'
./tools/verify-seed.ps1 -Seed out/biorand-re0-1234.zip
```

* **Emulator folder.** From the archive's `release/steamclient_experimental/` copy `steamclient.dll`, `steamclient64.dll`, `GameOverlayRenderer.dll`, `GameOverlayRenderer64.dll`, `steamclient_loader_x86.exe` and `extra_dlls/steamclient_extra_x86.dll` (the SteamStub patch; without it the game does not get past the DRM). Add `steam_settings/` as in [Linux and Wine](Linux-and-Wine.md) § How it works. `ColdClientLoader.ini`: `Exe=<game folder>\re0hd.exe`, `ExeRunDir=<game folder>`, `AppId=339340`, `SteamClientDll=steamclient.dll`, `SteamClient64Dll=steamclient64.dll`, `DllsToInjectFolder=extra_dlls`, `Mode=0`. The game runs from its own folder, so the seed, `enhanced.log` and `enhanced-debug.ini` are where the harness expects them. Write the ini with an editor or `Set-Content`, not `printf`: `printf` turns the `\r` of `\re0hd.exe` into a carriage return, and the loader then says *Couldn't find the requested Exe file*.
* **Windows Defender** removes the gbe_fork archive on download (`Trojan:Win32/Suschil!rfn`). On VirusTotal the pinned archive gets 25/56 detections, all generic or PUA labels (`Application.Generic`, ESET `Win64/GameHack.MH Potentially Unsafe Application`, Sophos `Generic Reputation PUA`) and no named malware family; CrowdStrike, SentinelOne, McAfee, TrendMicro and Fortinet report it clean. It is a Steam emulator plus an in-memory DRM patch, which is what the heuristics react to. Keep it in its own folder, add a Defender exclusion for that folder only (`Add-MpPreference -ExclusionPath <folder>`, needs admin), then download it again and check the sha256.
* **DirectX 9 runtime.** Steam installs the DirectX June 2010 redistributable on the first launch. Without it `re0hd.exe` sits at about 5 MB with no window: `csrss` shows *re0hd.exe - System Error: The code execution cannot proceed because d3dx9_43.dll was not found*, and the process waits for it (threads in `LpcReply`). Install Microsoft's [`directx_Jun2010_redist.exe`](https://download.microsoft.com/download/8/4/A/84A35BF1-DAFE-4AE8-82AF-AD2AE20B6B14/directx_Jun2010_redist.exe) (Authenticode-signed by Microsoft): `dx.exe /Q /T:<dir>`, then `<dir>\DXSETUP.exe /silent` as admin, and check that `C:\Windows\SysWOW64\d3dx9_43.dll` exists. winget's `Microsoft.DirectX` is an appx and does **not** install `d3dx9_43.dll`. The csrss dialog stays on screen after the process is gone; a normal-integrity process cannot close it (`BM_CLICK` is ignored), an elevated one can.
* **First start without save data.** The emulator keeps saves in `%APPDATA%\GSE Saves\339340\remote\data0.bin`, not in Steam Cloud, so a new machine starts with none. After the save-icon notice the game asks *No saved data exists. … Create new saved data?* (Yes selected) and then shows *Save successful* (OK). `boot-new-game.ps1` does not handle these two dialogs and stops with *Main menu not reached*. Answer them once by hand (Enter, Enter); after that the main menu is Load Game / New Game / Options / Extras, as the script expects.
* **PowerShell 7** is required; Windows PowerShell 5.1 cannot parse the module (`48u` literals). `winget install Microsoft.PowerShell` picks an MSIX package, which cannot be installed from a non-interactive session such as SSH; add `--installer-type wix` to get the MSI.
* **The display must be on.** Screenshots and menu detection copy from the screen. With the display off (monitor asleep, laptop lid closed) Windows stops composing application windows. The game keeps running, but every capture returns the last composed frame (the taskbar clock still updates, new windows never appear), `PrintWindow` returns black for the D3D9 window, and focusing the window can fail with *Could not bring the game window to the foreground*. `WmiMonitorBasicDisplayParams` then lists no active monitor. A closed lid cannot be woken remotely. Otherwise a mouse move plus a `WM_SYSCOMMAND` / `SC_MONITORPOWER` (on) broadcast wakes it, and a process that holds `SetThreadExecutionState(ES_CONTINUOUS | ES_DISPLAY_REQUIRED)` keeps it on during a long `verify-seed.ps1` run.

Verified this way (Jan 28 2025 exe, stock `re0hd.exe`, gbe_fork `release-2026_09_27`, no Steam client installed): `verify-seed.ps1` on a local seed reached 89/89 rooms in 2 launches, 351 records (278 ok, 73 gated, 0 mismatched, 0 missing) and 79 swapped enemies spawned, about 11 minutes. The loader logged `exe build: MasterRelease Jan 28 2025 16:45:59 (supported)` and loaded the seed from `mods\biorand.zip`. `pl11` needed its usual retry.

### Verifying a seed in game (`tools/verify-seed.ps1`)

Checks that a seed's spoiler log matches what the game actually places, room by room, and that no room crashes or hangs. It does not play the story: each room is reached by a debug warp, so a room can load without its story flags (see below).

```powershell
$env:RE0_GAME_DIR = '<Resident Evil 0 install folder>'
./src/loader/build.ps1                                   # a loader with the spawn log
dotnet run --project src/biorand-re0 -- generate --seed 1234 -i $env:RE0_GAME_DIR -o out/biorand-re0-1234.zip --spoiler-json
./tools/verify-seed.ps1 -Seed out/biorand-re0-1234.zip   # report in out/verify-biorand-re0-1234/
```

What it does:
1. **Spoiler data.** `generate --spoiler-json` writes `<name>-spoiler.json` next to the zip: every item location and every enemy edit (addressed as `<room>/<record index>` in that room's block of `arrange\loctbl0100`), plus a `doors` array of door changes (`room`, `door`, `oldTarget`, `oldTargetEntry`, `newTarget`, `newTargetEntry`, `sealed`, and vanilla `.bes2` `offsets`; `newTarget` and `newTargetEntry` are `null` for a sealed door; empty `[]` when door randomization is off, [#77](https://github.com/biorand/re0/issues/77), [#101](https://github.com/biorand/re0/issues/101)). With door randomization on, items are only listed for the seed's rooms. For a seed from beta (no JSON), the script regenerates the JSON locally from the seed and config in `config.json` inside the zip's mod (`mods/biorand.zip`), and checks that the regenerated `loctbl.arc` is byte-identical to the zip's. If it isn't, check out the commit named by the zip's `version`.
2. **Install.** It refuses to run if the game folder already has `dinput8.dll`, `mods\`, `enhanced-debug.ini` or `enhanced.log`. It extracts the zip. `-Loader <dll>` installs another loader instead of the zip's: beta zips carry the published loader, which may predate the spawn log.
3. **Walk.** The room list is every room with a non-fixed item location or an enemy edit. `enhanced-debug.ini` gets `warp_list=` with all of them. `boot-new-game.ps1 -Warp` boots a new game on Normal and warps to the first room, then F9 warps to each next room. In every room the loader writes a `spawn:` block about 1 s after the room becomes playable ([Loader § Spawn log](Loader.md#spawn-log-debug-only)). If F9 does nothing (an event is running), the script presses Esc and tries again. If the game exits, or a room does not become playable within `-RoomTimeoutSec` (40 s), it saves a screenshot (`fail-<room>-<kind>.png`), restarts the game and goes on with the next room.
4. **Compare.** Per record:
   * item location: the record has the spoiler's item id and amount, and the pickup unit gives that id and amount. An **empty** location must be record type 0 with no unit.
   * enemy edit: the record has the new type, state and param, and a unit exists (an enemy spawned from it). The log also shows the live unit's state.
   * A record with a spawn flag (`flag=` ≠ 0) that has no unit is reported as **gated**, not as a failure: bonus unlockables (flags 160–162), puzzle rewards and enemies that a story event turns on.
5. **Report.** `report.md` and `report.json` (per-record results, crashes and hangs), the loader logs of each launch (`biorand-<n>.log`) and the screenshots go to `-OutDir`. Then the seed is uninstalled (`-KeepInstalled` leaves it). The exit code is 1 when anything mismatched, a room was not reached, or the game crashed or hung.

`-Difficulty Easy|Normal|Hard` (default Normal; `boot-new-game.ps1` takes it too) picks the difficulty on the New Game menu, so the game loads `loctbl0000`, `loctbl0100` or `loctbl0200`. On Easy and Hard only the enemy records are checked, because item locations are addressed by their index in the Normal table and items are only randomized on Normal ([#119](https://github.com/biorand/re0/issues/119)). On some machines the first Enter on "Load successful" is ignored. `boot-new-game.ps1` presses it again after 3 s. Each launch also checks which table the game really loaded: the item records (`0x71`) differ between the three tables, so `verify-seed.ps1` compares each room's logged item records with `loctbl0000`, `0100` and `0200` from the seed zip. A launch that matches another table is reported as wrong difficulty and fails the run; on Easy or Hard, a launch where no visited room tells the tables apart is reported as *difficulty not confirmed* and also fails ([#122](https://github.com/biorand/re0/pull/122)). Verified on Windows (seed 11901, `-Rooms ch07,dm02,pl05,sh01,sh03,tr06`): each difficulty was confirmed by the item records in its first launch.

`-Rooms tr05,sh00` checks only some rooms. A full Normal seed (about 87 rooms) takes about 10 minutes in one launch.

**Door sweep** ([#96](https://github.com/biorand/re0/issues/96)). `-DoorSweep` adds one more launch with `bot=1` and Control Type Original (`boot-new-game.ps1 -TankControls`), in which [Bot](Bot.md) v0 (`tools/bot/Bot`) warps next to each door, walks to its trigger zone, presses F and checks the room, entry and position it arrives at against the spoiler's `doors[]` (vanilla targets for unchanged doors; a sealed door must not open). The rooms are those with door changes, else the rooms of the item and enemy check; `-DoorSweepRooms tr05,tr07` picks them and `-DoorSweepOnly` skips the item and enemy walk. The bot writes `door-sweep/door-sweep.json` and `door-sweep/door-sweep.md` (plus the launch's `enhanced.log`); `report.md` gets the door table and `report.json` a `doorSweep` object and `doorsSwept` / `doorsPassed` / `doorFailures` in its summary. A wrong room or entry, a softlock, or an aborted sweep makes the exit code 1; doors that need story state the warp skipped are listed as not verified. Outcomes and how a door is walked: [Bot](Bot.md).

```powershell
./tools/verify-seed.ps1 -Seed out/biorand-re0-1234.zip -DoorSweep
./tools/verify-seed.ps1 -Seed out/biorand-re0-1234.zip -DoorSweepOnly -DoorSweepRooms tr05,tr07
```

**Warps skip the story.** A warped room loads with the flags of a new game. Some rooms start an entry event or load a variant; enemies and pickups that a story flag gates stay out (`gated`). That is expected and is not a randomizer bug, unless the records differ from the spoiler.

**Results so far** (Jan 28 2025 exe, [#28](https://github.com/biorand/re0/issues/28)): three seeds (one from beta, two local, one of them with all 142 random locations empty), 87/87 rooms each, about 320 records per seed. There were no mismatches. Every empty location had record type 0 and no pickup unit, and 66–68 swapped enemies per seed spawned with the new type. `pl11` needs a retry (see [Loader § How the warp works](Loader.md#how-the-warp-works)).

**Downloading beta assets.** `GET /rando/{id}/download/<key>` answers with a redirect to signed storage. Send the token only to the API, never across the redirect. The redirect URL has an unencoded space and quotes in `response-content-disposition`, which curl rejects ("URL rejected: Bad query"). Replace ` ` with `%20` and `"` with `%22` before fetching it.

### Testing doors in game

How the door randomizer was verified ([#32](https://github.com/biorand/re0/issues/32), results in [Graph Design § Verified in game](Graph-Design.md#verified-in-game)):

* **Seeds**: `generate ... -c config.json` with `{"doors/randomize": true, "doors/mode": "coop"}` (or `"solo"`). The door changes are in the **Doors** section of `log.txt` in the zip's mod (`mods/biorand.zip`). Add `--test-only-remove-enemies <room>` (once per room) for every room on the walk: it changes only `loctbl.arc`, the scene archives stay byte-identical. Without it, a zombie room behind a shuffled door kills Rebecca during a scripted walk.
* **Solo**: `boot-new-game.ps1 -Warp <room>:<entry>`, with the entry next to the shuffled door. Rebecca is alone.
* **Coop**: a new game has no partner until `tr0f`, so load a facility save where the partner follows. Loading a save with `enhanced-debug.ini` that has `warp=` also fires the warp, and the partner may stay behind; use a `enhanced-debug.ini` without `warp=` for that launch. Loading a save leaves the mod files and the game folder unchanged; save only to an empty slot.
* **Walking to a door**: read the player's position and heading (see [Loader § Room tracking](Loader.md#room-tracking-always-on)), turn with A/D until the heading points at the target, walk with W, and stop when the distance stops shrinking (the partner and furniture block the way). Go to the target entry's `trans0` (from the `.bscn`, see [Door Target Patching § 9](Door-Target-Patching.md#9-windows-in-game-overlay-verification)), face the door (`-rot0.y + 180°`), step in and press F. A door started when `sRoomControl+0xCC` leaves `1`. Stop pressing F then, or the next press takes you straight back through the door you arrived at.
* **Trigger zones**: a trigger's zone index (`p1`) is zone *k* in `nativePC\scene\event\<room>b.evc2`. Each zone is a box of 12 triangles (36 vertices of 16 bytes, `x, y, z, w` floats). The zone coordinates can be offset from world positions; in `bt02` world Z is about zone Z + 1450, measured by moving the player and pressing F. Examine triggers (condition 2) and doors need the player **facing** the zone from just outside it. Moving the player by writing the position works for tests, but check Y afterwards: a spot without floor drops the player to the floor below, which looks like, and must not be mistaken for, a scripted drop. Variants (`bt06`) use their own `<variant>b.evc2`. ([#57](https://github.com/biorand/re0/issues/57))
* **Door animation**: start taking screenshots as soon as the phase changes. The door scene lasts about 3 s.
* **Typewriter**: F at the typewriter gives "There is a typewriter.", F again "Record data?" (Yes is selected), then the Save Game list. It only asks if the controlled character has an Ink Ribbon (id 55). `give=55:3` in `enhanced-debug.ini` puts ribbons in Rebecca's bag in the first room of the launch (also for a loaded save) if she has a free slot.
* **Menus**: the main menu remembers the last row (Load Game or New Game), so select the row by its highlight. After choosing a save slot, the game asks **Continue / Restart / Back**; Continue loads the slot.

### What we learned about the game's front end (Jan 28 2025 build)

* Default keyboard (from `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini`): **WASD** move (tank controls: A/D turn), **F** action (open doors, examine), **Space** run / attack / quick turn, **Shift** aim, **R** reload, **E** trace, **V** change character, **C** status, **Q** map/target, **arrow keys** move the partner. In menus the arrows move the cursor, **Enter** confirms and **Esc** cancels and skips.
* The game runs windowed at 1280x720 by default (`FullScreen=OFF` in the same file). With Windows display scaling the client area is larger (2240x1260 at 175%), which the harness handles.
* A new game starts in **tr07** (passenger car; `room arc: tr\tr07.arc` in the log). Its far door leads to the Restaurant Car and is locked at the start.
* Boot: Capcom logo, intro movie, title. **Esc skips** the logos and the intro movie. The title has Start Game / Quit; the cursor wraps. After ~15 s idle the title plays an attract movie. **Esc** returns to the title, Enter does not. Esc on the title does nothing.
* The selected menu row on the title **pulses** (its brightest pixel swings between ~85 and ~230 over about a second; the other row is a steady ~100). Sample several frames and take the maximum. In the later menus the selected row is a steady ~190 against ~42.
* Start Game → save-icon notice (OK) → "Loading content" → "Load successful" (OK) → main menu. Press Enter **once per dialog**, only when its OK prompt is visible. Blind repeated Enter presses got buffered and skipped the difficulty menu.
* With save data the main menu is Load Game / New Game / Options / Extras, cursor on Load Game. A profile without save data may differ; the script assumes save data exists.
* New Game → Easy / Normal / Hard (cursor on Normal) → Game Setup (Display, Control Type, Subtitles; Enter accepts) → opening text crawl. **Esc skips the whole opening** to the caption "The door to safety is shut. There is no turning back..." and then the first room (Rebecca in the train).
* `boot-new-game.ps1` takes about 35 s from launch to the first room. `-TankControls` sets Control Type to Original in Game Setup (Down, Right), which the bot needs. On this machine "Loading content" after Start Game took about 15 s.
* Screen capture copies from the desktop, so the game window must be visible and in front. Do not use the mouse or keyboard while a script runs. Windowed and borderless capture fine. Exclusive fullscreen may capture black.

## Beta generator agent

Resident Evil 0 is registered on the BioRand **beta** server (`https://beta-api.biorand.net`, site `https://beta-re0.biorand.net`) as game `re0` (id 12) in the **Classic** family. Generating is gated on the `re0:tester` user tag; ask an admin to add it to your account.

Seeds are generated by `biorand-re0 agent`, which runs on a machine with the game installed. Put the server URL and a generator API key (an admin issues these on beta) in `~/.biorand/re0-beta.json`. Never commit this file or paste the key anywhere.

```json
{ "apiUrl": "https://beta-api.biorand.net", "apiKey": "<key>" }
```

Then run, and stop it with Ctrl+C:

```powershell
./tools/run-beta-agent.ps1 -GameDir '<Resident Evil 0 install folder>'   # or set $env:RE0_GAME_DIR; -NoBuild skips the build
```

The script builds `src/biorand-re0` (Release) and runs `biorand-re0 agent <apiUrl> -k <key> -i <game dir> --beta`. On start the agent registers with the server, which stores the randomizer's config definition on the game and creates a **Default** profile. It then sends heartbeats, takes queued seeds, generates them and uploads the assets. Check that it is connected with the beta admin generator list, or queue a seed on the site and watch the agent's log.

### Hosted beta agent (`staging` branch)

A beta agent also runs on the BioRand server, so seeds can be generated without a local agent. It is deployed by hostorca from the `staging` branch: every push to `staging` is picked up by the server's poller within a minute, rebuilt and restarted. A build or start that fails is rolled back to the previous deployment.

`staging` is the repository's default (and only long-lived) branch: there is no `main`. Every PR merged into `staging` deploys to beta.

The image is described in the repository:
- `Dockerfile` builds `biorand-re0` (single file, Alpine). The build context is the repo root including the `lib/biohazard-utils` submodule.
- `.hostorca/compose.yml` runs `biorand-re0 agent "$AGENT_ENDPOINT" -k "$AGENT_KEY" -i "$AGENT_DATA" $AGENT_BETA`. The four values are instance settings kept in the server's hostorca configuration, never in the repository. `AGENT_ENDPOINT` is the beta API, `AGENT_BETA` is `--beta`, `AGENT_KEY` is the generator API key, and `AGENT_DATA` is `/root/.biorand/re0`.
- The loader `dinput8.dll` (not in git) is built by the `Dockerfile` itself: its `loader` stage builds it with MinGW-w64 from the same checkout and copies it to `src/BioRand.RE0/data/dinput8.dll` ([Loader § Building](Loader.md#building)). Nothing is downloaded, so a deploy always has the loader of its own commit. Before [#115](https://github.com/biorand/re0/pull/115) the image downloaded it from a rolling `loader` release, and a deploy could pick up the previous push's DLL ([#99](https://github.com/biorand/re0/issues/99)). The image publishes with `-p:RequireLoader=true`, so an image without the loader fails to build and hostorca keeps the previous deployment. The agent also refuses to start without it.
- CI (`.github/workflows/ci.yml`) has two jobs. `Build and test` runs `docker build --target test .` (the loader tests natively and under Wine, then `dotnet test`), builds the image, and uploads the DLL as the `dinput8` artifact. `Loader (MSVC)` builds `src/loader` with MSVC and runs its tests. `docker build --target test .` reproduces the first job locally.

**Game data.** The agent reads vanilla game files from `AGENT_DATA`, a directory laid out like the game folder. It lives in the instance's persistent `.biorand` volume on the server, which is mounted at `/root/.biorand`. RE0's game files are never put in the image or the repository. (The item box files built from RE1HD are: they're committed in `src/BioRand.RE0/data/itembox/` and embedded, so the server needs no RE1HD files; see [Item Box Model](Item-Box-Model.md), #158.) It holds the game's `nativePC` with everything the randomizer reads, among them `arc/arrange/loctbl.arc`, the room scene archives (`arc/scene/*.arc`, for door randomization and the Box item box) and the message archives (for the Typewriter item box):

```
.biorand/re0/nativePC/...
```

To add a file, copy it from a vanilla install to the same relative path under `.biorand/re0/` in the instance's directory on the server, then restart the instance (`hostorca restart <instance>`). This needs access to the server; ask an admin. Nothing in the repository changes.

**Checking it.** The container log shows `Registered as agent <id>` and `Waiting for next rando to generate...`, then one line per seed. The beta admin generator list shows it like any other agent. For an end-to-end check, queue a seed on beta-re0 (or `POST /rando/generate` with a `re0:tester` token). It should reach status 3 (done), with `version` equal to `staging`'s 7-character head sha. The assets are `1-mod` (a zip with `dinput8.dll` and `mods/biorand.zip`, which holds `nativePC/...`, `mod.ini`, `config.json` and `log.txt`) and `2-log` (the HTML spoiler log).

### Walking the train route (`tr07` → `tr06` → `tr02` → `tr05`)

Used to check pickups near the start of a Normal game. Generate the seed with `--test-only-remove-enemies tr06` (see `tools/README.md`) so the walk is safe.

**Prefer warping**: `./tools/boot-new-game.ps1 -Warp tr05:0` puts Rebecca at the `tr05` door without walking through `tr06`. The walk below is still useful for testing the doors themselves.

To reach a pickup inside a room, read the player's position from memory: `sPlayer*` is at `0xDCBF3C`, the player at `+0x2C`, and its position at player `+0x40` (see [Loader § Room tracking](Loader.md#room-tracking-always-on)). Turn until the heading points at the target, then walk. Tank turns by a fixed hold time are not reliable.

* Tank controls: holding A or D for about 600 ms turns roughly 90°. **W+Space** runs. `Send-Re0Key` presses one key at a time, so to run, call `KeyDown` for both scan codes (`0x11`, `0x39`) yourself.
* `tr07`: walk down the aisle towards the camera to the end door, which leads to `tr06`. Pressing **F** while facing the door straight on does nothing. It opens when Rebecca comes at it from the right half: turn right, step, turn back left, step in, then press F. A cutscene follows; Esc skips it.
* `tr06`: you arrive at the `tr07` door, next to the stairs. The door to `tr02` is at the other end, towards the first camera. Small turn-and-F sweeps at that door open it.
* `tr02`: you arrive in the smoking corner. Turn around and walk down the corridor; the first cabin door on the left is `tr05`.
* `tr05`: the Handgun Ammo spot (`tr05/4`) is on the floor in front of the bunk ladder (second camera), and the Passenger's Diary (`tr05/3`) is on the table by the window. The Ink Ribbon spot (`tr05/5`) is on the upper-bunk edge behind the ladder, and its model can't be seen. Stand just left of the ladder at about world `(2820, 0, 195)`, face the far wall and press F.
* Check where you are from the `room arc: tr	rNN.arc` lines in the log. Watch where the pickup prompt screen comes up: F presses in a sweep can open it.
