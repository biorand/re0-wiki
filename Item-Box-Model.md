The item box model from Resident Evil HD Remaster (RE1HD, Steam app 304240) in an RE0 room, for the `Box` item box mode ([#132](https://github.com/biorand/re0/issues/132)). The access through typewriters is on [[Item Box]].

![The RE1HD item box in tr04, next to the typewriter](images/item-box-model/tr04.png)

Status: the model renders in RE0 rooms. Collision, the examine prompt, the `Box` setting, the placement in every typewriter room and the key logic are not done yet (see [What is left](#what-is-left)).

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

The seed has to be generated with an RE1HD install: the files are Capcom's and are not in the repository.

## Verified in game

Jan 28 2025 RE0 build, gbe_fork, new game warped to `tr04`, box record in `locfix00` room 4 at (200, 0, 120), yaw 0, `Param5` `0x08`:

* The box renders with its textures next to the typewriter (screenshot above), from `na17` and from `na1f`.
* RE0's own `na02` renamed to `na13` renders (the archive and the renaming work).
* RE1HD's `.mod` with `na02`'s `.mrl` renders as checkerboard; `na02`'s `.mod` with RE1HD's `.mrl` (remapped or not) does not load.
* **No collision:** Rebecca walks through the box.

## What is left

* Collision: the obstacle has none. Options: a room collision (`.sbc`) block, or the crate's collision if it comes from the obstacle type.
* Examine: open the box when the player examines it (an examine zone or a loader hook), and the lid animation (`motion\ido\ido012`, perhaps as an `ia` obstacle, which loads a motion).
* `Box` in the **Item box** setting: place the box in every typewriter room, and typewriters no longer open it.
* Key logic: box rooms instead of typewriter rooms (#131).
