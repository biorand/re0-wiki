# Scene Format (`.bscn` / `rSceneInfo`) and XFS v15

> [!NOTE]
> **Verification status (Jan 28 2025 build, `MasterRelease Jan 28 2025 16:45:59`, base `0x400000`, no ASLR)**: Verified across all **220** loose `nativePC/scene/*.bscn` files, all **220** packed `scene\<code>` entries in `nativePC/arc/scene/*.arc` (0 byte differences), all **159** matching `.mloc` files in `nativePC/arc/map/maploc.arc`, and **1,103** additional shipped XFS v15 files (`.evc2`, `.efcc`, `.epv`, `.msd`, `.tde`, `.bds2`). Reader implemented in `IntelOrca.Biohazard.Mt.Xfs` and `IntelOrca.Biohazard.Mt.Scene` ([biohazard-utils#17](https://github.com/biorand/biohazard-utils/pull/17)).

---

## 1. Where `.bscn` files live

* **Packed (loaded by the engine)**: `nativePC/arc/scene/<room>.arc` → entry `scene\<room>` (`rSceneInfo`, ARC type hash `0x0B2FACE7`).
* **Loose**: `nativePC/scene/<room>.bscn` (**220** files, 3,545–13,456 bytes each). Every loose `.bscn` is **byte-identical** to its packed copy in `nativePC/arc/scene/<room>.arc`:
  * **159** main-game, Leech Hunter / extra-mode, and `bgchange.bct2` variant rooms (`bt*`, `ch*`, `dm*`, `pl*`, `sh*`, `tr*`; note `tr14` in `bgchange.bct2` is a shadow-only stub with no `tr14.arc` or `tr14.bscn`).
  * **61** cutscene-only stages (`dc*`, `dd*`, `dp*`, `ds*`, `dt*`).

---

## 2. MT Framework Binary XFS v15 Container

`.bscn`, `.evc2`, `.bds2`, `.efcc`, `.epv`, `.msd`, `.tde`, and several other RE0 assets use Capcom's little-endian **XFS** (XML Binary Serialization) container, version **15**.

### 2.1 File Layout

```c
struct XfsHeader {              // 0x18 bytes, little-endian
    char magic[4];              // 0x00: "XFS\0" (0x00534658)
    u16  version;               // 0x04: 15
    u16  minorVersion;          // 0x06: 1 (.bscn, .evc2, .tde, ...), 0 (.bds2, .efcc, .msd), 8 (.epv), ...
    u32  objectCount;           // 0x08: number of serialized object instances in body (13..93 in .bscn)
    u32  reserved;              // 0x0C: always 0
    u32  classCount;            // 0x10: number of DTI classes in schema (6..8 in .bscn)
    u32  schemaSize;            // 0x14: byte length of schema section starting at 0x18
};

// Schema section at 0x18 .. (0x18 + schemaSize):
//   u32 classOffsets[classCount];      // offsets relative to 0x18
//   Followed by class descriptors, each at 0x18 + classOffsets[i]:
struct XfsClassDesc {
    u32 typeHash;                       // MtHash.GetTypeHash(className)
    u32 propCountAndFlags;              // low 15 bits (& 0x7FFF): propCount; upper 17 bits: flags (0 in .bscn)
    struct XfsPropDesc props[propCount];
};

struct XfsPropDesc {            // 0x18 (24) bytes each
    u32 nameOffset;             // +0x00: NUL-terminated ASCII name, relative to 0x18
    u8  type;                   // +0x04: XfsPropertyType
    u8  attributes;             // +0x05: reflection flags (0x00, 0x20, 0x91, 0xA0 observed in .bscn)
    u16 elementSize;            // +0x06: fixed wire size per element (4 for Class/ClassRef/String/Custom)
    u32 unused[4];              // +0x08..0x17: always 0 in RE0 assets
};
```

### 2.2 Object Tree Wire Encoding (starts at `0x18 + schemaSize`)

* **Non-null object**:
  * `0x00` `u16 classWord`: `(classIndex << 1) | 1` (low bit `1` marks a live instance).
  * `0x02` `u16 objectId`: sequential 0-based instance ID.
  * `0x04` `u32 objSize`: byte size of object starting **from this `objSize` field** (so total object span on disk is `4 + objSize`, and body starts at `+0x08`).
  * `0x08 ..` properties serialized sequentially in the exact order declared by `classes[classIndex].props`.
* **Null `ClassRef` (`0x02`) element**: `u16 0x0000, u16 0x0000` (4 bytes total, no `objSize` field). `0` null objects appear in the shipped `.bscn`, `.evc2`, `.bds2`, `.efcc`, `.epv`, `.msd`, and `.tde` corpora.
* **Property payload**: each property starts with `u32 count`, followed by `count` elements:
  * `Class` (`0x01`): `count` inline non-null objects.
  * `ClassRef` (`0x02`): `count` objects (or 4-byte null refs).
  * `String` (`0x0E`): `count` NUL-terminated ASCII strings (despite schema `elementSize == 4`).
  * `Custom` (`0x80`): `count` variable-length entries; in `.epv` every entry begins with tag byte `0x02` followed by two NUL-terminated ASCII strings (`typeName`, `resourcePath`).
  * All other types: `count * elementSize` contiguous little-endian bytes.

### 2.3 XFS Property Types Observed in RE0 HD

| Code | Name (`XfsPropertyType`) | Wire Element Size | Notes / Observed Properties |
|------|--------------------------|------------------:|-----------------------------|
| `0x01` | `Class` | `4` (inline) | `mCameraList`, `mEntry`, `mShadowList`, `mSeTable`, `mEffectInfo`, ... |
| `0x02` | `ClassRef` | `4` (ref/null) | `MtArray.mpArray` |
| `0x03` | `Bool` | `1` | `fov_flag`, `mAutoDelete`, `mIsEnable` |
| `0x05` | `S16` | `2` | `wpt` `motionDataTable[i].motion/.weapon` |
| `0x06` | `S32` | `4` | `mQuality`, `mSeGroup`, `mapNo`, `roomNo`, `se`, `flag`, `se_table` |
| `0x09` | `U16` | `2` | `SceneAnimSeqXml.data`, `sceneAnim[i].lno`, `sceneAnim[i].no`, `.rvt` `mIdx` |
| `0x0A` | `U32` | `4` | `dsize`, `fog.type`, `scroll.flag`, `no`, `seq_no` |
| `0x0C` | `F32` | `4` | `dist`, `near`, `far`, `dnear`, `dfar`, `fog.near/far`, `length`, `zoom`, `ObjectNear` |
| `0x0E` | `String` | `4` (NUL-term) | `.tde` `mPath` |
| `0x0F` | `Color` | `4` | `.efcc`/`.epv`/`.bds2` `mColor`, `mFogColor` |
| `0x10` | `Point` | `8` (`s32 x, y`) | `SceneCameraXml.bg[0..1].offset` |
| `0x14` | `Vector3Padded` | `16` (`f32 x,y,z,pad`) | `.epv` `mAngle`, `mScale`, `mOffset` |
| `0x15` | `Vector4` | `16` (`f32 x,y,z,w`) | `.bds2` `mPos`, `mDir` |
| `0x23` | `Float3` | `12` (`f32 x, y, z`) | `trans0..2`, `rot0..2`, `trans`, `rot`, `at`, `point`, `fog.color`, `bg.color` |
| `0x32` | `EventCollisionTriangle` | `48` (3 × vec4) | `.evc2` `data` |
| `0x80` | `Custom` | variable | `.epv` `mpEffectList`, `mpE2D` (tag `0x02`: `typeName\0path\0`) |

### 2.4 All 12 XFS Resource Types in RE0 HD

| ARC Type Hash | Class | Extension | Version | Count |
|---------------|-------|-----------|---------|------:|
| `0x01F28535` | `rDoorScene` | `.bds2` | 15.0 | 179 |
| `0x039D71F2` | `rSoundReverbTable` | `.rvt` | 15.1 | 113 |
| `0x09D775FC` | `rEffectColorCorrect` | `.efcc` | 15.0 | 57 |
| `0x0B2FACE7` | `rSceneInfo` | `.bscn` | 15.1 | 220 |
| `0x0F9F3E69` | `rPlayerMotionTimeTable` | `.pmtt` | 15.356 | 3 |
| `0x12191BA1` | `rEffectProvider` | `.epv` | 15.8 | 262 |
| `0x2282360D` | `rJointEx` | `.jex` | 15.1 | 3 |
| `0x2B399B97` | `rEventCollision` | `.evc2` | 15.1 | 530 (+20 loose) |
| `0x2D6455B1` | `rTextureDetailEdit` | `.tde` | 15.1 | 1 |
| `0x3991981E` | `rMirrorSetData` | `.msd` | 15.0 | 89 |
| `0x3EE10653` | `rWeskerAttackData` | `.wad` | 15.896 | 1 |
| `0x5F12110E` | `rWeskerParamTable` | `.wpt` | 15.304 | 1 |

---

## 3. `.bscn` (`rSceneInfo`) Classes

All 9 class hashes observed across the 220 `.bscn` files resolve directly to DTI class names in `re0hd.exe`:

| Type Hash | Class Name | Role |
|-----------|------------|------|
| `0x0B2FACE7` | `rSceneInfo` | Root scene object |
| `0x71134D41` | `MtArray` | Generic array wrapper (`mAutoDelete`, `mpArray`) |
| `0x42890DA7` | `EntryPointXml` | Spawn / door arrival points (`mEntry`) |
| `0x7CFCFF8F` | `SceneCameraXml` | Camera cuts (`mCameraList`, `mUpcutCameraList`) |
| `0x2E8D4474` | `SceneShadowXml` | Per-camera shadow projection (`mShadowList`) |
| `0x4EDFC3C1` | `PassPointXml` | Waypoints (`mEnemyPassPoint`, `mSubPassPoint`) |
| `0x2B99EF20` | `NeckPointXml` | Look-at points (`mNeckPoint`, 3 total in game) |
| `0x47F1A0F9` | `SeTableXml` | 64-entry sound effect table (`mSeTable`) |
| `0x0AE79691` | `SceneAnimSeqXml` | Scene animation sequence (`mSceneAnimSeq`) |

> [!IMPORTANT]
> **There is no `mCutTbl` and there are no camera switch volumes in `.bscn`.** Camera cuts live in `rSceneInfo.mCameraList` (plus `mUpcutCameraList` for close-up inspection cuts). Camera cut switching is driven by `.evc2` polygons (`*c.evc2` / `.bes2` condition `35`, see [Room Script Format](Room-Script-Format.md) § 5 and § 7).

---

### 3.1 `rSceneInfo` (`0x0B2FACE7`) Root Properties

Every `.bscn` declares all 15 root properties in fixed order:

| # | Property | Type | Count | Element / Contents | Range / Notes across 220 `.bscn` files |
|---|----------|------|------:|--------------------|----------------------------------------|
| 0 | `mQuality` | `S32` (`0x06`, attr `0x91`) | 1 | `s32` | Always `2` |
| 1 | `mTrans` | `Float3` (`0x23`) | 1 | `vec3` | Room world/stage translation offset (e.g. `tr05 = (2690, 0, -0)`, `tr07 = (4690, 0, -0)`) |
| 2 | `mCameraList` | `Class` (`0x01`) | 1 | `MtArray` → `SceneCameraXml[]` | `1..19` cuts (`1,338` total) |
| 3 | `mShadowList` | `Class` (`0x01`) | 1 | `MtArray` → `SceneShadowXml[]` | Always equals `mCameraList` count (`1..19`, `1,338` total) |
| 4 | `mEntry` | `Class` (`0x01`) | 1 | `MtArray` → `EntryPointXml[]` | `1..10` entries (`517` total; max `10` in `sh00`; exe asserts `< 16`) |
| 5 | `mEnemyPassPoint` | `Class` (`0x01`) | 1 | `MtArray` → `PassPointXml[]` | `0..12` points (`524` total) |
| 6 | `mSubPassPoint` | `Class` (`0x01`) | 1 | `MtArray` → `PassPointXml[]` | `0..21` points (`872` total) |
| 7 | `mNeckPoint` | `Class` (`0x01`) | 1 | `MtArray` → `NeckPointXml[]` | `0..1` points (`3` total: `ch02`, `ch03`, `ch0d`) |
| 8 | `mSeGroup` | `S32` (`0x06`) | 1 | `s32` | Sound bank/group index (`0` or stage SE id; 108 distinct values) |
| 9 | `mSeTable` | `Class` (`0x01`) | 1 | `SeTableXml` | Always 1 `SeTableXml` containing 64 `s32` entries |
| 10 | `mSceneAnimSeq` | `Class` (`0x01`) | 1 | `MtArray` → `SceneAnimSeqXml[]` | `0..8` sequences (`409` total) |
| 11 | `mUpcutCameraList` | `Class` (`0x01`) | 1 | `MtArray` → `SceneCameraXml[]` | `0..6` close-up cameras (`118` total) |
| 12 | `mSceneChorus` | `S32` (`0x06`) | 1 | `s32` | Always `0` |
| 13 | `mOtherArea` | `S32` (`0x06`) | 1 | `s32` | `-1` or adjacent/shared area room id (13 distinct values) |
| 14 | `mEventAnim` | `S32` (`0x06`) | 1 | `s32` | `-1..5` |

---

### 3.2 `EntryPointXml` (`0x42890DA7`) — `mEntry`

Each `EntryPointXml` contains **six `Float3` (`12`-byte `vec3`) properties** and nothing else — there are no character ID, partner-mode, or flag fields stored in `.bscn` itself:

| # | Property | Type | Meaning |
|---|----------|------|---------|
| 0 | `trans0` | `Float3` | Primary / entering character spawn position `(X, Y, Z)` in room world units |
| 1 | `rot0` | `Float3` | Primary Euler rotation `(X, Y, Z)` in radians (`X` and `Z` are always `0`; heading `= -rot0.y`) |
| 2 | `trans1` | `Float3` | Alternate / side offset when another character occupies slot 0/2 |
| 3 | `rot1` | `Float3` | Alternate Euler rotation in radians (`X` and `Z` are always `0`) |
| 4 | `trans2` | `Float3` | Following partner position `(X, Y, Z)` |
| 5 | `rot2` | `Float3` | Following partner Euler rotation in radians (`X` and `Z` are always `0`) |

#### Demo-only and unset-slot sentinel `(0, 0, -0.0)`

Unset placement slots in `.bscn` are encoded with exact IEEE-754 bits `(0x00000000, 0x00000000, 0x80000000)`, i.e. `(+0.0f, +0.0f, -0.0f)`. Across all **517** entries in the 220 `.bscn` files, **no** entry has `(+0.0f, +0.0f, +0.0f)` — every zero-position slot uses negative zero in `Z`:

| `(trans0, trans1, trans2)` state | Count | Real door targets? | Examples & Meaning |
|----------------------------------|------:|--------------------|--------------------|
| All 3 set | **393** | **All 387** real door targets | Normal gameplay room entries (plus 6 special entries such as `bt02:4`, `ch0d:1`, `dm02:2`, `sh07:2`, `tr0e:2`) |
| `(-0)` in all 3 (`trans0`, `trans1`, `trans2`) | **65** | 0 | All 61 cutscene-only stages (`dc*`–`dt*`) plus 4 demo/unused entries (`pl18:2`, `sh1d:4`, `sh20:4`, `tr0f:3`) |
| `(-0)` in `trans0` and `trans1` (`trans2` set) | **24** | 0 | Partner/demo-only spawn points (`tr02:5`, `tr06:3`, `tr07:2`, `tr0f:4`, `bt02:5..6`, `ch01:2`, `ch03:3..4`, ...) |
| `(-0)` in `trans2` only (`trans0` and `trans1` set) | **21** | 0 | Solo / split / demo entries without a partner offset (`sh00:9`, `sh0e:3`, `tr00:1..2`, `tr08:4..5`, `tr0a:1`, `pl18:1,4`, ...) |
| `(-0)` in `trans1` and `trans2` (`trans0` set) | **14** | 0 | Single-character script/event entries (`ch01:3`, `ch03:5`, `sh07:3`, `tr0b:3`, ...) |

*(Checking `HasPrimaryPosition && HasAlternatePosition && HasPartnerPosition` cleanly separates all 393 full entries from all 124 demo-only / special entries while still distinguishing `sh00:9` from `tr02:5`.)*

---

### 3.3 `SceneCameraXml` (`0x7CFCFF8F`) — `mCameraList` and `mUpcutCameraList`

Each `SceneCameraXml` declares **42** properties:

| Group | Properties | Type | Notes |
|-------|------------|------|-------|
| Pose | `trans`, `rot` | `Float3` (`vec3`) | Camera position `(X, Y, Z)` and Euler angles in radians (`rot` is not wrapped to `[-π, π]`; values up to `±152.95` appear) |
| Projection | `fov_flag`, `dist`, `near`, `far` | `Bool`, `F32` × 3 | `fov_flag` (`0`/`1`); `dist` (FOV / focal parameter, e.g. `2.16..2.72`, `24.0` on dummy `tr07:3`); clip `near` (`0.01..55.3`), `far` (`498.5..29087`) |
| Depth / DOF | `dnear`, `dfar`, `dsize` | `F32` × 2, `U32` | Depth-of-field near/far/size (`dsize` `0..5`) |
| Map / Room | `mapNo`, `roomNo` | `S32` × 2 | `mapNo` (`-1..11`) matches `.mloc` `floorId[i]` in **159 / 159** rooms (`-1` == `0xFF` in `.mloc`); `roomNo` is `0` or `-1` |
| Fog | `fog.type`, `fog.color`, `fog.near`, `fog.far`, `fog.range` | `U32`, `Float3`, `F32` × 2, `S32` | `fog.type` (`0,1,2,3,5`); `fog.range` always `0` |
| Background | `bg.color`, `bg[0].offset`, `bg[1].offset` | `Float3`, `Point` (`s32[2]`) × 2 | Note `bg[*].offset` is signed `Point` (`-10..+2`), not float |
| Scene Anim | `sceneAnim[0..7].lno`, `sceneAnim[0..7].no` | `U16` × 16 | 8 pairs of `(listNo, no)` referencing room/scene animations |
| Mirror | `mirror.pos`, `mirror.dir` | `Float3` × 2 | Mirror plane / direction |
| Scroll | `scroll.flag`, `scroll.speed`, `scroll.max_speed` | `U32`, `F32` × 2 | Background panning (`126` cameras have `scroll.flag == 1`) |
| Misc | `se`, `ObjectNear` | `S32`, `F32` | Sound effect id (`0..3802491`); `ObjectNear` (`0.0..14.9`) |

**Shipped quirks**:
* Dummy/placeholder cameras exist at the end of some lists, e.g. `tr07` camera `3`: `trans=(100, 100, -100), dist=24.0`.
* `sh06.bscn` `mUpcutCameraList[1]` contains uninitialized MSVC debug-heap fill (`0xCDCDCDCD` across `trans`, `rot`, `dsize=36940632`, `mapNo=16`, `roomNo=27207192`). Readers must not reject out-of-range numeric values inside `SceneCameraXml`.

---

### 3.4 Remaining Helper Classes

* **`SceneShadowXml` (`0x2E8D4474`)**: `at` (`Float3`), `rot` (`Float3`), `length` (`F32`), `zoom` (`F32`). Always 1-to-1 in length with `mCameraList`.
* **`PassPointXml` (`0x4EDFC3C1`)**: `point` (`Float3`). Used for `mEnemyPassPoint` (`524` points) and `mSubPassPoint` (`872` points).
* **`NeckPointXml` (`0x2B99EF20`)**: `trans` (`Float3`), `no` (`U32`), `flag` (`S32`). Only 3 instances across the game (`ch02`, `ch03`, `ch0d`, all with `no = 0xFFFFFFFF, flag = 0`).
* **`SeTableXml` (`0x47F1A0F9`)**: `se_table` (`S32[64]`, attr `0x20`).
* **`SceneAnimSeqXml` (`0x0AE79691`)**: `seq_no` (`U32`), `data` (`U16[]`, attr `0xA0`; signed `s16` values such as `-1`, `-2`, `-5`, `-8` appear in sequence payloads).

---

## 4. Still Open / Pending In-Game Verification

* **Camera Euler convention**: exact rotation order, handedness, and relationship between `SceneCameraXml.rot`, `fov_flag`/`dist`, and world eye/target vectors (to be settled in Step 2 / [#94](https://github.com/biorand/re0/issues/94)).
* **Exact semantics** of `SceneCameraXml.dnear` / `dfar` / `dsize`, `ObjectNear`, `roomNo`, `se`, `mirror.pos` / `mirror.dir`, `bg[0..1].offset`, `SceneShadowXml` projection math, `NeckPointXml`, `SeTableXml` indices, `SceneAnimSeqXml.data` bytecode/keyframes, `mSceneChorus`, `mOtherArea`, and `mEventAnim`.
* **`bt02` variant entry truncation**: `bt02` has `7` entries (`0..6`), while its `bgchange` variants have fewer (`bt06`: `2`, `bt07`: `3`, `bt08`: `4`); see [Door Target Patching](Door-Target-Patching.md) § 5.

---

## 5. Library API (`biohazard-utils`)

Implemented in `IntelOrca.Biohazard.Mt.Xfs` and `IntelOrca.Biohazard.Mt.Scene` ([biohazard-utils#17](https://github.com/biorand/biohazard-utils/pull/17)):
* `XfsFile`: reads any RE0 XFS v15 file, exposes `Version`, `MinorVersion`, `ObjectCount`, `Classes`, and `Root` (`XfsObject` / `XfsPropertyValue` with strict bounds and overflow checks).
* `SceneFile`: parses `rSceneInfo` (`.bscn`) files and exposes typed `Entries` (`SceneEntry` with `Trans0..2`, `Rot0..2`, `HeadingRadians`, `HeadingDegrees`, `HasPrimaryPosition`, `HasAlternatePosition`, `HasPartnerPosition`, `IsDemoOnly`), `Cameras`, `UpcutCameras`, `Shadows`, `EnemyPassPoints`, `SubPassPoints`, `NeckPoints`, `SeTable`, and `SceneAnimSequences`.
