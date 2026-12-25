The item box model from Resident Evil HD Remaster (RE1HD, Steam app 304240) in an RE0 room, for the `Box` item box mode ([#132](https://github.com/biorand/re0/issues/132)). The access through typewriters is on [Item Box](Item-Box.md).

![The RE1HD item box in tr04, next to the typewriter](images/item-box-model/tr04.png)

Status (17 Dec 2026, branch `inventory-size-poc`, [#190](https://github.com/biorand/re0/pull/190)): the box is a feature of the loader alone. With Options → Enhanced → Item box = Boxes ([Item Box](Item-Box.md) § Settings), the loader places RE1HD's box **at full size** in 10 save rooms at runtime, with no change to the game's files ([Placing the box](#placing-the-box-the-loader)): its archive is built into `dinput8.dll`, its collision is an entry in the game's obstacle table, and examining it opens the lid, then the item box, and the lid closes afterwards. `tr04` and `dm03` have no box (no spot fits, [Placements](#placements)). BioRand no longer has anything to do with the box. Before, BioRand's seeds placed a half-size box through `locfix00`, the rooms' event collision and their scripts; that is described where it still explains something.

## RE1HD's files in RE0

RE1HD (`bhd.exe`) and RE0 HD use the same MT Framework port, so most of its files load in RE0 unchanged. Checked on every file of the Steam RE1HD install (6,768 files, 3,809 `.arc`) against the Jan 28 2025 RE0 build:

| Format | RE1HD | RE0 | In RE0 |
| --- | --- | --- | --- |
| `.arc` ([ARC Format](ARC-Format.md)) | version 7, zlib | version 7, zlib | All 3,809 archives read with `ArcFile` (biohazard-utils). |
| `.mod` (`rModel`, `0x58A15856`) | version 210 (`0xD2`) | 210 | Loads unchanged. Same vertex format hashes (`0xB0983013`, `0xA8FAB018`). |
| `.tex` (`rTexture`, `0x241F5DEB`) | `0x209D` | `0x209D` | Loads unchanged. Same format codes (`0x14`, `0x18`, `0x19`, `0x1F`; RE1HD also uses `0x13` and `0x2B`, not checked). |
| `.mrl` (`rMaterial`, `0x2749C8A8`) | `0x22` | `0x22` | **Does not load.** See [Materials](#materials). |
| `.lmt` (motion) | | | Not tried. |

## The box in RE1HD

The item box is `model\ido\ido012\ido012` (room props are `ido*`). It is in 9 room archives under `nativePC\arc\room\`: `st01\r100`, `st01\r118`, `st03\r307`, `st03\r314`, `st03\r316`, `st03\r31a`, `st04\r403`, `st05\r502`, `st05\r50e`. Each holds the same files:

| Entry | Type | Size |
| --- | --- | --- |
| `model\ido\ido012\ido012` | `.mod` | 82,192+ bytes: 4 bones (the lid opens), 11 meshes, 4 materials, 4,749 vertices |
| `model\ido\ido012\ido012` | `.mrl` | 3,760 bytes: 4 materials, 4 textures |
| `model\ido\ido012\ido012_00_BM` / `_NM` / `_MM` | `.tex` | albedo, normal, material map |
| `motion\ido\ido012` | `.lmt` | lid animation |

The model is centred on its origin: x −70…70, y 0…85, z −50…41. Its material names are `S001_AlbedoAlpha__3`, `S015_plastic_NoEnv__`, `S025_Alp_glass__2`, `S030_iron_large_Reflect__1`. The material file's fourth texture is the room cube map `scr\CubeMap\r106_CM`, which is in `st01\r106.arc`, not with the box.

## Obstacle models in RE0

RE0 places fixed objects (crates, the train's props) as `uObstacle` units: arrange records with entity type `0x70` in `arrange\locfix00` of `nativePC\arc\arrange\loctbl.arc` ([Item Placement Format](Item-Placement-Format.md)). `locfix00` is loaded with every story mode. The record's subtype is the model:

| Address | What |
| --- | --- |
| `0x4E4C40` | Builds the paths of obstacle model `id` (stack argument 1) into a 0x200-byte buffer: `id < 0x20` → `na\na%02x\na%02x` (`0xCC80A8`); otherwise `ia\ia%02x\ia%02x` (`0xCC80BC`) and `motion\ia\ia%02x\ia%02x` (`0xCC80D0`) with `id - 0x20`. Then `arc\game\%s` (`0xCBA46C`) and `model\%s` (`0xCBA478`). |
| `0x4E6C8B`, `0x4E806C` | Its two callers (`push 2`, `push 0x70`). |

So obstacle subtype `n < 0x20` loads `nativePC\arc\game\na\na<n>\na<n>.arc` and its resource `model\na\na<n>\na<n>` (`.mod`, with the `.mrl` of the same path). The game ships `na02`–`na07`, `na09`, `na0a`–`na0c`, `na11`, `na12` (`na10` is placed but has no archive). Subtypes `0x13`–`0x1F` are free. BioRand first used `na1f`; the box is now an animated `ia` obstacle (see [Lid animation](#lid-animation)). When the model in the archive does not load, the game asks for the loose file `nativePC\model\na\na<n>\na<n>.mod` (seen in the loader's file log, about five times) and the unit spawns without a model.

`locfix00` positions are room-local (without the room's `translation`), like the other arrange tables. Parameter byte 5 (`Param5`) is `0x07` on the pushable crates and `0x08` or `0x00` on the fixed ones; with `0x08` the `na02` crate renders and the box too. It holds the obstacle's collision flags (see [Collision](#collision)); the box uses `0x00`. The record spawns as `kind=object` in the loader's spawn log.

## Materials

RE1HD's `.mrl` is rejected by RE0. Its layout (version `0x22`):

```
0x00 "MRL\0", u32 version 0x22, u32 materialCount, u32 textureCount, u32 (hash), u32 textureOffset, u32 materialOffset
texture (0x4C): u32 type (rTexture 0x241F5DEB), u32, u32, char path[64] (NUL, then 0xCD filler)
material (0x3C):
  +0x00 u32 type (0x5FB0EBE4 in both games)
  +0x04 u32 name hash = JAMCRC (CRC-32 without the final XOR) of the material name in the .mod
  +0x08 u32 command list size (commands and their data)
  +0x0C u32 state refs [3]
  +0x18 u32 0x200DC000 | command count (the 0x200DC000 bits vary)
  +0x34 u32 command list offset, 16-byte aligned
command (12 bytes): u32 index12 << 20 | 0xDCDC << 4 | type, u32 value, u32 ref
  type 0, 2: value is a shader object ref; type 1: value is a data offset (relative to the list); type 3: value is a texture number (1-based)
```

A **shader object ref** is `hash20 << 12 | index12`: the hash of a shader object (state, constant buffer, sampler, technique) and its index in the game's own shader list. Across every `.mrl` of both games, each hash has a single index per game, but RE1HD's indices are 6 to 8 lower than RE0's (`62B2D`: RE1HD `171`, RE0 `178`; `78205`: `5A5`/`5AD`; …). The index also appears in each command word's top 12 bits. Remapping every ref and command word by hash (229 refs in `ido012.mrl`) is not enough: one of the box's materials (`S025_Alp_glass__2`) uses three shader objects that no RE0 material uses (`9F352`, `C48F7`, `EFCA3`), and the remapped file was still rejected after that material was pointed at another one's commands and the cube map was added. The cause was not found.

What works: an **RE0 material file** built from RE0's crate material (`model\na\na02\na02.mrl`, one material `sm_oldtree` with the standard shader):

* the header and texture table of `na02.mrl`, with its own textures (`model\na\na02\na02_00_NM`, `_BM`, `_MM`) replaced by the box's (`model\ido\ido012\ido012_00_NM`, …); the shared `model\textures\BH_boing_fs_BM` stays;
* one copy of the `na02` material per material of the box, with the box material's name hash;
* one copy of `na02`'s command list (and its data) per material, each 16-byte aligned. Offsets inside a list are relative to it, so they don't change. With the list not aligned the model does not load.

The box then renders with RE0's standard shading. Without a material whose name hash matches a mesh's material, that mesh is drawn with the checkerboard placeholder (which is how a model with the wrong material file looks). In BioRand: `ItemBoxModel.BuildMaterial` / `BuildArc` (`src/BioRand.RE0/Mod/ItemBoxModel.cs`), and `tools/itembox-model/test-mod.cs` makes a test mod with the box in one room.

## The box archive

`nativePC\arc\game\ia\ia7f\ia7f.arc` (obstacle subtype `0x9F`):

| Entry | Type | From |
| --- | --- | --- |
| `model\ido\ido012\ido012_00_NM`, `_BM`, `_MM` | `.tex` | RE1HD, unchanged |
| `model\ia\ia7f\ia7f` | `.mrl` | built as above |
| `model\ia\ia7f\ia7f` | `.mod` | RE1HD `ido012.mod`, at full size |
| `motion\ia\ia7f\ia7f` | `.lmt` | RE1HD `motion\ido\ido012`, its two motions swapped ([Lid animation](#lid-animation)) |

The built archive is committed at `src/loader/res/itembox/nativePC/arc/game/ia/ia7f/ia7f.arc` (with the list screen's files, [Item Box Screen](Item-Box-Screen.md)) and built into `dinput8.dll` as an RCDATA resource (`res/embedded.rc.in`, `src/enhanced/embedded.h`). The loader serves those resources as a built-in mod of stored zip entries read from memory, listed before every mod in `mods\`, so a mod's own copy of a file wins (log `mods: 1. (built in) (4 files)`, `zip ...\ia7f.arc <- (built in)`). The tool `tools/itembox-data` builds the files again from RE1HD's `r100.arc` and RE0's `na02.arc`:

```
dotnet run --project tools/itembox-data -- --re0 <RE0 folder> --re1hd <RE1HD folder>
```

Its tests (`test/BioRand.RE0.Tests/ItemBoxData/`) check a fresh build against the committed files when `RE0_GAME_DIR` and `RE1HD_GAME_DIR` are set. A missing or unexpected input archive is a user error that names it.

### Size

The box is RE1HD's at full size: 140 × 91 × 85 (x −70…70, y 0…85, z −50…41). It doesn't fit `tr04` (the first save room, on the train) or, against a wall, `dm03`.

Until 17 Dec 2026 BioRand halved it (`ItemBoxModel.ScaleModel` with 0.5), because at full size it is bigger than a typewriter desk. Scaling went through the header's bounding sphere and box, each bone's length, offset and local translation, each bone's vertex decode matrix (16-bit vertex positions are turned into model space by it), and the group's and meshes' bounds; scaling by a power of two is exact.

## Collision

An obstacle's collision with the characters is not in its archive (the `na`/`ia` archives hold only the model, its materials and motions). It is a box in the obstacle's own space, from one of two tables in the exe, by the obstacle's subtype. The setup at `0x4E6CB0` (called from `0x4E6E50`) reads the obstacle's flags at unit `+0x67A0`, which come from `Param5`:

| Flags | Collision |
| --- | --- |
| `& 0x08` | None: the setup returns at once, and the collision code (`0x53E3A0`, `0x543860`) skips the obstacle. |
| `& 0x07` | Table 1 at `0xD88DF8`, the pushable crates: 16-byte entries `s32 subtype, f32 x, y, z` (sizes; x and z are halved into `+0x6880`). Subtypes `0x02`–`0x07`, `0x09`–`0x0C`, `0x58`. With `& 0x04` the crate can be pushed. |
| none of `0x0F` | Table 2 at `0xD88EB8`: 32-byte entries `s32 subtype, f32 max.x, min.x, max.y, min.y, max.z, min.z, u8 shape` (shape at `+0x1C`, then 3 bytes of padding), ended by subtype `-1`. 22 entries, all `ia` obstacles except `na0d`. Up is −y: `ia22` is 103 × 201 × 5 (`max (51.5, 0, 2.5)`, `min (−51.5, −201, −2.5)`). Shape is 4 on all but `ia42` (2) and `ia45` (0). |

The setup copies the entry to unit `+0x68B0` (max) and `+0x68C0` (min), the shape to `+0x68A2`, and sets `+0x67A4` to 12. `0x4E72A0` then turns the box into 12 world points at `+0x67C8` with the unit's matrix. The collision code takes an obstacle only if bit `shape` is set in the mask its caller passes.

A subtype in neither table has no collision, whatever `Param5` is. That was the box at first (`na1f`, then `ia7f`): Rebecca walked through it with `0x00`, `0x07` and `0x08`.

So the loader adds the box to table 2 (`src/loader/src/enhanced/itembox.cpp`, Item box = Boxes only). It copies the game's 22 entries, appends one for subtype `0x9F`, ends the copy with `-1`, and points the setup at the copy:

| Address | Original | Patched |
| --- | --- | --- |
| `0x4E6DA0` | `83 3D B8 8E D8 00 FF` `cmp dword [0xD88EB8], -1` | `cmp dword [copy], -1` |
| `0x4E6DA7` | `BF B8 8E D8 00` `mov edi, 0xD88EB8` | `mov edi, copy` |

The box's entry is the full-size model: `max (70, 0, 41)`, `min (−70, −85, −50)`, shape 4 (the half-size box had `max (35, 0, 21)`, `min (−35, −43, −25)`). The obstacle's flags are `0x00`. The game then blocks the box like any other obstacle, for every character it applies obstacle collision to.

Before this, the loader kept the characters out itself: once a frame (`sGameTool::move`, vtable slot `0xCB4CB4 + 0x24`) it put Rebecca and Billy back out of the footprints listed in `seed.ini` as `box=` lines. Both the hook and the lines are gone.

## Placing the box (the loader)

`src/loader/src/enhanced/itemboxroom.cpp`, installed by the item box with Item box = Boxes. The box is spawned as a unit, not added to `sArrange`: `sArrange`'s slots are saved with the game and shared with dropped items, so nothing of the box goes into a save.

| Step | Where | What the loader does |
|---|---|---|
| Preload | `sArrange::preLoadCharaResource(room)` (`0x411A70`, `__thiscall`, `ret 4`; calls at `0x552D3B`, `0x58037F`, `0x60F819`, `0x60F84D`) | After it, for a box room: `sGameChara::preLoad(0x70, 0x9F, 0)` (`0x5203D0`, `ret 0xC`). |
| Keep it loaded | `sGameChara::checkUnLoadResource` (`0x51F7F0`) unloads every resource no placement record of the rooms uses, through `0x410540` (`bool __thiscall(sArrange, roomA, roomB, type, sub)`, `ret 0x10`, call at `0x51F941`) | The call answers true for `0x70`/`0x9F` in a box room. Without this the model is unloaded right after the preload and the box spawns with no model (`+0xEF0`/`+0xEF4` null) and no motions. |
| Spawn | `sSceneInfo::loadLocate(SceneInfo*)` (`0x61B240`, `ret 4`; six calls: `0x57FF7E`, `0x60EDDE`, `0x60EEAD`, `0x60EFDD`, `0x60FB5C`, `0x61E6BB`) spawns the room's records with `sArrange::loadCharRaw` (`0x410BB0`) | After it, as `loadCharRaw` does for a record: `sGameChara::create(0x70, 0x9F, *0xDCF2E4 (CreateFlag::Empty), scene)` (`0x51FA40`, `ret 0x10`); the angle from `sArrange::convertRotItemData(0x70, 0x9F, in, out)` (`0x40F830`, `__thiscall` on `sArrange`, `ret 0x10`) of (0, yaw, 0) into `uCoord::setAngle` (`0x719F20`); the position (room-local plus the scene's translation, `SceneInfo+0x20`) at unit `+0x40`; scale 1 at `+0x60`; `uGameModel::setModelVisible(1, true)` (`0x6534F0`); the unit's `onLoad(record)` (vtable `+0x90`, `uObstacle::onLoad` `0x4E77B0`, which copies the record's flags `+0x1C` to `+0x67A0`: 0); `sSceneInfo::entryChara(scene, unit)` (`0x619E30`). One box per room: `loadLocate` runs again for some events. Log `itembox: box in ch0d at (1900, 0, 1540)`. |

The scene's room (`SceneInfo+0x08`) is the base room, so a variant (`ch17` of `ch05`, …) gets its base room's box.

### Examine

Each frame of play (`cRoomPhaseMain::move`, `room.cpp`) the loader tests the controlled character's examine probe against the box, under the same conditions as a script's examine trigger (`cEventCheck::trig_SCAN_FRONT`, `0x564070`):

* the room phase (`sRoomControl::getPhase`, `0x60D780`) is not 5 or 7;
* the game's own probe found no event zone: `getExtraAtariNo(1)` (`0x522D80`) of `sPlayer::getMain` (`0x4EC780`) is −1, so the room's own examine zones come first;
* the action button: `sGamePad::getPlayerPad(0)` (`0x600630`, on `*0xE2D7C8`), its vtable `+0x48`;
* the character is free to act: `0x4EC1E0(7)` on `sPlayer` returns 0;
* one of the three points of `uPlayerBase::checkExtraAtari` (`0x50A880`) is in the box's footprint plus 10: the position plus the forward axis (unit `+0xD0`) times the screen-collision radius (`getScrAtari(0)` `0x5264A0`, `+0x0C`) plus 35 (`[0xD8DC40]`), plus 25 (`[0xD8DC44]`), and 35 (`[0xD8DC48]`);
* the typewriter's own checks that don't concern the partner (`save_point`, `0x57AAF3`): bit 12 of the game-state flags (`0xA885B0`) clear, and `0x4ECAB0` on `sPlayer` true.

Then `evCmd_PlayerPause` (`0x56C620`) and `evCmd_CharPause` (`0x56C7B0`), called with no script context (they take null), and the lid opens. When the open motion has ended (`uCharaBase::animIsPlaying`, `0x521A00`), `CharContinue`/`PlayerContinue` (`0x56C830`, `0x56C700`) and the item box opens as the typewriter's choice does. When the box screen has closed, the lid closes. Log `itembox: box examined; the lid opens`, `itembox: opened (examined)`.

Before 17 Dec 2026, BioRand did this with the rooms' files: an examine zone added to `scene\event\<room>b.evc2` (XFS 15.1, `rEventCollision` with an `MtArray` of `EventCollisionDataMesh`; variants padded so the zone index matched), a trigger (condition 2, examine zone) in the room script running `PlayerPause; CharPause; anim_settype2 …; anim_WaitType …; CharContinue; PlayerContinue; save_point id | 0x80; anim_settype2 …`, and the loader turning `save_point` with bit `0x80` into the item box at the prompt site `0x57AC6E`. Some scripts examine zones their collision doesn't have (`pl07` zone 7: "A coffee pot and a glass. Both are empty."), so the zone index had to avoid every zone a condition names.

## Lid animation

RE0's animated props are obstacles too: subtype `0x20 + n` loads `nativePC\arc\game\ia\ia<n>\ia<n>.arc` with `model\ia\ia<n>\ia<n>` and the motion list `motion\ia\ia<n>\ia<n>` (`0x4E4C40`). The game ships `ia01`–`ia74`, with gaps. BioRand uses **`ia7f`** (subtype `0x9F`). Room scripts play an obstacle's motions by entity type and subtype. For example, `tr03` opens `ia02` with `anim_settype2 112, 34, 2, 0, 0, 0` (bytes `0045 70 22 0002 0000 00000000 00000000`) and waits with `anim_WaitType 112, 34` (`004B 00000070 22`).

RE1HD's `motion\ido\ido012` loads in RE0 unchanged: an LMT of the same version (`0x43`), header `"LMT\0", u16 0x43, u16 count, u32 offset[count]`, motions of 0x40 bytes (`u32 trackOffset, u32 trackCount, u32 frameCount, s32 loopFrame, …`). It has two motions with two tracks each: the root, and the rotation of bone 3, the lid. Rotations don't change with the half-size model. Its motion 0 **closes** the lid (62 frames, starting open); motion 1 **opens** it (65 frames, starting closed).

What the game does with an obstacle's motions:

| Where | What |
| --- | --- |
| spawn | A new obstacle shows the first frame of motion 0 and doesn't play it. With RE1HD's order the box stood open. |
| `anim_settype2` (opcode `0x45`, handler `0x579A90`) | Finds the unit (`0x40FFC0`, type and subtype), then plays the motion through `0x521AC0` → `0x4144D0`. It does nothing if the motion is the unit's current one (`word [unit+0x4A4]`) or not below the list's motion count (`[[unit+0xEF4]+0x68]+6`). |
| `anim_WaitType` (opcode `0x4B`) | Waits until the unit's motion has ended. If the motion was never started, it waits forever. |

So the archive's LMT has the two entries of its offset table swapped (`ItemBoxModel.BuildMotion`): motion 0 opens and starts closed, so the box stands closed (`onLoad` sets motion 0 without playing it). The loader plays the motions with `uCharaBase::animSet(motion, 0x10, 0.0, 0.0)` (`0x521AC0`; `0x10` is what `anim_settype2`'s flags 0 become, `0x57CEB0`): 0 opens, 1 closes. Called directly it always plays, unlike `anim_settype2`, which skips the unit's current motion (BioRand's script asked for "close" first for that reason).

## Placements

`src/loader/src/enhanced/itembox_places.h`: one box per save room, at a room-local spot, its long side along x, or along z when turned (yaw π/2). Chosen on top-down maps of each room (floor, walls, doors, entries, items, examine zones), against a wall, away from doors, items and other zones, without cutting a path, and checked by the reachability test below. Save points are the room's typewriter's.

| Room | Variants | Position (local) | Turned | Save point | Why it is where it is |
| --- | --- | --- | --- | --- | --- |
| `bt04` | | (245, 0, 220) | yes | 8 | Against the desk; at full size the half box's spot (265) ran through it. |
| `ch05` | `ch17`, `ch18`, `ch19` | (635, 0, 270) | | 6 | Against the hall's west wall; the old spot (640, 130) crosses the north wall, and moving it south would block the Empty Bottle. |
| `ch0d` | | (400, 0, 440) | | 7 | South-east corner, against the south wall; the old spot (220, 305) passes but blocks the way to the typewriter. |
| `ch0f` | | (75, 0, 320) | yes | 5 | South-west corner; the old spot (190, 100) crosses the north wall, and south of it keeps the Ink Ribbon out of reach. |
| `dm05` | | (220, 0, 75) | | 13 | Against the north wall. |
| `pl01` | `pl1a` | (220, 475, 920) | | 9 | South-west corner of the upper floor's south hall; the old alcove is 60 wide. |
| `pl07` | | (480, 0, 340) | | 10 | Against the wall south of the corridor. |
| `pl20` | | (70, 0, 450) | yes | 11 | Against the west wall. |
| `sh00` | `sh0a`, `sh29` | (1345, 0, 1180) | yes | 2 | Against the hall's east wall; the old spot (690, 1200) blocks the way along the south wall. |
| `sh0b` | `sh22`, `sh23`, `sh24` | (230, 0, 1215) | | 3 | Against the south wall. |

**No box:** `tr04` (no spot passes anywhere in the room, both turns, 5-unit grid; a test checks this) and `dm03` (27 spots pass, all free in the middle of the room, each a detour of about 285 from the corridor to the typewriter; the best is (230, 0, 150) turned).

### Reachability

`test/BioRand.RE0.Tests/ItemBoxReachabilityTests.cs` reads `kPlaces` from the header and checks it on the committed room data (`data/rooms`, no game needed), in every variant too. Walk model: character centres on a 5-unit grid, at least 26 from every wall segment of the box's floor level and from the footprint (±50 on the depth, so either turn direction is covered), flooded from the room's entries. With the box in place every zone that was usable stays usable (a centre within 26 + 35 of it), every pickup stays as close to the nearest centre (or within 61), no entry or enemy is inside the footprint plus 26, no wall runs through the box, the box stands on the room's floor, and it can be examined from a reachable centre within 26 + 35 of its nearer side. A game-data test checks each save point against the room script's single `save_point` and that every typewriter room is either placed or deliberately left out. Weakness: in `ch0d` and `sh00` the flood leaks outside the walls; those two were also checked with a flood limited to the walk grid and a detour measure.

## Verified in game

### In the loader, full size (17 Dec 2026)

Jan 28 2025 build, gbe_fork, branch `inventory-size-poc`, no mod, Item box = Boxes, 8 bag slots, warped to each room with the bot (`WarpRoom`), teleported beside the box and F pressed:

* All 10 rooms: `itembox: box in <room> at (…)`, the lid opens, the item box screen opens with the list, and after closing it `itembox: closed` and the lid comes down: `bt04`, `ch05`, `ch0d`, `ch0f`, `dm05`, `pl01`, `pl07`, `pl20`, `sh00`, `sh0b`.
* `ch0d`: walking into the box's north face, Rebecca slides along it and stops at its corner, outside the footprint.
* The archive and the list's files come from the built-in mod; nothing is in `mods\`.
* Earlier, with the half-size archive at `tr04`: the same at 6 slots with Billy in the party (V in the box screen shows his bag).

![The full-size box in ch0d](images/item-box-model/ch0d-full.jpg)

After closing the box in each room (the box is in view in `ch05`, `ch0d`, `ch0f`, `dm05`, `pl01` and `pl20`; elsewhere the camera behind the character doesn't show it):

![The ten rooms after closing the box](images/item-box-model/rooms-full.jpg)

Not tried: Billy or enemies walking into the box, co-op.

### Before: BioRand's half-size box (#143)

#### The model

Jan 28 2025 RE0 build, gbe_fork, new game warped to `tr04`, box record in `locfix00` room 4 at (200, 0, 120), yaw 0, `Param5` `0x08`:

* The box renders with its textures next to the typewriter (screenshot above), from `na17` and from `na1f`.
* RE0's own `na02` renamed to `na13` renders (the archive and the renaming work).
* RE1HD's `.mod` with `na02`'s `.mrl` renders as checkerboard; `na02`'s `.mod` with RE1HD's `.mrl` (remapped or not) does not load.
* **No collision:** Rebecca walks through the box (its subtype is in neither collision table, [Collision](#collision)).

#### `Box` mode

Jan 28 2025 build, gbe_fork, seed 132 with `itembox/mode` `Box`, new game, each room warped to with the debug options:

* The loader logs `item_box=box allow_leave=0 boxes=22`, 25 patches and `box collision (sGameTool::move): ok`. (That build still had the loader's keep-out; see [Collision](#collision).)
* In all 12 base rooms, examining the box logs `box examined` and opens the item box screen.
* The typewriter asks "Record data? Yes / No" as in vanilla.
* The box is seen from the room's cameras in every room. In `bt04` it is in front of the desk, in `pl07` at the edge of the camera, and in `sh0b` small, under a far camera.
* Walking into the box from each side, Rebecca stops at its edge.

Not tried in game: Billy as the partner walking into the box, and enemies. They go through the same obstacle collision code.

#### Collision

Same build and seed, `tr04` (box at world x 2530–2580, z 145–215), loader keep-out off. Rebecca is teleported to (2625, 180), beside the box, and walks into it for 3 s:

* With the box in the collision table she stops at x = 2606, at the box's edge (the edge plus the character's radius) and slides along it. Again from (2625, 97).
* With the same loader, but the entry's subtype changed so that it never matches, she walks to x = 2552, into the box.
* With the final build (no keep-out code, no `box=` lines): she stops at x = 2606, and examining the box from (2606, 180) opens the lid and the item box (`box examined (save point 1)`); the lid closes after it.

#### Lid

Same build and seed, after the changes above:

* `tr04`: before examining, the lid is closed. Pressing examine pauses Rebecca: holding a direction moves her nowhere. The lid rises over about a second, and the item box opens when it is up (about 1.2 s after the press). After the box closes, the lid comes down. A second examine works the same way.
* The spawn log shows one box (`type=0x70 sub=159`) in each room. Before the fix, `tr04` showed two.
* All 12 rooms: examining opens the item box (`pl07` too, with the box at zone 8).
* Warping to the variant ids `tr1c`, `sh0a`, `ch17` and `pl1a` gives one box each, and examining it opens the item box. The harness reports the base room's code there, so it is not certain that the variant's own scene was loaded.

## What is left

* `tr04` and `dm03` have no box. In Boxes mode their typewriters only save.
* Key logic: BioRand's seeds don't take the box into account (they stay beatable without it).
