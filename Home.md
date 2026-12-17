# BioRand: Resident Evil 0

A [BioRand](https://biorand.net) randomizer for **Resident Evil 0 HD Remaster** (PC / Steam, MT Framework).

* Beta site: https://beta-re0.biorand.net (gated, `re0:tester`)
* Beta API: https://beta-api.biorand.net
* Tracking issue: [#37](https://github.com/biorand/re0/issues/37)

## Pages

| Page | What |
|------|------|
| [[Plan]] | The agreed plan, scope and decisions |
| [[Room Data and Bot Plan]] | Room data extraction, test bot and Arklay data export plan |
| [[Arklay Export]] | Arklay room, graph and room-fact schemas, the graph export (`tools/rooms export-arklay`) and its mapping, open decisions (#98) |
| [[Workflow]] | How we work: issues, assignees, labels, milestones, wiki |
| [[Linux and Wine]] | Running the game on Linux under plain Wine without Steam (gbe_fork, GStreamer, `tools/re0-wine.sh`) (#5) |
| [[Executable]] | `re0hd.exe` facts and known addresses |
| [[Loader]] | Resident Evil 0: Enhanced, the `dinput8.dll` proxy and mod loader (#186): hooks, the `mods\` folder (install layout, load order, zip mods read in place), `patches.dat` memory patches, `enhanced.log`, how the engine opens files |
| [[Loader Code Layout]] | How the loader's sources are laid out (`interop`, `game`, `mt`, `enhanced`), wrappers and doc comments (#184) |
| [[Game Data Layout]] | `nativePC` structure |
| [[ARC Format]] | MT Framework `.arc` v7 |
| [[Scene Format]] | `.bscn` (`rSceneInfo`) and MT Framework XFS v15 container, `mEntry`, cameras |
| [[Collision Format]] | `.sbc` (`rCollision`) collision meshes, layer masks, floor/wall export, 2D walk grid, player radius |
| [[Room Script Format]] | `.bes2` room scripts, opcode table, `.bds2`, `.evc2`, `.mloc`, `bgchange.bct2` |
| [[Room Data Format]] | Generated `data/rooms/*.json` & `index.json` schema, walk-grid encoding, floor snapping, `overrides.json` (#92) |
| [[Door Skip]] | Skipping the door animation (Action cuts a door short; Options → Enhanced → Door skip): the `sDoorLoad` state machine, the hooks, timings against a partner switch (#138) |
| [[Title Screen]] | The title's states and movies (the intro `mt10`, the attract `playdemo`), the idle timer; Options → Enhanced → Skip intro video / Disable demos |
| [[Door Target Patching]] | Rewiring `.bes2` door targets, `bgchange` scene `.arc` duplication, `.bds2`/`mEntry` rules, edge cases |
| [[Item Placement Format]] | `.loc2` (`loctbl.arc`) and `.bes2` item placements |
| [[Enemy Spawn Format]] | `.loc2` (`loctbl.arc`) and `sArrange` enemy spawns, fields, asset/SE loading |
| [[Enemy Count]] | Adding and removing enemies: spare records, what added records do to saves, per-room enemy budgets measured in game (#102) |
| [[Graph Design]] | Map / key-item graph schema (incl. Billy/Rebecca) |
| [[Billy and Rebecca Splits]] | Billy/Rebecca split & rejoin points, character-only actions, item transfer limits |
| [[Item IDs]] | Item ID table |
| [[Item Box]] | The item box at typewriters (#129): settings (`mod.ini`), hook addresses, `commonmsg` GMD patch, re0box-compatible `IBOX` save data |
| [[Inventory Size]] | Prototype 8- and 10-slot bags (Options → Enhanced → Inventory size): bag layout and slot indices, the replaced bag functions, the `IBAG` save block, why the inventory screen has six slots and its scrolling bag window |
| [[Item Box Model]] | The RE1HD item box model in RE0 rooms (#132): RE1HD file compatibility, obstacle models (`na<n>`), material file rebuild |
| [[Audio]] | How the game opens XAudio2 2.7 (device 0, never again), and how the loader makes the sound always follow Windows' default output |
| [[Pause Menu]] | The pause menu (Start; the loader adds Esc, in place of Alt, and an Options row), the game over and its exit; the loader reloads the last save after a death |
| [[Options Menu]] | The game's Options menu: pages, label textures, the top list, the manager's dispatch; the loader's **Enhanced** entry and page, its label, `[ENHANCED]` in `config.ini` (#138) |
| [[Debug Menu]] | The loader's in-game debug menu (F5): room jump, save, invincibility, inventory; entry points (#71) |
| [[Bot Channel]] | Loader named-pipe bot channel (`enhanced-debug.ini` `bot=1`), binary snapshot/input protocol, C# & PowerShell clients (#95) |
| [[Bot]] | Bot v0 door sweep (`tools/bot/Bot`): planning over walk grids, tank steering, outcomes, report, `verify-seed.ps1 -DoorSweep` (#96) |
| [[Co-op]] | Online co-op research (#139): controlled character and partner, input channels, two loaded rooms, pausing, snapshots, determinism, Steam |
| [[Co-op Steam Invites]] | Steam invites for co-op (static): the native status/Yes-No box (`sDialog`), freezing the game, locking the title menu, Steam vtables, `connect` vs lobby |
| [[Room IDs]] | Room / stage table |
| [[Enemy IDs]] | Enemy type table |
| [[References]] | Third-party projects and docs used as reference |

Research findings belong on the wiki. Tasks belong in issues.
