# Collision Format (`.sbc` / `rCollision`)

> [!NOTE]
> **Verification status (Jan 28 2025 build, `MasterRelease Jan 28 2025 16:45:59`, base `0x400000`, no ASLR)**: Verified across all **317** packed `scene\scr\*.sbc` entries inside **220** `nativePC/arc/scene/*.arc` archives and all **329** loose `nativePC/scene/scr/*.sbc` files (`166` `*a.sbc` + `163` `*e.sbc`, `0` length mismatches, `0` byte differences between ARC and loose copies). Reader, surface export, and 2D walk grid implemented in `IntelOrca.Biohazard.Mt.Collision` ([biohazard-utils#18](https://github.com/biorand/biohazard-utils/pull/18)).

---

## 1. Where `.sbc` files live

* **Packed (loaded by the engine)**: `nativePC/arc/scene/<room>.arc` → `scene\scr\<room>a` and `scene\scr\<room>e` (`rCollision`, ARC type hash `0x51FC779F`, **317** entries across `220` scene archives: `159` `*a.sbc` + `158` `*e.sbc`).
* **Loose**: `nativePC/scene/scr/*.sbc` (**329** files: `166` `*a.sbc` + `163` `*e.sbc`). All `317` entries present in `arc/scene/*.arc` are **byte-identical** to their loose counterparts. The remaining **12** loose-only files belong to unused/stubbed scenes (`ch12a/e`, `ch16a`, `ch1ea/e`, `pl1ca`, `sh2ba/e`, `tr19a/e`, `tr23a/e`).
* **Two meshes per room**:
  * **`<room>a.sbc`** (**actor movement mesh**, `12..834` faces, `8..595` vertices, `1..5` layers): simplified floor, stair, and wall hull governing player and enemy movement.
  * **`<room>e.sbc`** (**effect/raycast mesh**, `12..1196` faces, `16..1192` vertices, `1..4` layers): higher-detail room shell used for projectiles, line-of-sight, and visual effects.

---

## 2. Binary Layout (`SBC\xff`)

All integers and IEEE-754 floats are **little-endian**. Every shipped file has `objectCount == 1`.

```
[0x00 .. 0xA4)                       Header (0xA4 = 164 bytes: 0x50 file header + 0x54 object-0 header)
[0xA4 .. 0xA4 + 0x80 + bvhSize)      BVH section (two 0x40-byte "BVHC" headers + (objectNodeCount + 1) × 0x70 nodes)
[facesOffset .. verticesOffset)      Faces (faceCount × 32 bytes)
[verticesOffset .. layersOffset)     Vertices (vertexCount × 16 bytes)
[layersOffset .. pairsOffset)        Layers (stageCount × 32 bytes)
[pairsOffset .. EOF)                 Pairs (pairCount × 10 bytes)
```

Exact file length formula (verified on `329 / 329` files):

```
totalSize = 0xA4 + bvhSize + 0x80 + faceCount * 32 + vertexCount * 16 + stageCount * 32 + pairCount * 10
```

### 2.1 Header (`0xA4` bytes)

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `char[4]` | `magic` | `"SBC\xff"` (`0xFF434253` LE) |
| `0x04` | `u32` | `formatVersion` | Always `0x781ACA20` across all 329 files |
| `0x08` | `u32[2]` | `reserved08` | Always `0` |
| `0x10` | `u16` | `objectCount` | Always `1` |
| `0x12` | `u16` | `stageCount` | Layer table entry count (`1..5` in `*a`, `1..4` in `*e`) |
| `0x14` | `u32` | `pairCount` | Pair record count (`6..531` in `*a`, `6..794` in `*e`) |
| `0x18` | `u32` | `faceCount` | Triangle face count (`12..834` in `*a`, `12..1196` in `*e`) |
| `0x1C` | `u32` | `vertexCount` | Vertex count (`8..595` in `*a`, `16..1192` in `*e`) |
| `0x20` | `u32[4]` | `reserved20` | Always `0` |
| `0x30` | `f32[4]` | `boundsMin` | Global AABB min `(minX, minY, minZ, 0)` |
| `0x40` | `f32[4]` | `boundsMax` | Global AABB max `(maxX, maxY, maxZ, 0)` |
| `0x50` | `u32` | `bvhSize` | Equals `(objectNodeCount + 1) * 0x70` across all 329 files |
| `0x54` | `f32[4]` | `objBoundsMin` | Object 0 AABB min `(minX, minY, minZ, 0)` |
| `0x64` | `f32[4]` | `objBoundsMax` | Object 0 AABB max `(maxX, maxY, maxZ, 0)` |
| `0x74` | `u32[3]` | `reserved74` | Always `0` |
| `0x80` | `u32` | `pairStart` | Always `0` |
| `0x84` | `u32` | `objPairCount` | Matches `pairCount` |
| `0x88` | `u32` | `faceStart` | Always `0` |
| `0x8C` | `u32` | `objFaceCount` | Matches `faceCount` |
| `0x90` | `u32` | `vertexStart` | Always `0` |
| `0x94` | `u32` | `objVertexCount` | Matches `vertexCount` |
| `0x98` | `u32` | `sentinel` | Always `0xFFFFFFFF` |
| `0x9C` | `u32[2]` | `reserved9C` | Always `0` |

### 2.2 BVH (`0x80 + bvhSize` bytes at `0xA4`)

The BVH section stores two `"BVHC"` blocks back-to-back, accounting for the `+ 0x80` header offset before the face array:

1. **Object 0 `BVHC`** at `0xA4`: `0x40`-byte `BVHC` header followed by `objectNodeCount * 0x70`-byte 4-way SIMD BVH nodes.
2. **Root `BVHC`** at `0xA4 + 0x40 + objectNodeCount * 0x70`: `0x40`-byte `BVHC` header with `nodeCount == 1`, followed by `1 * 0x70`-byte root node.

Thus `bvhSize == (objectNodeCount + 1) * 0x70` and the total BVH region is `(0x40 + objectNodeCount * 0x70) + (0x40 + 0x70) == 0x80 + bvhSize` bytes (verified `329 / 329` files). `RoomCollision.FromSbc` validates `bvhSize >= 0x70`, `bvhSize % 0x70 == 0`, `objectNodeCount == bvhSize / 0x70 - 1`, and finite (`!NaN && !Infinity`) header bounds, vertices, and face normals, throwing `InvalidDataException` on malformed inputs.

**`BVHC` header (`0x40` bytes)**:

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `char[4]` | `magic` | `"BVHC"` (`0x43485642` LE) |
| `0x04` | `u32` | `version` | Always `0x77B17B24` |
| `0x08` | `u32` | `unk08` | Always `1` |
| `0x0C` | `u32` | `unk0C` | Always `0` |
| `0x10` | `f32[4]` | `boundsMin` | `(minX, minY, minZ, 0)` |
| `0x20` | `f32[4]` | `boundsMax` | `(maxX, maxY, maxZ, 0)` |
| `0x30` | `u32` | `nodeCount` | Number of `0x70`-byte nodes following this header (`1` for Root `BVHC`) |
| `0x34` | `u32[3]` | `reserved34` | Always `0` |

**BVH node (`0x70` = 112 bytes)**:

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `u8[4]` | `childFlags` | Per-child slot mask/flags (e.g. `0xC3`, `0x0F`, `0x50`) |
| `0x04` | `u32[2]` | `childIndices` | Packed `u16` child node/leaf range indices |
| `0x0C` | `u32` | `pad` | Uninitialized compiler padding (`0xCDCDCDCD`) |
| `0x10` | `f32[4][6]` | `soaAabb` | 4-lane SIMD Structure-of-Arrays bounds: `minX[4], minY[4], minZ[4], maxX[4], maxY[4], maxZ[4]` |

### 2.3 Face record (`32` bytes)

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `f32[3]` | `normal` | Unit face normal; agrees with `(v1 - v0) × (v2 - v0)` across all `94,104` shipped faces |
| `0x0C` | `u16` | `v0` | Vertex 0 index (`< vertexCount`) |
| `0x0E` | `u16` | `v1` | Vertex 1 index (`< vertexCount`) |
| `0x10` | `u16` | `v2` | Vertex 2 index (`< vertexCount`) |
| `0x12` | `u16` | `layerIndex` | Index into Layer table (`< stageCount`) |
| `0x14` | `u32` | `reserved14` | Always `0` |
| `0x18` | `u8[3]` | `edgeFlags` | Per-edge attribute (`0`, `1`, `2`, `4` observed across all `94,104` faces) |
| `0x1B` | `u8[5]` | `pad1B` | Always `0` |

### 2.4 Vertex record (`16` bytes)

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `f32[3]` | `position` | World coordinates `(x, y, z)` (`Y` up, ground floor at `Y = 0`) |
| `0x0C` | `u32` | `w` | Always `0` across all `77,262` shipped vertices |

### 2.5 Layer record (`32` bytes)

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `u32` | `mask` | Bitmask `1u << typeId` |
| `0x04` | `u32` | `typeId` | `0..10` |
| `0x08` | `u32[3]` | `reserved08` | Always `0` |
| `0x14` | `u32` | `reserved14` | `0` (`164` files, with `+0x1C == 1`) or `0x01B03C14` (`165` files, with `+0x1C == 0`), constant across all layers within a file |
| `0x18` | `u32` | `reserved18` | Always `0` |
| `0x1C` | `u32` | `reserved1C` | `1` or `0` (inverse of `+0x14` presence) |

### 2.6 Pair record (`10` bytes)

Groups coplanar adjacent triangle pairs into quads or marks standalone triangles (`33,103` quads + `27,898` singles across all 329 files; `layerIndex` always matches the referenced face(s)).

| Offset | Type | Field | Notes |
|---:|---|---|---|
| `0x00` | `u16` | `face0` | First face index (`< faceCount`) |
| `0x02` | `u16` | `face1` | Second face index (`0xFFFF` for standalone triangle) |
| `0x04` | `u8` | `f0EdgeV0` | Local vertex index (`0..2`) of shared edge start on `face0` (`0xFF` if single) |
| `0x05` | `u8` | `f0EdgeV1` | Local vertex index (`0..2`) of shared edge end on `face0` (`0xFF` if single) |
| `0x06` | `u8` | `f0OppV` | Local opposite vertex index (`0..2`) on `face0` (`0xFF` if single) |
| `0x07` | `u8` | `f1OppV` | Local opposite vertex index (`0..2`) on `face1` (`0xFF` if single) |
| `0x08` | `u16` | `layerIndex` | Index into Layer table |

---

## 3. Layer Mask Bits

### 3.1 Actor movement meshes (`*a.sbc`, 166 files)

Face orientation counts use `up` (`normal.y > 0.7`), `down` (`normal.y < -0.7`), and `wall` (`|normal.y| <= 0.7`):

| Mask | `typeId` | Rooms | Up (`ny > 0.7`) | Down (`ny < -0.7`) | Wall | Meaning / Observed Roles |
|---|---:|---:|---:|---:|---:|---|
| `0x001` | `0` | 166 | 2,731 | 1,588 | 13,798 | Primary walkable floors, ceilings/box bottoms, room walls, furniture/obstacle boxes |
| `0x002` | `1` | 45 | 148 | 0 | 0 | **Stairs & ramps** (`normal.y` in `0.7002..0.8742`, e.g. `tr06`, `tr08`, `sh00`, `sh0e`, `ch00`) |
| `0x004` | `2` | 30 | 11 | 19 | 740 | **Enemy / NPC barrier** (blocks enemies across gaps/railing drops/openings where players pass or trigger events; e.g. `tr06`, `tr07`, `tr0c`, `sh0e`, `ch03`) |
| `0x020` | `5` | 2 | 0 | 0 | 16 | `dm00`, `dm09` upper-wall spider barrier |
| `0x040` | `6` | 2 | 0 | 0 | 4 | `dm00`, `dm09` upper-archway spider barrier (`Y = 210..310`) |
| `0x080` | `7` | 30 | 123 | 0 | 88 | Ledges, catwalk steps, and room boundary ledges (`ch03` platform step, `tr0e` `Y = 100` ledge, `sh0e`/`sh13` walls) |
| `0x100` | `8` | 3 | 2 | 0 | 30 | Movable/puzzle obstacle or water-tank barrier (`pl0d`, `pl1b`, `sh09`) |
| `0x200` | `9` | 6 | 0 | 0 | 164 | Special enemy/boss containment barriers (`bt03` Proto Tyrant capsule room, `dm02`/`dm0c`, `sh08`, `sh1c`, `sh27`) |
| `0x400` | `10` | 12 | 74 | 0 | 4 | Wide/partner stair & landing helper surface (`tr06`, `tr08`, `tr0f`, `ch00`, `pl05`, `pl10`, `sh06`) |

### 3.2 Effect / raycast meshes (`*e.sbc`, 163 files)

| Mask | `typeId` | Rooms | Up | Down | Wall |
|---|---:|---:|---:|---:|---:|
| `0x001` | `0` | 163 | 12,065 | 6,772 | 53,772 |
| `0x002` | `1` | 15 | 53 | 2 | 0 |
| `0x004` | `2` | 160 | 1,602 | 20 | 0 |
| `0x008` | `3` | 33 | 26 | 42 | 210 |

---

## 4. Surface Classification & Mesh Conventions

1. **Floors (`normal.y > 0.7`, default `floorMask = 0x1 | 0x2`)**:
   * **Important**: do **not** use `|normal.y| > 0.7` as floor — `1,588` faces in `165 / 166` `*a.sbc` rooms have `normal.y < -0.7`, representing **ceilings** and solid box undersides. Classify `normal.y > 0.7` as upward floor/stairs and `normal.y < -0.7` separately as ceilings.
   * All `148` stair faces (`mask 0x2`) across `45` rooms have `normal.y >= 0.7002`.
2. **Oversized floor quads & outer room box**:
   * Many rooms (e.g. `sh0e`, `tr06`, `ch00`) emit a single large floor quad extending outside the actual walkable room perimeter, and/or an outer bounding cube (`ch00` `Y = -710..1340`). Point-in-floor-triangle alone is insufficient; cell walkability must also verify wall enclosure against `mask 0x1` wall faces.
3. **Solid obstacle boxes**:
   * Furniture/tables/beds/counters are closed `mask 0x1` boxes with outward-pointing normals sitting on the floor (`tr05` bed `0..85`, `sh0e` tables `0..100`). Walls intersecting the player torso height band (`[y + 10, y + 55]`) automatically block cells inside and within `playerRadius` of these obstacles on the underlying floor level.
4. **Stairs (`mask 0x2`)**:
   * Sloped stair triangles span between height levels and often pass through flat floor slabs or encounter mid-stair blockers (e.g. `tr08` has `mask 0x2` stairs `Y = -25..230` with a `mask 0x1` blocker box at `X = 225..380, Y = 120..165` stopping the player halfway up near the `tr0f` interaction zone). Sampling interpolated triangle height `sampleY` at each `(cx, cz)` cell center and checking walls in `[sampleY + 10, sampleY + 55]` accurately models both the stairs and mid-stair barriers.

---

## 5. 2D Walk Grid Specification

Implemented in `RoomCollision.BuildWalkGrid(...)` (`WalkGrid` / `WalkGridLevel`):

* **Cell size**: `25.0` world units (cm).
* **Grid alignment & dimensions**:
  * `originX = floor(minX / cellSize) * cellSize`
  * `originZ = floor(minZ / cellSize) * cellSize`
  * `width = ceil((maxX - originX) / cellSize)`, `depth = ceil((maxZ - originZ) / cellSize)`
  * Largest room in the shipped game: `ch00` (`131 × 176 = 23,056` cells, `2,882` bitmap bytes per level).
  * Safety caps enforced by `BuildWalkGrid`: `MaxWalkGridDimension = 4096` cells per axis and `MaxWalkGridCells = 16,777,216` total cells (`width * depth * levels`), throwing `InvalidDataException` if exceeded.
* **Height levels**:
  * Flat upward triangles (`normal.y > 0.7`, not `mask 0x2`, `maxY - minY <= 25.0`) are sorted by average `Y` ascending and clustered within `heightTolerance = 25.0`. Representative level `Y` is the area-weighted average of the dominant `0.5`-unit `Y` bucket.
  * Sloped/stair triangles (`mask 0x2`) attach to overlapping floor levels so stair cells remain navigable on their connected level(s).
* **Cell walkability test at cell center `(cx, cz)`**:
  1. Sample floor triangles of the level (plus any overlapping stair triangles) containing `(cx, cz)` in XZ; interpolate `sampleY` (preferring stair hits with `sampleY > level.Y` over underlying slabs).
  2. Filter `mask 0x1` wall segments intersecting `[sampleY + 10.0, sampleY + 55.0]`.
  3. Reject if behind the nearest wall (`0.01 < t < 0.99 && signedDist < -1.0`) or closer than `playerRadius` to any segment.
  4. Cast 16 uniform rays around `(cx, cz)` against the filtered wall segments; require strict wall enclosure (`frontHits > backHits && frontHits > 8`) whenever wall segments exist at `sampleY`.
* **Packed bitmap encoding**:
  * Row-major (`bitIndex = z * width + x`), LSB-first per byte (`byte = bitIndex >> 3`, `bit = 1 << (bitIndex & 7)`), length `(width * depth + 7) >> 3` bytes, serialized to Base64 (`WalkableBase64`).

---

## 6. Player Collision Radius (`re0hd.exe`, Jan 28 2025)

### Static inspection (`re0hd.exe`, base `0x400000`, no ASLR)

The shipped `re0hd.exe` `.text` section (`0x00401000..0x00CB088B`) is encrypted with SteamStub Variant 3.1 (see [Executable](Executable.md)); unencrypted `.rdata` metadata identifies the collision and player subsystems:

| Address (`.rdata`) | Symbol / String | Context |
|---|---|---|
| `0x00CD1BF8` / `0x00CD1C18` | `sGameCollision` / `prog\game\collision\sGameCollision.cpp` | Game-layer collision manager |
| `0x00CF5628` | `sCollision` | Core MT Framework collision singleton |
| `0x00CF5634` | `cBVHCollision` | Static BVH mesh query class (`.sbc`) |
| `0x00D209DB` | `rCollision` | `.sbc` resource class |
| `0x00D50E80` / `0x00D50EA8` | `MtGeomCapsule` / `mCapsule.r` | Capsule collision primitive radius field |
| `0x00CCF2D4` / `0x00CCF35C` | `uPlayerBase` / `prog\game\chara\player\uPlayerBase.cpp` | Base player unit |
| `0x00CCF714` / `0x00CCFE84` | `uPlayerBilly` / `uPlayerRebecca` | Playable character units |
| `0x00CC85D0` / `0x00CC85E8` / `0x00CC8600` | `mData.dashCheckLength` / `dashCheckOffsetY` / `dashCheckWallAngle` | Wesker-mode wall check fields |

### Empirical collision bounds across shipped `.sbc` and `.bscn` data

Measuring against all `166` `*a.sbc` meshes and all `428` non-demo `mEntry` door-arrival spawns in `.bscn`:

* **Narrowest navigable stairs** (`mask 0x2`): `75.0` units wide (`tr08`, `tr0f`, `pl18`; half-width `37.5`), followed by `80.0` units (`sh0e`, `pl05`, `pl0c`; half-width `40.0`). On a `25.0`-unit cell grid aligned at multiples of `25`, the closest cell center to the centerline of a `75.0`-unit stair is `32.5`–`37.5` units from the side walls (`tr08` cells at `Z = 62.5` have `32.5` units clearance to `Z = 95`).
* **Door arrival spawns (`mEntry.trans0`)**: `10` entries sit `30.0..34.9` units from `mask 0x1` walls (`tr08:4/5` at `30.0`, `tr03:1` at `32.0`, `sh08:1` at `33.7`, `ch0b:1` at `34.0`), and spawns cluster heavily at `35.0` units (`10` entries at `35.0` exactly: `sh00:8`, `tr09:2`, `tr0f:0`, `pl0f:3`, `ch00:1`).

Because `playerRadius = 35.0` pinches off `75.0`-unit stairs like `tr08` on a `25.0`-unit grid, `RoomCollision.DefaultPlayerRadius` uses a **provisional `30.0` world units** (`171,370` total walkable cells across all `166` rooms vs `162,223` at `35.0`, with all `166` rooms maintaining navigable floor cells). Step 2 (`biorand/re0#94`) will measure the exact in-game `mCapsule.r` / wall standoff distance and lock the final value.

## 7. Enemy spawn clearance (`RoomCollision.MeasureClearance`)

`IntelOrca.Biohazard.Mt.Collision.RoomCollision.MeasureClearance(position, wallMask = 0x5)` in `lib/biohazard-utils` (`src/IntelOrca.Biohazard/Mt/Collision/RoomCollision.cs`, biohazard-utils #18) measures the horizontal room around an enemy spawn on `<room>a.sbc`. `tools/enemies/generate-enemies.cs` stores it as `clearance` (cm) in `src/BioRand.RE0/data/enemies.json`, and the enemy randomizer compares it with `EnemyTypes.WideClearance = 50` (see [Enemy Spawn Format](Enemy-Spawn-Format.md)). Until `biorand/re0#104` the randomizer had its own copy in `src/BioRand.RE0/Randomization/RoomCollision.cs`; that file is gone and callers use the library class (same `FromSceneArc` / `FromSbc` / `MeasureClearance` / `GetSceneArcRelativePath` / mask constants, namespace `IntelOrca.Biohazard.Mt.Collision`).

1. **Wall segments at the spawn height `y`**: faces with `(layerMask & wallMask) != 0`, `|normal.y| <= 0.7`, `ymax >= y + 10` and `ymin <= y + 55`. Each face becomes its longest XZ edge (dropped if shorter than `1` unit) with the unit XZ normal, deduplicated on endpoints rounded to `0.1` and normal rounded to `0.01`.
2. **No segments**: clearance is `150` (the cap).
3. **Outside walkable space**: clearance is `0` if the nearest segment has the point more than `1` unit behind it (projection `0.01 < t < 0.99`), or if, of `24` rays every `15°`, the ones that first hit a wall's back face are at least as many as those that hit a front face.
4. **Largest disk**: the largest wall-free disk (radius capped at `150`) that contains the spawn and whose centre is reachable from the spawn without crossing a segment. Centres are searched on a `5` cm grid within `150` cm, then refined on `1` cm (`±5`) and `0.5` cm (`±2`) grids. The result is rounded to `0.1` cm.

**Verification (`biorand/re0#104`, Jan 28 2025 data)**: the library reader and the old RE0 copy give bit-identical clearances on all `345` `loctbl0100` enemy records, and regenerating `enemies.json` with the library gives a byte-identical file. Clearance is measured at the game's exact float position. `enemies.json` stores `pos` rounded to `0.1`, and measuring at the rounded value can differ: `pl09/29` is `57.5` at `(306, -300, 864.99994)` but `58.0` at `(306, -300, 865)`. It is the only one of the `345` records where the rounded position changes the result. Recompute from the game positions, not from `enemies.json` `pos`.
