# BioRand: Resident Evil 0

A [BioRand](https://biorand.net) randomizer for **Resident Evil 0 HD Remaster** (PC / Steam, MT Framework).

* Beta site: https://beta-re0.biorand.net (gated, `re0:tester`)
* Beta API: https://beta-api.biorand.net
* Tracking issue: [#37](https://github.com/biorand/re0/issues/37)

## Pages

| Page | What |
|------|------|
| [Plan](Plan.md) | The agreed plan, scope and decisions |
| [Room Data and Bot Plan](Room-Data-and-Bot-Plan.md) | Room data extraction, test bot and Arklay data export plan |
| [Arklay Export](Arklay-Export.md) | Arklay room, graph and room-fact schemas, the graph export (`tools/rooms export-arklay`) and its mapping, open decisions (#98) |
| [Workflow](Workflow.md) | How we work: issues, assignees, labels, milestones, wiki |
| [Linux and Wine](Linux-and-Wine.md) | Running the game on Linux under plain Wine without Steam (gbe_fork, GStreamer, `tools/re0-wine.sh`) (#5) |
| [Executable](Executable.md) | `re0hd.exe` facts and known addresses |
| [Loader](Loader.md) | Resident Evil 0: Enhanced, the `dinput8.dll` proxy and mod loader (#186): hooks, the `mods\` folder (install layout, load order, zip mods read in place), `patches.dat` memory patches, `enhanced.log`, how the engine opens files |
| [Loader Code Layout](Loader-Code-Layout.md) | How the loader's sources are laid out (`interop`, `game`, `mt`, `enhanced`), wrappers and doc comments (#184) |
| [Game Data Layout](Game-Data-Layout.md) | `nativePC` structure |
| [ARC Format](ARC-Format.md) | MT Framework `.arc` v7 |
| [Scene Format](Scene-Format.md) | `.bscn` (`rSceneInfo`) and MT Framework XFS v15 container, `mEntry`, cameras |
| [Collision Format](Collision-Format.md) | `.sbc` (`rCollision`) collision meshes, layer masks, floor/wall export, 2D walk grid, player radius |
| [Room Script Format](Room-Script-Format.md) | `.bes2` room scripts, opcode table, `.bds2`, `.evc2`, `.mloc`, `bgchange.bct2` |
| [Room Data Format](Room-Data-Format.md) | Generated `data/rooms/*.json` & `index.json` schema, walk-grid encoding, floor snapping, `overrides.json` (#92) |
| [Door Skip](Door-Skip.md) | Skipping the door animation (Action cuts a door short; Options → Enhanced → Door skip): the `sDoorLoad` state machine, the hooks, timings against a partner switch (#138) |
| [Title Screen](Title-Screen.md) | The title's states and movies (the intro `mt10`, the attract `playdemo`), the idle timer; Options → Enhanced → Skip intro video / Disable demos |
| [Door Target Patching](Door-Target-Patching.md) | Rewiring `.bes2` door targets, `bgchange` scene `.arc` duplication, `.bds2`/`mEntry` rules, edge cases |
| [Item Placement Format](Item-Placement-Format.md) | `.loc2` (`loctbl.arc`) and `.bes2` item placements |
| [Enemy Spawn Format](Enemy-Spawn-Format.md) | `.loc2` (`loctbl.arc`) and `sArrange` enemy spawns, fields, asset/SE loading |
| [Enemy Count](Enemy-Count.md) | Adding and removing enemies: spare records, what added records do to saves, per-room enemy budgets measured in game (#102) |
| [Graph Design](Graph-Design.md) | Map / key-item graph schema (incl. Billy/Rebecca) |
| [Billy and Rebecca Splits](Billy-and-Rebecca-Splits.md) | Billy/Rebecca split & rejoin points, character-only actions, item transfer limits |
| [Item IDs](Item-IDs.md) | Item ID table |
| [Item Box](Item-Box.md) | The item box at typewriters (#129): settings (`mod.ini`), hook addresses, `commonmsg` GMD patch, re0box-compatible `IBOX` save data |
| [Inventory Size](Inventory-Size.md) | Prototype 8- and 10-slot bags (Options → Enhanced → Inventory size): bag layout and slot indices, the replaced bag functions, the `IBAG` save block, why the inventory screen has six slots and its scrolling bag window |
| [Item Box Model](Item-Box-Model.md) | The RE1HD item box model in RE0 rooms (#132): RE1HD file compatibility, obstacle models (`na<n>`), material file rebuild |
| [Audio](Audio.md) | How the game opens XAudio2 2.7 (device 0, never again), and how the loader makes the sound always follow Windows' default output |
| [Pause Menu](Pause-Menu.md) | The pause menu (Start; the loader adds Esc, in place of Alt, and an Options row), the game over and its exit; the loader reloads the last save after a death |
| [Options Menu](Options-Menu.md) | The game's Options menu: pages, label textures, the top list, the manager's dispatch; the loader's **Enhanced** entry and page, its label, `[ENHANCED]` in `config.ini` (#138) |
| [Debug Menu](Debug-Menu.md) | The loader's in-game debug menu (F5): room jump, save, invincibility, inventory; entry points (#71) |
| [Bot Channel](Bot-Channel.md) | Loader named-pipe bot channel (`enhanced-debug.ini` `bot=1`), binary snapshot/input protocol, C# & PowerShell clients (#95) |
| [Bot](Bot.md) | Bot v0 door sweep (`tools/bot/Bot`): planning over walk grids, tank steering, outcomes, report, `verify-seed.ps1 -DoorSweep` (#96) |
| [Co-op](Co-op.md) | Online co-op research (#139): controlled character and partner, input channels, two loaded rooms, pausing, snapshots, determinism, Steam |
| [Co-op Steam Invites](Co-op-Steam-Invites.md) | Steam invites for co-op (static): the native status/Yes-No box (`sDialog`), freezing the game, locking the title menu, Steam vtables, `connect` vs lobby |
| [Room IDs](Room-IDs.md) | Room / stage table |
| [Enemy IDs](Enemy-IDs.md) | Enemy type table |
| [References](References.md) | Third-party projects and docs used as reference |

Research findings belong on the wiki. Tasks belong in issues.
