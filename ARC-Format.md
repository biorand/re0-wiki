# ARC format (MT Framework, RE0 HD)

Verified against all 2903 `.arc` files of the PC release (Jan 28 2025 Steam build): 2728 under `nativePC/arc` and 175 shader archives under `nativePC/sa`. Together they hold 26622 entries, 8.9 GB compressed and 16.2 GB decompressed. The reader/writer is `IntelOrca.Biohazard.Mt.Arc.ArcFile` in biohazard-utils (`re0` branch). Its round-trip test passes for every file. Rebuilding an archive without changes gives a byte-identical file. Recompressing every entry gives identical decompressed contents.

Little-endian.

```c
struct ArcHeader {            // 0x00
    char   magic[4];          // "ARC\0"
    u16    version;           // 7 (all files)
    u16    fileCount;         // max 175 in RE0
};

struct ArcEntry {             // 0x50 (80) bytes each, starts at 0x08
    char   path[64];          // ASCII, backslash separated, no extension, NUL padded with zeros
    u32    typeHash;          // resource type, see below
    u32    compressedSize;    // size of the zlib stream
    u32    sizeAndFlags;      // low 29 bits: decompressed size, top 3 bits: flags
    u32    offset;            // absolute file offset of the zlib stream
};
```

## Layout

* The header and entry table are followed by zero padding up to **0x8000**. Data starts at 0x8000 in every file. With 175 entries at most, the table ends at 0x36B8 or earlier. A table that ran past 0x8000 would presumably push the data to the next multiple of 0x8000, but no game file does this. Our writer does it that way.
* The data streams are stored **back to back in entry order**, with no alignment or padding between entries. The file ends right after the last stream, with no trailing padding.
* Paths are at most 54 characters in game files. They are all ASCII, and none contain `/` or a duplicate (path, type) pair. Entries are not sorted by path. The writer keeps them in the given order.
* Paths have no extension. The same path often appears with several types, e.g. `model\em\em02\em02` as `.mod` and `.mrl`. Look up entries by (path, type hash).

## Size and flags field

* The decompressed size is the **low 29 bits** (`& 0x1FFFFFFF`), not 24 or 30 bits. Two entries in `game/di/di14/di14.arc` are over 16 MiB, e.g. `0x41555AA0`, which is size 0x01555AA0 plus the flags.
* The flag bits are `& 0xE0000000`. **Every entry has exactly `0x40000000`.** We don't know what the flag means. The writer keeps the flags of existing entries and uses `0x40000000` for new ones.

## Compression

* **Every entry is compressed**, and every stream starts with the zlib header `78 9C`. No game file has an uncompressed (stored) entry. Six entries happen to have `compressedSize == decompressedSize`, but they are zlib streams as well. We don't know yet whether the game accepts uncompressed entries. Don't rely on it.
* Each stream is a full zlib stream (RFC 1950): header, deflate data and an Adler-32 trailer. `compressedSize` covers the whole stream. Our reader checks the Adler-32.
* Stock zlib can't reproduce most of the original compressed bytes. In samples, levels 1–9 with memLevel 8 or 9 matched only a few streams. The original packer must have used other settings or another deflate implementation. That doesn't matter, because the game only needs a valid zlib stream. Our writer keeps the original stream for unchanged entries and recompresses changed ones with .NET's `DeflateStream`. **A repacked arc loads in game**: `arc/room/tr/tr07.arc` (the room a new game starts in) with all 23 entries recompressed by our writer (1,154,289 → 1,162,082 bytes) loads through the [Loader](Loader.md) overlay, and the room renders and plays normally (biorand/re0#16).

## Type hashes

The type hash is the MT Framework DTI hash of the resource class name:

```
typeHash = ~crc32(className) & 0x7FFFFFFF
```

Here `crc32` is the standard zlib/IEEE CRC-32 over the ASCII name. The result equals the CRC-32 register without the final inversion (sometimes called JAMCRC), masked to 31 bits. For example `rTexture` hashes to `0x241F5DEB`. In biohazard-utils this is `MtHash.GetTypeHash`.

All 55 hashes used by the game resolve to class names that appear in `re0hd.exe`. Extensions come from three sources:
- the loose file at the same path under `nativePC`, e.g. `nativePC/scene/bt00.bscn` for `scene\bt00`. This applies to ean, tex, efl, rtex, e2d, tde, bct2, mrl, mod, sdl, msd, lmt, bscn, sbc, evc2 and bes2.
- the extension string that the executable stores next to the class name in its type registration data. This applies to most of the other types.
- for `rChainCol` (`.ccl`) and `rPropParam` (`.prp`), only the data's magic (`CCL\0`, `PRPZ`) and MT Framework naming conventions. Treat these two as less certain.

Unknown hashes can still round-trip. Tools use the 8 hex digits of the hash as the extension, e.g. `.1234ABCD`.

