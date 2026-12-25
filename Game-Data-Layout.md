# Game data layout

Steam install, about 12 GB in total.

```
re0hd.exe
steam_api.dll
nativePC/
  arc/            8.7 GB, 2903 .arc files
    arrange costume effect game game_systems map message movie room scene sound ui
    game/         am bu cu d di em fa ia ke mp na re sa we
    game_systems/ ingame.arc resident.arc
    room/         bt ch dc dd dm dp ds dt hd pc ...
  effect/ event/ model/ motion/ movie/ (2.4 GB) sa/ scene/ scheduler/ scr/ shader/ sound/ (356 MB) system/ ui/
  serial.srt
```

Loose files in `nativePC` (outside the arcs), by count: `.mrl` 1682, `.mod` 1681, `.efl` 629, `.evc2` 550, `.sngw` 431, `.sbc` 329, `.tex` 265, `.wmv` 258, `.epv` 232, `.stef` 230.

## Loose files vs arc contents (answered, biorand/re0#7)

**Loose files do not override arc contents.** The engine looks for a loose file under `nativePC` only when the resource is not in an arc it has loaded. So the loader needs **whole-arc replacement** (put the modified `.arc` in a mod, under `nativePC\arc\...`). Per-file overrides of arc entries do not work.

Evidence (Jan 28 2025 build, [Loader](Loader.md) file log, new game on Normal up to the first room, tr07):
* The engine logs a `GetFileAttributesA` check before every file it opens (see [Loader](Loader.md)). During the load of tr07 it probed these loose paths, and none of them is in a loaded arc: `scene\event\tr07f.evc2`, `scheduler\filter\tr\tru07.sdl`, `scheduler\bo\tr\tr07.sdl`, `scheduler\bo\tr\tru07.sdl`, `motion\em\em02\em02BhA.lmt`. None of them exist, so the checks fail and nothing is loaded.
* It never probed loose paths for resources that are in the loaded arcs. For example `scheduler\filter\tr\tr07.sdl` (in `arc\room\tr\tr07.arc`) and `scene\event\tr07b.evc2` (in `arc\scene\tr07.arc`) were not probed. `scene\event\tr07b.evc2` also exists as a loose file in the vanilla `nativePC`, and the engine still never opened it.
* Test: I extracted three entries with our ARC reader and placed them as loose files in the overlay: `biorand\scheduler\filter\tr\tr07.sdl`, `biorand\scene\event\tr07b.evc2`, `biorand\effect\dds\core\tx0003_BM.tex`. The overlay answers both `GetFileAttributesA` and `CreateFileA` for those paths. The engine never asked for any of them, so it never read them.
* So the many loose files in `nativePC` (`.mod`, `.mrl`, `.tex`, `.evc2`, ...) are either fallbacks for resources that aren't in arcs, or leftovers.
* Corollary (not yet tested): a resource the engine probes as a loose file and that is in no loaded arc (like the paths above) could be **added** through the overlay as a loose file.

## What a new game loads (Jan 28 2025)

From the [Loader](Loader.md) log, in order:
* Boot: `shader\BH0HDShaderPackage.mfx`, `sa\DX9\root.arc`, `system\texture\*.tex`, `arc\game_systems\resident.arc`, `arc\message\msg_eng.arc`, `arc\ui\resident.arc`, `arc\costume\costume_eu.arc`, `arc\ui\logo_etc.arc`.
* Title: `arc\ui\title_eu.arc`, all `arc\message\msg_*.arc`, `arc\sound\se\title\title02.arc`, the attract movie `movie\pc\mt10_eu.wmv` with `movie\movie.rtex` and `sound\movie\...`.
* New game: `arc\game_systems\ingame.arc`, `arc\arrange\loctbl.arc`, `arc\ui\{timer,game_residnet_eng,sub_menu_eng,file_eng}.arc` (sic, "residnet"), `sa\DX9\{item,door,gameover}.arc`, `arc\sound\se\voice\voice_1.arc`, `arc\sound\se\weapon\we*.arc`, then the opening `movie\pc\mt00.wmv` + `arc\movie\mt00.arc`.
* First room (**tr07**): `sa\DX9\RoomTr07.arc`, `arc\scene\tr07.arc`, `arc\room\tr\tr07.arc`, enemy and weapon arcs (`arc\game\em\em02\em02_common.arc`, `em02.arc`, `em08`, `em50`, `em51`, `arc\game\we\we04h\we04h.arc`, `arc\game\bu\bu10`, `bu20`), the HD room arcs `arc\room\hd\tr\trc07000.arc`, `trc07010.arc`, `trc07020.arc`, then sound: `arc\sound\se\stage_tr\tr07.arc`, `arc\sound\se\enemy\em10.arc`, `sound\bgm\snd_bgm_tr.stqr`, `snd_env_tr.stqr`, `sound\bgm\source\train_07.sngw`.
* So a room loads `arc\scene\<room>.arc` (scene, collision, events, room script `event\<room>.bes2`), `arc\room\<stage>\<room>.arc` (shadows, effects, filter scheduler) and `arc\room\hd\<stage>\<stage>c<room>0N0.arc` (HD backgrounds). The `.bes2` room script is `event\tr07.bes2` inside `arc\scene\tr07.arc`, which settles the "sources disagree" note below for tr07.

## Known gameplay data (unverified)

* Room scripts: `.bes2` (big-endian rEventScript). Either `nativePC/event/<stage><room>.bes2` or `event\<room>` inside `arc/scene/<room>.arc`; sources disagree.
* Trigger volumes: `nativePC/scene/event/*.evc2` (XFS v15).
* Stage codes / base room indices: tr 0, sh 36, dm 86, ch 99, bt 132, pl 141.
* Item placement and enemy set files: **unknown**.
