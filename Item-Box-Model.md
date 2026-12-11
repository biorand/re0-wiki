The item box model from Resident Evil HD Remaster (RE1HD, Steam app 304240) in an RE0 room, for the `Box` item box mode ([#132](https://github.com/biorand/re0/issues/132)). The access through typewriters is on [[Item Box]].

![The RE1HD item box in tr04, next to the typewriter](images/item-box-model/tr04.png)

Status: the `Box` item box mode is done ([#143](https://github.com/biorand/re0/pull/143)). The box, at half size, stands in every typewriter room and its variants. Examining it opens the item box, and the loader keeps the characters out of it. The key logic and the lid animation are not done yet (see [What is left](#what-is-left)).

## RE1HD's files in RE0

RE1HD (`bhd.exe`) and RE0 HD use the same MT Framework port, so most of its files load in RE0 unchanged. Checked on every file of the Steam RE1HD install (6,768 files, 3,809 `.arc`) against the Jan 28 2025 RE0 build:

| Format | RE1HD | RE0 | In RE0 |
| --- | --- | --- | --- |
| `.arc` ([[ARC Format]]) | version 7, zlib | version 7, zlib | All 3,809 archives read with `ArcFile` (biohazard-utils). |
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

RE0 places fixed objects (crates, the train's props) as `uObstacle` units: arrange records with entity type `0x70` in `arrange\locfix00` of `nativePC\arc\arrange\loctbl.arc` ([[Item Placement Format]]). `locfix00` is loaded with every story mode. The record's subtype is the model:

| Address | What |
| --- | --- |
| `0x4E4C40` | Builds the paths of obstacle model `id` (stack argument 1) into a 0x200-byte buffer: `id < 0x20` → `na\na%02x\na%02x` (`0xCC80A8`); otherwise `ia\ia%02x\ia%02x` (`0xCC80BC`) and `motion\ia\ia%02x\ia%02x` (`0xCC80D0`) with `id - 0x20`. Then `arc\game\%s` (`0xCBA46C`) and `model\%s` (`0xCBA478`). |
| `0x4E6C8B`, `0x4E806C` | Its two callers (`push 2`, `push 0x70`). |

So obstacle subtype `n < 0x20` loads `nativePC\arc\game\na\na<n>\na<n>.arc` and its resource `model\na\na<n>\na<n>` (`.mod`, with the `.mrl` of the same path). The game ships `na02`–`na07`, `na09`, `na0a`–`na0c`, `na11`, `na12` (`na10` is placed but has no archive). Subtypes `0x13`–`0x1F` are free; BioRand uses **`na1f`**. When the model in the archive does not load, the game asks for the loose file `nativePC\model\na\na<n>\na<n>.mod` (seen in the loader's file log, about five times) and the unit spawns without a model.

`locfix00` positions are room-local (without the room's `translation`), like the other arrange tables. Parameter byte 5 (`Param5`) is `0x07` on the pushable crates and `0x08` or `0x00` on the fixed ones; with `0x08` the `na02` crate renders and the box too. The record spawns as `kind=object` in the loader's spawn log.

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

`nativePC\arc\game\na\na1f\na1f.arc`:

| Entry | Type | From |
| --- | --- | --- |
| `model\ido\ido012\ido012_00_NM`, `_BM`, `_MM` | `.tex` | RE1HD, unchanged |
| `model\na\na1f\na1f` | `.mrl` | built as above |
| `model\na\na1f\na1f` | `.mod` | RE1HD `ido012.mod`, unchanged |

The seed has to be generated with an RE1HD install: the files are Capcom's and are not in the repository. BioRand reads them from the folder in the **`RE1HD_GAME_DIR`** environment variable (`Re0RandomizerOptions.Re1hdGamePath`). Without it, generating a `Box` seed fails with a user error.

### Half size

At full size the box (140 × 91 × 85) is bigger than a typewriter desk. BioRand halves it (`ItemBoxModel.DefaultScale = 0.5`, `ScaleModel`); the vertices stay as they are:

* the header's bounding sphere and box (`+0x40`, `+0x50`, `+0x60`);
* each bone's length and offset (bone info, 24 bytes per bone) and the translation of its local matrix;
* each bone's vertex **decode matrix** (the third 64-byte matrix array after the bone info): its three axes and its offset. Vertex positions are 16-bit values that this matrix turns into model space, so scaling it scales the mesh;
* the group's bounding sphere and, for each mesh, the 144-byte record after the meshes (sphere, box, matrix translation, extent).

Scaling by a power of two is exact: scaling the result by 2 gives back the original bytes. The half box renders and lights like the full one. Its footprint is about 70 × 50 (`ItemBoxPlacement.HalfLength = 35`, `HalfDepth = 25`).

## Collision

Obstacles have **no collision with the characters**, for every `Param5` tried (`0x00`, `0x07`, `0x08`): Rebecca, teleported into the box, walked out of it. Where the game's own crates block the characters must come from elsewhere (likely the room's collision, `.sbc`; not checked).

So the loader keeps the characters out (`src/loader/src/itembox.cpp`). `seed.ini` lists every box (see [[Item Box]] § `seed.ini`). Once per frame, for the controlled character and the partner, if a character's feet are inside a box's footprint grown by 22 (`kBoxKeepOut`), the loader puts the character back. It first restores the previous z, then the previous x, then both, so the character slides along the box. It never pushes a character through a nearby wall.

| Address | What |
| --- | --- |
| `0xCB4CB4 + 0x24` | `sGameTool` vtable slot `move`, called once per frame in the game. The loader puts its hook in the slot and calls the old value first, which keeps it compatible with the bot hook in the same slot. |
| `0xDCBF3C` | `sPlayer`; `+0x2C` the controlled unit, `+0x3C` the partner. |
| unit `+0x40` | position (world: room-local plus the scene's `translation`). |
| unit `+0xFF4` | `cScene*`; `+0x0C` its room id, `+0x08` the base room (for variants). |

## Examine

### Examine zone (`scene\event\<room>b.evc2`)

Examining something means the player's forward probe hits a zone of the room's `b` event collision (`scene\event\<room>b`, `.evc2`, [[Collision Format]]). The game's zones lie on the examined object itself. BioRand adds one zone, an axis-aligned box of 12 triangles, around the item box. It is the footprint plus 10 on each side, from the floor −10 to +10.

The file is XFS 15.1. `ItemBoxRooms.WriteEventCollision` writes it with the template's header and class schema. It round-trips all 550 shipped `evc2` files byte for byte. The data after the schema (at `0x18 + [0x14]`):

```
object header: u16 classIndex*2+1, u16 objectId, u32 size (bytes after this field)
object 0  rEventCollision: u32 1 (mData), <object 1>, u32 1 (mQuality), s32 quality
object 1  MtArray:         u32 1, u8 mAutoDelete, u32 N (mpArray), <objects 2..N+1>
object 2+ EventCollisionDataMesh: u32 triangleCount, triangle[48]: 3 × (f32 x, y, z, f32 w)
```

Header `+0x08` is the object count (`N + 2`). An empty zone is a mesh with no triangles.

Variant scene archives (e.g. `tr1c` of `tr04`) each have their own `b.evc2` but share the room script. The box zone gets the same index in all of them: the largest zone count among them. The others are padded with empty zones.

### Trigger (room script)

The room script (`.bes2`, [[Room Script Format]]) gets one trigger: condition `2` (examine zone), `Param1` = the zone index. Its target is two new instructions at the end of the bytecode, `save_point (id | 0x80)` and `exit`. `id` is the room's own typewriter save point (each typewriter room's script has exactly one `save_point` operand). The script must be the same in every variant archive, and BioRand checks this.

### Loader: `save_point` with `0x80`

`save_point` (handler `0x57A9D0`, operand byte at `[esp+0xB]`) runs the typewriter. At `0x57AC6E` (`C7 47 10 00 00 80 3F`, `mov dword [edi+0x10],1.0`) it starts the "There is a typewriter" prompt. The loader patches it:

* With bit `0x80` clear, the original runs: the typewriter saves as in vanilla.
* With bit `0x80` set, the loader clears the bit and jumps to the "Yes" path at `0x57AE02`. That path stores the save point in `sSaveManager+0x28` and asks for room phase 6 at `0x57AE36`. The loader's existing hook there (from #129) turns phase 6 into phase 5, the item box screen, when the box was asked for.

Logged: `itembox: box examined (save point N)`.

## Placements

One box per typewriter room, at the same room-local spot in the room's variants (`ItemBoxRooms.Placements`). The spots were chosen on top-down maps of each room's floor (`.sbc`), doors, entries, items and examine zones, against a wall, away from doors, items and other zones, and without cutting a path. Turned means the box's long side runs along z (yaw π/2).

| Room | Variants | Position (local) | Turned |
| --- | --- | --- | --- |
| `bt04` | | (265, 0, 220) | yes |
| `ch05` | `ch17`, `ch18`, `ch19` | (640, 0, 130) | |
| `ch0d` | | (220, 0, 305) | |
| `ch0f` | | (190, 0, 100) | |
| `dm03` | | (340, 0, 100) | yes |
| `dm05` | | (220, 0, 50) | |
| `pl01` | `pl1a` | (440, 475, 165) | yes |
| `pl07` | | (480, 0, 360) | |
| `pl20` | | (50, 0, 450) | yes |
| `sh00` | `sh0a`, `sh29` | (690, 0, 1200) | yes |
| `sh0b` | `sh22`, `sh23`, `sh24` | (230, 0, 1200) | |
| `tr04` | `tr1c` | (165, 0, 180) | yes |

In the mod (`ModBuilder.ItemBoxes`): an obstacle record per room and variant in `locfix00`, after BioRand's own edits to it. Each scene archive of these rooms gets the zone and the trigger, on top of any door patch.

## Verified in game

### The model

Jan 28 2025 RE0 build, gbe_fork, new game warped to `tr04`, box record in `locfix00` room 4 at (200, 0, 120), yaw 0, `Param5` `0x08`:

* The box renders with its textures next to the typewriter (screenshot above), from `na17` and from `na1f`.
* RE0's own `na02` renamed to `na13` renders (the archive and the renaming work).
* RE1HD's `.mod` with `na02`'s `.mrl` renders as checkerboard; `na02`'s `.mod` with RE1HD's `.mrl` (remapped or not) does not load.
* **No collision:** Rebecca walks through the box.

### `Box` mode

Jan 28 2025 build, gbe_fork, seed 132 with `itembox/mode` `Box`, new game, each room warped to with the debug options:

* The loader logs `item_box=box allow_leave=0 boxes=22`, 25 patches and `box collision (sGameTool::move): ok`.
* In all 12 base rooms, examining the box logs `box examined` and opens the item box screen.
* The typewriter asks "Record data? Yes / No" as in vanilla.
* The box is seen from the room's cameras in every room. In `bt04` it is in front of the desk, in `pl07` at the edge of the camera, and in `sh0b` small, under a far camera.
* Walking into the box from each side, Rebecca stops at its edge.

Not tried in game: the variant rooms (the same files are checked by the tests) and Billy as the partner walking into the box.

## What is left

* The lid animation (`motion\ido\ido012`, perhaps as an `ia` obstacle, which loads a motion).
* Collision from the room (`.sbc`) instead of the loader, so that enemies and the camera see it too.
* Key logic: the box rooms are the typewriter rooms, and the generator does not use the item box yet (#131).