| Type hash | Class | Extension | Entries in game |
|-----------|-------|-----------|----------------:|
| `0x059BC928` | `rArrange` | `.loc2` | 14 |
| `0x405FF76E` | `rBgChangeTable` | `.bct2` | 1 |
| `0x39C52040` | `rCameraList` | `.lcm` | 150 |
| `0x0026E7FF` | `rChainCol` | `.ccl` | 1 |
| `0x535D969F` | `rCnsTinyChain` | `.ctc` | 7 |
| `0x51FC779F` | `rCollision` | `.sbc` | 317 |
| `0x04E9EBE9` | `rCutScrParamPackage` | `.cspp` | 1 |
| `0x01F28535` | `rDoorScene` | `.bds2` | 179 |
| `0x276DE8B7` | `rEffect2D` | `.e2d` | 2 |
| `0x4E397417` | `rEffectAnim` | `.ean` | 903 |
| `0x09D775FC` | `rEffectColorCorrect` | `.efcc` | 57 |
| `0x6D5AE854` | `rEffectList` | `.efl` | 1228 |
| `0x12191BA1` | `rEffectProvider` | `.epv` | 262 |
| `0x02833703` | `rEffectStrip` | `.efs` | 15 |
| `0x2B399B97` | `rEventCollision` | `.evc2` | 530 |
| `0x714EC77C` | `rEventScript` | `.bes2` | 218 |
| `0x22948394` | `rGUI` | `.gui` | 277 |
| `0x2D462600` | `rGUIFont` | `.gfd` | 9 |
| `0x07F768AF` | `rGUIIconInfo` | `.gii` | 1 |
| `0x242BB29A` | `rGUIMessage` | `.gmd` | 1722 |
| `0x5E640ACC` | `rItemAngle` | `.itm` | 1 |
| `0x2282360D` | `rJointEx` | `.jex` | 3 |
| `0x44C8AC26` | `rMapLocate` | `.mloc` | 175 |
| `0x2749C8A8` | `rMaterial` | `.mrl` | 2371 |
| `0x3991981E` | `rMirrorSetData` | `.msd` | 89 |
| `0x58A15856` | `rModel` | `.mod` | 2371 |
| `0x76820D81` | `rMotionList` | `.lmt` | 515 |
| `0x5F84F7C4` | `rMovieOnMemory` | `.wmv` | 344 |
| `0x053C8864` | `rPartsSelector` | `.mps` | 6 |
| `0x0BCF07BD` | `rPlayerCostume` | `.pcos` | 10 |
| `0x0F9F3E69` | `rPlayerMotionTimeTable` | `.pmtt` | 3 |
| `0x272B80EA` | `rPropParam` | `.prp` | 1 |
| `0x7808EA10` | `rRenderTargetTexture` | `.rtex` | 2 |
| `0x25E98D8C` | `rRoomCutListPackage` | `.rclp` | 1 |
| `0x1F9FA62C` | `rRumble` | `.rbl2` | 1 |
| `0x1DC202EA` | `rSceneEffect` | `.stef` | 241 |
| `0x0B2FACE7` | `rSceneInfo` | `.bscn` | 220 |
| `0x4C0DB839` | `rScheduler` | `.sdl` | 802 |
| `0x02358E1A` | `rShaderPackage` | `.spkg` | 175 |
| `0x15D782FB` | `rSoundBank` | `.sbkr` | 300 |
| `0x0ECD7DF4` | `rSoundCurveSet` | `.scsr` | 1 |
| `0x0315E81F` | `rSoundDirectionalSet` | `.sdsr` | 1 |
| `0x1BCC4966` | `rSoundRequest` | `.srqr` | 300 |
| `0x232E228C` | `rSoundReverb` | `.revr` | 1 |
| `0x039D71F2` | `rSoundReverbTable` | `.rvt` | 113 |
| `0x724DF879` | `rSoundSourceMSADPCM` | `.xsew` | 2380 |
| `0x241F5DEB` | `rTexture` | `.tex` | 10289 |
| `0x2D6455B1` | `rTextureDetailEdit` | `.tde` | 1 |
| `0x68E301A1` | `rUpCutElevator` | `.uce2` | 3 |
| `0x531EA143` | `rUpCutObjTable` | `.uct2` | 1 |
| `0x3CBBFD41` | `rUpCutPuzzle` | `.ucp2` | 1 |
| `0x358012E8` | `rVibration` | `.vib` | 1 |
| `0x3C318636` | `rWeaponAttachOffset` | `.wao` | 3 |
| `0x3EE10653` | `rWeskerAttackData` | `.wad` | 1 |
| `0x5F12110E` | `rWeskerParamTable` | `.wpt` | 1 |

Most common: `.tex` (10289), `.xsew` (2380, MS-ADPCM sound, `RIFF` data), `.mrl`/`.mod` (2371 each), `.gmd` (1722), `.efl` (1228).

## Still open

* What the `0x40000000` flag means, and whether other values work.
* Whether the game accepts uncompressed entries, or any stream that doesn't start with `78 9C`.
* Whether the game requires data to start at 0x8000 exactly (our writer always does this for 409 entries or fewer).

See [References](References.md) for other tools (ARCtool, Gibbed.MT, RE_InventoryMod arc reader). The implementation in biohazard-utils was written from the observations above.
