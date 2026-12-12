The item box model from Resident Evil HD Remaster (RE1HD, Steam app 304240) in an RE0 room, for the `Box` item box mode ([#132](https://github.com/biorand/re0/issues/132)). The access through typewriters is on [[Item Box]].

![The RE1HD item box in tr04, next to the typewriter](images/item-box-model/tr04.png)

Status: the `Box` item box mode is done ([#143](https://github.com/biorand/re0/pull/143)). The box, at half size, stands in every typewriter room and its variants. Examining it opens the lid, then the item box, and the lid closes again afterwards. The game's own obstacle collision keeps the characters out of the box: the loader adds the box to the game's table of obstacle collision boxes. The key logic is not done yet (see [What is left](#what-is-left)).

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
| `model\ia\ia7f\ia7f` | `.mod` | RE1HD `ido012.mod`, at half size (below) |
| `motion\ia\ia7f\ia7f` | `.lmt` | RE1HD `motion\ido\ido012`, its two motions swapped ([Lid animation](#lid-animation)) |

The seed has to be generated with an RE1HD install: the files are Capcom's and are not in the repository. BioRand reads them from the folder in the **`RE1HD_GAME_DIR`** environment variable (`Re0RandomizerOptions.Re1hdGamePath`). Without it, generating a `Box` seed fails with a user error that says to pick the `Typewriter` or `None` item box. `Box` is local-only. A `Box` seed carries a model and textures built from RE1HD's files, which must not reach players who don't own that game. The cloud agent (`biorand-re0 agent`) builds its randomizer with `OfferBox = false`. The configuration then offers only `None` and `Typewriter`, the agent refuses a `Box` request with a user error, and it ignores `RE1HD_GAME_DIR`. A player makes `Box` seeds with `biorand-re0 generate` and their own RE1HD install. A missing RE0 `na02.arc` (the source of the materials) is also a user error.

An archive that is there but not as expected is a user error too, naming both archives and what was wrong. That covers something that isn't an ARC, an ARC of another version, an archive without one of the files (the message names it, e.g. `motion\ido\ido012`), and one that can't be read. The generator checks every table it reads or rewrites against the file's size before it touches it. That covers the material file's textures (which must end before its first material), its materials and command list, the size of the material file it builds (at most 16 MiB), and the model's bones, group and mesh records.

### Half size

At full size the box (140 × 91 × 85) is bigger than a typewriter desk. BioRand halves it (`ItemBoxModel.DefaultScale = 0.5`, `ScaleModel`); the vertices stay as they are:

* the header's bounding sphere and box (`+0x40`, `+0x50`, `+0x60`);
* each bone's length and offset (bone info, 24 bytes per bone) and the translation of its local matrix;
* each bone's vertex **decode matrix** (the third 64-byte matrix array after the bone info): its three axes and its offset. Vertex positions are 16-bit values that this matrix turns into model space, so scaling it scales the mesh;
* the group's bounding sphere and, for each mesh, the 144-byte record after the meshes (sphere, box, matrix translation, extent).

Scaling by a power of two is exact: scaling the result by 2 gives back the original bytes. The half box renders and lights like the full one. Its footprint is about 70 × 50 (`ItemBoxPlacement.HalfLength = 35`, `HalfDepth = 25`).

## Collision

An obstacle's collision with the characters is not in its archive (the `na`/`ia` archives hold only the model, its materials and motions). It is a box in the obstacle's own space, from one of two tables in the exe, by the obstacle's subtype. The setup at `0x4E6CB0` (called from `0x4E6E50`) reads the obstacle's flags at unit `+0x67A0`, which come from `Param5`:

| Flags | Collision |
| --- | --- |
| `& 0x08` | None: the setup returns at once, and the collision code (`0x53E3A0`, `0x543860`) skips the obstacle. |
| `& 0x07` | Table 1 at `0xD88DF8`, the pushable crates: 16-byte entries `s32 subtype, f32 x, y, z` (sizes; x and z are halved into `+0x6880`). Subtypes `0x02`–`0x07`, `0x09`–`0x0C`, `0x58`. With `& 0x04` the crate can be pushed. |
| none of `0x0F` | Table 2 at `0xD88EB8`: 32-byte entries `s32 subtype, f32 max.x, min.x, max.y, min.y, max.z, min.z, u8 shape` (shape at `+0x1C`, then 3 bytes of padding), ended by subtype `-1`. 22 entries, all `ia` obstacles except `na0d`. Up is −y: `ia22` is 103 × 201 × 5 (`max (51.5, 0, 2.5)`, `min (−51.5, −201, −2.5)`). Shape is 4 on all but `ia42` (2) and `ia45` (0). |

The setup copies the entry to unit `+0x68B0` (max) and `+0x68C0` (min), the shape to `+0x68A2`, and sets `+0x67A4` to 12. `0x4E72A0` then turns the box into 12 world points at `+0x67C8` with the unit's matrix. The collision code takes an obstacle only if bit `shape` is set in the mask its caller passes.

A subtype in neither table has no collision, whatever `Param5` is. That was the box at first (`na1f`, then `ia7f`): Rebecca walked through it with `0x00`, `0x07` and `0x08`.

So the loader adds the box to table 2 (`src/loader/src/itembox.cpp`, `item_box=box` only). It copies the game's 22 entries, appends one for subtype `0x9F`, ends the copy with `-1`, and points the setup at the copy:

| Address | Original | Patched |
| --- | --- | --- |
| `0x4E6DA0` | `83 3D B8 8E D8 00 FF` `cmp dword [0xD88EB8], -1` | `cmp dword [copy], -1` |
| `0x4E6DA7` | `BF B8 8E D8 00` `mov edi, 0xD88EB8` | `mov edi, copy` |

The box's entry is the half-size model: `max (35, 0, 21)`, `min (−35, −43, −25)`, shape 4. The record's `Param5` is `0x00`. The game then blocks the box like any other obstacle, for every character it applies obstacle collision to.

Before this, the loader kept the characters out itself: once a frame (`sGameTool::move`, vtable slot `0xCB4CB4 + 0x24`) it put Rebecca and Billy back out of the footprints listed in `seed.ini` as `box=` lines. Both the hook and the lines are gone.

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

Variant scene archives (e.g. `tr1c` of `tr04`) each have their own `b.evc2` but share the room script. The box zone gets the same index in all of them, and the others are padded with empty zones. The index is the largest zone count among them, or higher if a vanilla trigger already names that zone (`ItemBoxRooms.GetFreeZoneIndex`). Every condition whose `Param1` is a zone counts (`EventScriptConditionType.UsesEventZone`: examine, use item in zone, and the others), except `Param1 = 0xFFFFFFFF`, which means anywhere in the room.

Some scripts have examine triggers for zones that their collision doesn't have. `pl07` has zones 0–6, and its trigger for zone 7 shows "A coffee pot and a glass. Both are empty." With the box at zone 7, examining the box ran both triggers: the message came first, and the box opened only after it was closed. The box in `pl07` now uses zone 8.

### Trigger (room script)

The room script (`.bes2`, [[Room Script Format]]) gets one trigger: condition `2` (examine zone), `Param1` = the zone index. Its target is new instructions at the end of the bytecode (`ItemBoxRooms.AddExamineTrigger`):

```
PlayerPause; CharPause                      ; the characters wait for the lid
anim_settype2 0x70, 0x9F, 1, 0, 0.0, 61.0   ; close motion: only makes it the current motion
anim_settype2 0x70, 0x9F, 0, 0, 0.0, 0.0    ; open the lid
anim_WaitType 0x70, 0x9F                    ; until the motion ends
CharContinue; PlayerContinue
save_point id | 0x80                        ; the item box; the script goes on when it closes
anim_settype2 0x70, 0x9F, 1, 0, 0.0, 0.0    ; close the lid
exit
```

`id` is the room's own typewriter save point (each typewriter room's script has exactly one `save_point` operand). The script must be the same in every variant archive, and BioRand checks this.

### Loader: `save_point` with `0x80`

`save_point` (handler `0x57A9D0`, operand byte at `[esp+0xB]`) runs the typewriter. At `0x57AC6E` (`C7 47 10 00 00 80 3F`, `mov dword [edi+0x10],1.0`) it starts the "There is a typewriter" prompt. The loader patches it:

* With bit `0x80` clear, the original runs: the typewriter saves as in vanilla.
* With bit `0x80` set, the loader clears the bit and jumps to the "Yes" path at `0x57AE02`. That path stores the save point in `sSaveManager+0x28` and asks for room phase 6 at `0x57AE36`. The loader's existing hook there (from #129) turns phase 6 into phase 5, the item box screen, when the box was asked for.

Logged: `itembox: box examined (save point N)`.

The Yes path from `0x57AE02` to the phase request at `0x57AE36` is straight-line code. It reads the save point from `[esp+0xB]` (`[esp+0xF]` after its `push ebx`), stores it in `sSaveManager+0x28` and calls `0x610E00`. Jumping into it from the examine site leaves nothing unset.

Without the item box hooks, the boxes' scripts still run `save_point (id | 0x80)`, and the game would store `0x81`–`0x8D` as the save's location. That happens if re0box is loaded, if the game code differs, or if the install failed. In that case, in `Box` mode, the loader masks the flag where the Yes path reads the save point (`InstallBoxSavePointFallback`, only if `0x57AE02` still has its vanilla bytes `53 8A 5C 24 0F`). The trampoline is `push ebx; mov bl,[esp+0xF]; and bl,0x7F; jmp 0x57AE07`. It installs once; re0box doesn't patch that address. Masking at the prompt site (`0x57AC6E`) is not enough: `save_point` reads its operand into `[esp+0xB]` again every frame (`call 0x57CCC0` at `0x57A9E7`). On the later frames, `[edi+0x38]==1` jumps to `0x57AC75`, past the prompt site, and Yes then reads the unmasked byte. (Found by emulating the handler in the review of #143.) With the fallback, examining a box is the room's typewriter, with its own save point. The typewriter choice trampoline is built only in `Typewriter` mode.

### Before the prompt: the typewriter's own checks

`save_point` reaches the prompt site (`0x57AC6E`) only after the typewriter's own checks, so examining a box runs them too. The same holds in `Typewriter` mode. In order, from `0x57AAF3`:

| Check | When it fails |
|---|---|
| bit 12 of the game-state flags, `*0xDCBE9C + 0x50` (`0xA885B0` returns the address) | set: yes/no prompt `0x5D4FE0(0x1D, 0x1E or 0x22, 0)` (`0x22` when `0x522AF0` gives 5 or 7), then room phase 2 |
| `0x4ECAB0` on `sPlayer` (`*0xDCBF3C`), about the controlled unit (`+0x2C`) | false: stock message `0x5D5060(0x1C, 0)`, then a phase request |
| `0x4ED8A0` on `sPlayer`, about the partner unit (`+0x3C`) | false: prompt `0x1D` |

Only when all three pass does the prompt site run, and with it the loader's box hook. In those states, examining a box shows message `0x1C` or `0x1D` instead of opening it, as the room's typewriter would. BioRand doesn't change this.

## Lid animation

RE0's animated props are obstacles too: subtype `0x20 + n` loads `nativePC\arc\game\ia\ia<n>\ia<n>.arc` with `model\ia\ia<n>\ia<n>` and the motion list `motion\ia\ia<n>\ia<n>` (`0x4E4C40`). The game ships `ia01`–`ia74`, with gaps. BioRand uses **`ia7f`** (subtype `0x9F`). Room scripts play an obstacle's motions by entity type and subtype. For example, `tr03` opens `ia02` with `anim_settype2 112, 34, 2, 0, 0, 0` (bytes `0045 70 22 0002 0000 00000000 00000000`) and waits with `anim_WaitType 112, 34` (`004B 00000070 22`).

RE1HD's `motion\ido\ido012` loads in RE0 unchanged: an LMT of the same version (`0x43`), header `"LMT\0", u16 0x43, u16 count, u32 offset[count]`, motions of 0x40 bytes (`u32 trackOffset, u32 trackCount, u32 frameCount, s32 loopFrame, …`). It has two motions with two tracks each: the root, and the rotation of bone 3, the lid. Rotations don't change with the half-size model. Its motion 0 **closes** the lid (62 frames, starting open); motion 1 **opens** it (65 frames, starting closed).

What the game does with an obstacle's motions:

| Where | What |
| --- | --- |
| spawn | A new obstacle shows the first frame of motion 0 and doesn't play it. With RE1HD's order the box stood open. |
| `anim_settype2` (opcode `0x45`, handler `0x579A90`) | Finds the unit (`0x40FFC0`, type and subtype), then plays the motion through `0x521AC0` → `0x4144D0`. It does nothing if the motion is the unit's current one (`word [unit+0x4A4]`) or not below the list's motion count (`[[unit+0xEF4]+0x68]+6`). |
| `anim_WaitType` (opcode `0x4B`) | Waits until the unit's motion has ended. If the motion was never started, it waits forever. |

So BioRand swaps the two entries of the LMT's offset table (`ItemBoxModel.BuildMotion`): motion 0 opens and starts closed, so the box stands closed. A new box's current motion is 0, though, so the first "open" would be ignored and `anim_WaitType` would hang. That is why the trigger asks for "close" just before. Both instructions run in the same frame, so the close motion is never seen, and "open" is then a change. After the box closes, "close" plays. The next time, "close" is already the current motion and its request does nothing.

The opcode handlers are in a table of 12-byte entries; the handler is the third dword, at `0xCD5BA4 + (opcode − 0x51) × 12` (`save_point` `0x51` → `0x57A9D0`).

### One box per base room

The game spawns a base room's `locfix` records in its variants too, and no vanilla variant has records of its own. At first BioRand added a record per variant: `tr04` then spawned two boxes (`tr04` and `tr1c`), and `ch05`/`sh0b` spawned four. `anim_settype2` moves only the first one, so the lid seemed not to move. The record now goes in the base room only.

## Placements

One box per typewriter room, at the same room-local spot in the room's variants (`ItemBoxRooms.Placements`). The spots were chosen on top-down maps of each room's floor (`.sbc`), doors, entries, items and examine zones, against a wall, away from doors, items and other zones, and without cutting a path. Turned means the box's long side runs along z (yaw π/2).

| Room | Variants | Position (local) | Turned |
| --- | --- | --- | --- |
| `bt04` | | (265, 0, 220) | yes |
| `ch05` | `ch17`, `ch18`, `ch19` | (640, 0, 130) | |
| `ch0d` | | (220, 0, 305) | |
| `ch0f` | | (190, 0, 100) | |
| `dm03` | | (140, 0, 210) | yes |
| `dm05` | | (220, 0, 50) | |
| `pl01` | `pl1a` | (440, 475, 165) | yes |
| `pl07` | | (480, 0, 360) | |
| `pl20` | | (50, 0, 450) | yes |
| `sh00` | `sh0a`, `sh29` | (690, 0, 1200) | yes |
| `sh0b` | `sh22`, `sh23`, `sh24` | (230, 0, 1200) | |
| `tr04` | `tr1c` | (165, 0, 180) | yes |

### Reachability

The boxes are solid, so each spot must leave the room as usable as it was. `ItemBoxReachabilityTests` checks this on the committed room data (`data/rooms`, no game needed). It uses a walk model: character centres on a 5-unit grid, at least 26 from every wall segment of the box's floor level and from the box's footprint, flooded out from the room's entries. A zone (door, typewriter, examine) counts as usable from a centre within 26 + 35 of it; the examine probe (`0x50A880`) reaches the radius plus 35 ahead. With the box in place, every zone that was usable must stay usable. Every pickup must stay as close to the nearest centre (or within 61), and no entry or enemy may be inside the footprint plus 26.

The first `dm03` spot, (340, 0, 100), stood between the room and the typewriter desk (zone 2, x 387–440). The model gave the same numbers as the review: the typewriter could not be used, the Ink Ribbon's nearest spot went from 32 to 82, and the Eliminator record at (325, 0, 124) was inside the box. The test also fails if the flood finds no spot, or if a wall runs through a box (touching one is fine).

`tr04` has the least margin: with a radius of 34 or more, its box cuts off the room's west strip (Green Herb 45 → 120, Investigation Orders 45 → 100). The in-game radius is about 26, so re-check `tr04` if that estimate goes up.

The box now stands against the shelf wall at (140, 0, 210). Verified in game: examining it opens the box (save point 4), and the typewriter works from the old spot.

In the mod (`ModBuilder.ItemBoxes`): an obstacle record per base room in `locfix00` (variants spawn it too), after BioRand's own edits to it. Each scene archive of these rooms gets the zone and the trigger, on top of any door patch.

## Verified in game

### The model

Jan 28 2025 RE0 build, gbe_fork, new game warped to `tr04`, box record in `locfix00` room 4 at (200, 0, 120), yaw 0, `Param5` `0x08`:

* The box renders with its textures next to the typewriter (screenshot above), from `na17` and from `na1f`.
* RE0's own `na02` renamed to `na13` renders (the archive and the renaming work).
* RE1HD's `.mod` with `na02`'s `.mrl` renders as checkerboard; `na02`'s `.mod` with RE1HD's `.mrl` (remapped or not) does not load.
* **No collision:** Rebecca walks through the box (its subtype is in neither collision table, [Collision](#collision)).

### `Box` mode

Jan 28 2025 build, gbe_fork, seed 132 with `itembox/mode` `Box`, new game, each room warped to with the debug options:

* The loader logs `item_box=box allow_leave=0 boxes=22`, 25 patches and `box collision (sGameTool::move): ok`. (That build still had the loader's keep-out; see [Collision](#collision).)
* In all 12 base rooms, examining the box logs `box examined` and opens the item box screen.
* The typewriter asks "Record data? Yes / No" as in vanilla.
* The box is seen from the room's cameras in every room. In `bt04` it is in front of the desk, in `pl07` at the edge of the camera, and in `sh0b` small, under a far camera.
* Walking into the box from each side, Rebecca stops at its edge.

Not tried in game: Billy as the partner walking into the box, and enemies. They go through the same obstacle collision code.

### Collision

Same build and seed, `tr04` (box at world x 2530–2580, z 145–215), loader keep-out off. Rebecca is teleported to (2625, 180), beside the box, and walks into it for 3 s:

* With the box in the collision table she stops at x = 2606, at the box's edge (the edge plus the character's radius) and slides along it. Again from (2625, 97).
* With the same loader, but the entry's subtype changed so that it never matches, she walks to x = 2552, into the box.
* With the final build (no keep-out code, no `box=` lines): she stops at x = 2606, and examining the box from (2606, 180) opens the lid and the item box (`box examined (save point 1)`); the lid closes after it.

### Lid

Same build and seed, after the changes above:

* `tr04`: before examining, the lid is closed. Pressing examine pauses Rebecca: holding a direction moves her nowhere. The lid rises over about a second, and the item box opens when it is up (about 1.2 s after the press). After the box closes, the lid comes down. A second examine works the same way.
* The spawn log shows one box (`type=0x70 sub=159`) in each room. Before the fix, `tr04` showed two.
* All 12 rooms: examining opens the item box (`pl07` too, with the box at zone 8).
* Warping to the variant ids `tr1c`, `sh0a`, `ch17` and `pl1a` gives one box each, and examining it opens the item box. The harness reports the base room's code there, so it is not certain that the variant's own scene was loaded.

## What is left

* Key logic: the box rooms are the typewriter rooms, and the generator does not use the item box yet (#131).
