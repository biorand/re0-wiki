# Plan

Hackathon: **build a playable RE0 randomizer in 24 hours.**

## Definition of done

A tester generates a seed on beta-re0.biorand.net, downloads a zip, extracts it into the game folder, and can complete a full **Normal** playthrough. No original game files are modified.

## Scope

| In | Out (for now) |
|----|---------------|
| Key items via the BioRand common route solver | Leech Hunter, Wesker Mode, other difficulties |
| Item pool (classic-style ratios) | Starting inventory changes |
| Enemy randomization (per-room type swaps) | Bosses / scripted enemies (kept vanilla) |
| Door randomization (**stretch**) with solo/coop | Inventory-capacity logic, item box mod |

* **Solo / coop** is a door-rando option only. Solo restricts door rando to rooms where only Rebecca is needed; coop (default) uses all rooms.
* Door rando guarantees an accessible typewriter from each segment start.
* The map graph carries door data from day one, so door rando can be added later.

## Architecture

```
biorand/re0 (standalone, public)
├── lib/biohazard-utils     submodule, `re0` branch → new IntelOrca.Biohazard.Mt namespace (ARC + formats)
├── src/BioRand.RE0         net10.0, IntelOrca.Biohazard.BioRand.Common 1.6.1
│   ├── data/map.json       rooms, doors, item locations, keys, tags (rdt.json-style)
│   └── data/dinput8.dll    CI-built loader, embedded resource
├── src/biorand-re0         CLI: generate / agent
├── src/loader              C++ Win32 dinput8.dll proxy
└── test/BioRand.RE0.Tests
```

* **Modelled on biorand/classic `staging` branch** (RE1 cloud port): Inventory → Door → Lock → Key+Item → Enemy pipeline, the config keys `items/distribution/*`, `enemies/*`, `doors/segments`, and the tags `save`, `box`, `safe`, `segment-end`. Classic's classes are copied and adapted, not referenced.
* **Key-item logic**: the map JSON is converted to a graph with `GraphBuilder` and solved with `GenerateRoute(seed)` from BioRand.Common.
* **Billy / Rebecca**: new `character(rebecca|billy)` requirement kind, plus "together" flags for split and rejoin story beats. See [Graph Design](Graph-Design.md).
* **Output**: `biorand-re0-<seed>.zip` (`dinput8.dll` plus the mod `mods/biorand.zip`, whose `nativePC/` mirrors the game's; originally a `biorand/` overlay, changed in [#109](https://github.com/biorand/re0/issues/109), see [Loader § Mods](Loader.md#mods)) and `log.html`.

## Loader (`dinput8.dll`)

* Our own C++ proxy that forwards to the system `dinput8.dll` and loads `*.asi` files if present, so it coexists with other mods.
* Checks for the `MasterRelease Jan 28 2025` build string. On a mismatch it shows a message box and disables itself.
* **Overlay redirection**: when `biorand/<path>` exists, it is loaded instead of `nativePC/<path>` (whole-arc replacement). It hooks `CreateFileA/W`, or the engine's arc loader if needed.
* Memory patches only for things that live in the exe.
* Linux: `WINEDLLOVERRIDES="dinput8=n,b"` (tested under Wine 11.20, see [Linux and Wine](Linux-and-Wine.md)).
* Does not reference or copy third-party code. Third-party projects are linked from issues and the wiki as reference only.

## Strategy for editing game data

Edit files and ship them as overlay files first. Use memory patches only when the data lives in the exe.

## Milestones

| | |
|-|-|
| M0 Setup | Repo scaffold, submodules, CI, game copied to machines |
| M1 Research | Formats, item/enemy locations, door links, exe unpacked + Ghidra |
| M2 Tooling | ARC read/write, loader with overlay redirection |
| M3 Items MVP | Beatable seed with randomized items |
| M4 Enemies | Enemy randomization |
| M5 Doors | Door randomization (stretch) |
| M6 Cloud | Agent on beta, staging branch auto-deploys to beta |

## People

* **IntelOrca**: ARC/MT formats, loader, generator, graph, cloud.
* **Namsku**: research tracks: item placement format, enemy spawn format, door links, item/room/enemy tables, character split points.

The split is expressed through GitHub assignees. See [Workflow](Workflow.md).
