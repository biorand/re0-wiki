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

Open question: does the engine read loose files that override arc contents? See the issue on this.

## Known gameplay data (unverified)

* Room scripts: `.bes2` (big-endian rEventScript). Either `nativePC/event/<stage><room>.bes2` or `event\<room>` inside `arc/scene/<room>.arc`; sources disagree.
* Trigger volumes: `nativePC/scene/event/*.evc2` (XFS v15).
* Stage codes / base room indices: tr 0, sh 36, dm 86, ch 99, bt 132, pl 141.
* Item placement and enemy set files: **unknown**.
