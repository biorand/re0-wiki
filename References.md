# References

Third-party work used as **reference only**. Do not copy code from these into our repos.

## Modding / hooking
* [descawed/re0box](https://github.com/descawed/re0box): item box mod. ASI plugin that hooks the arc path loader to load extra arcs (`src/game.rs` has addresses for both builds).
* [ThirteenAG/Ultimate-ASI-Loader](https://github.com/ThirteenAG/Ultimate-ASI-Loader)
* [ThirteenAG/WidescreenFixesPack](https://github.com/ThirteenAG/WidescreenFixesPack): `source/ResidentEvil0.FusionFix`
* [Precyse/Tether](https://github.com/Precyse/Tether): `adapters/re0`, [RE0_NOTES.md](https://github.com/Precyse/Tether/blob/HEAD/docs/RE0_NOTES.md), [RE0_EVENT_SYNC.md](https://github.com/Precyse/Tether/blob/HEAD/docs/re/RE0_EVENT_SYNC.md), `tools/re0/bes2.py`, `evc2.py`
* [BrunoAlmeidaKotesky/RE_InventoryMod](https://github.com/BrunoAlmeidaKotesky/RE_InventoryMod): [game-internals.md](https://github.com/BrunoAlmeidaKotesky/RE_InventoryMod/blob/HEAD/docs/game-internals.md), `crates/msgtool/src/arc.rs`

## ARC / MT Framework
* [FluffyQuack ARCtool](https://www.fluffyquack.com/tools/) (`-re0`, `-rehd`)
* [gibbed/Gibbed.MT](https://github.com/gibbed/Gibbed.MT)
* [EternalYoshi/ThreeWorkTool](https://github.com/EternalYoshi/ThreeWorkTool)
* Kuriimu2 `plugin_mt_framework`

## Memory / IDs
* [descawed/RE0-Autosplitter](https://github.com/descawed/RE0-Autosplitter): `re0hd.asl` (key item IDs; probably the older build)
* [SpeedrunTooling/SRTPluginProviderRE0](https://github.com/SpeedrunTooling/SRTPluginProviderRE0)
* Cheat Engine tables: [GamePressure](https://www.gamepressure.com/download/resident-evil-0-hd-cheat-table-ct-for-cheat-engine-v7042017-mod/z11473b), Nexus RE0 mod 58

## Other randomizers
* [HansRandomizer RE0 Randomizer](https://hansrandomizer.github.io/projects/re0_randomizer) (Cheat Engine based, closed source)
* RE1 HD: [BhdTool](https://github.com/eleval/BhdTool) (GPL-3), [ResidentEvilHD-Archipelago](https://github.com/TessarionAM/ResidentEvilHD-Archipelago), [REmakeAP client](https://github.com/lucasknook/REmakeAP-Client)

## Engines
* [arklay-engine/arklay](https://github.com/arklay-engine/arklay) (MIT): RE 1 / RE 2 engine and BioRand port. Design reference for the test bot and the target of the room data export; see [Arklay Export](Arklay-Export.md).

## Running on Linux
* [ProtonDB 339340](https://www.protondb.com/app/339340): Gold.
* [gbe_fork](https://github.com/Detanup01/gbe_fork): Steam emulator used to run the game without Steam under Wine. See [Linux and Wine](Linux-and-Wine.md) (no `wmp11` needed; the WMV movies need GStreamer good/ugly/libav).

## BioRand internals
* `biorand/classic` branch `staging`: RE1 cloud port (`ClassicRandomizer`, `meta/re1/rdt.json`, `biorand-classic/Commands/AgentCommand.cs`)
* `biorand/common`: `IRandomizerAgentHandler`, `RandomizerAgent`, `GraphBuilder`, `RouteSolver`
* `biorand/cloud`: `/admin/games`, API keys, `MULTI-FAMILY.md`
