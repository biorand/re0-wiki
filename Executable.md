# re0hd.exe

| | |
|-|-|
| Build string | `MasterRelease Jan 28 2025 16:45:59` (PDB path `MasterReleaseWin32\re0hd.pdb`, PDB not shipped) |
| Arch | x86 (32-bit, machine `0x14c`), image base `0x400000`, no ASLR |
| Size | 10,468,384 bytes |
| DRM | SteamStub (`.bind` section). `.text` is decrypted at runtime: unpack with Steamless or dump from the running process before static analysis |
| Graphics | Direct3D 9 (`d3d9.dll`, `d3dx9_43.dll`) |
| Imports | advapi32, avifil32, d3d9, d3dx9_43, **dinput8**, gdi32, gdiplus, imm32, iphlpapi, kernel32, msvfw32, ole32, oleaut32, psapi, shell32, steam_api, user32, winmm, wmvcore, ws2_32, xinput1_3 |
| Not imported | `ddraw.dll` (a ddraw proxy would never load) |
| Steam app id | 339340 |

There is an older build ("Aug 28 2018"). Addresses differ between builds. We only support Jan 28 2025.

## Unpacking (SteamStub removal)

The shipped exe is wrapped in **SteamStub Variant 3.1 (x86)**. [Steamless](https://github.com/atom0s/Steamless) removes it statically (no need to run the game).

| File | SHA-256 |
|------|---------|
| `re0hd.exe` (Steam, packed, 10,468,384 bytes) | `67418c3a307b49e9bde8123df4cad1fa910f3a29adc3e4c0ba64eb96524bc14b` |
| `re0hd.exe.unpacked.exe` (Steamless output, 10,282,064 bytes) | `6cbc98ebf988033ef7274c86b2d07f3887f7fceb444c8f2b051ca8b412c5a1cd` |

If your packed hash differs you have a different build: stop and check the build string.

The unpacked hash can differ between Steamless runs: unpacking the same packed exe with Steamless 3.1.0.5 on Windows on 2026-12-11 gave `59c3ea8cdb2b7cbcb191afc8ca5ce767be188ca2ec876c3514b4c45b82964d3b`. Check the packed hash, not the unpacked one.

Work on a **copy** of the exe, never inside the game folder. Never commit or upload the unpacked exe.

**Windows**: `Steamless.CLI.exe re0hd.exe` → writes `re0hd.exe.unpacked.exe` next to it.

**Linux** (tested with wine 11.20, wine-mono 11.3.0, Steamless v3.1.0.5):
1. Download `Steamless.v3.1.0.5.-.by.atom0s.zip` from the Steamless GitHub releases and unzip it.
2. Use a dedicated prefix with wine-mono (put `wine-mono-<ver>-x86.msi` in `~/.cache/wine/` first so `wineboot` installs it without a dialog; the version wine wants is in the "Wine Mono" wiki page or `strings` of `appwiz.cpl`):
   `WINEPREFIX=<prefix> wineboot -u`
3. Under wine-mono the CLI fails with `Could not load file or assembly 'Steamless.API'`. Copy `Plugins/Steamless.API.dll` and `Plugins/SharpDisasm.dll` next to `Steamless.CLI.exe`.
4. From the Steamless folder: `WINEPREFIX=<prefix> wine Steamless.CLI.exe 'Z:\<path to copy>\re0hd.exe'`
5. Expected log: `File is packed with SteamStub Variant 3.1!` … `.text section is encrypted` … `Successfully unpacked file!`

Result: sections `.text` (0x401000, 0x8AF88B bytes, decrypted), `.rdata` (0xCB1000), `.data` (0xD6A000), `.rsrc`; `.bind` removed. Entry point `0xC48248`.

## Ghidra project

Tested with Ghidra 12.2 (`ghidra_12.2_PUBLIC_20261016.zip` from the NationalSecurityAgency/ghidra GitHub releases) and Temurin JDK 25 (Ghidra 12.2 requires JDK 25). No admin rights needed: unzip both anywhere in your home folder. If `java` on `PATH` is the wrong version, set `JAVA_HOME_OVERRIDE=<jdk dir>` in `support/launch.properties`.

Headless import + auto-analysis of the **unpacked** exe (auto-analysis about 4 minutes on 8 cores, 4 GB heap):

```
GHIDRA_MAXMEM=4G <ghidra>/support/analyzeHeadless <project dir> re0 \
  -import re0hd.exe.unpacked.exe -processor x86:LE:32:default -cspec windows \
  -scriptPath <scripts dir> -postScript ImportLabels.java labels.txt \
  -analysisTimeoutPerFile 7200
```

Later runs on the existing project: `analyzeHeadless <project dir> re0 -process re0hd.exe.unpacked.exe -noanalysis -scriptPath <scripts dir> -postScript <Script>.java <args>`. Decompiling one function this way takes a few seconds.

`labels.txt` is one label per line: `<hex address> <name> [comment]`; prefix the name with `fn:` to create/rename a function. Labels imported so far: the Known addresses table, the File I/O functions below, and all 1,449 MT Framework type descriptors (`DTI_<class>`, see below).

<details><summary>ImportLabels.java</summary>

```java
// Import labels from a text file: "<hex address> <name> [comment...]"
// @category BioRand
import ghidra.app.script.GhidraScript;
import ghidra.program.model.address.Address;
import ghidra.program.model.listing.*;
import ghidra.program.model.symbol.*;
import java.nio.file.*;
import java.util.*;

public class ImportLabels extends GhidraScript {
    @Override
    public void run() throws Exception {
        String[] args = getScriptArgs();
        List<String> lines = Files.readAllLines(Paths.get(args[0]));
        SymbolTable st = currentProgram.getSymbolTable();
        for (String line : lines) {
            line = line.trim();
            if (line.isEmpty() || line.startsWith("#")) continue;
            String[] p = line.split("\\s+", 3);
            Address a = toAddr(Long.parseLong(p[0].replace("0x", ""), 16));
            String name = p[1];
            boolean isFunc = name.startsWith("fn:");
            if (isFunc) name = name.substring(3);
            if (isFunc) {
                disassemble(a);
                Function f = getFunctionAt(a);
                if (f == null) f = createFunction(a, name);
                if (f != null) f.setName(name, SourceType.USER_DEFINED);
                else println("could not create function at " + a);
            } else {
                Symbol s = st.createLabel(a, name, SourceType.USER_DEFINED);
                s.setPrimary();
            }
            if (p.length > 2) setPlateComment(a, p[2]);
            println("label " + a + " " + name);
        }
    }
}
```
</details>

**Class names.** MSVC RTTI is stripped, but MT Framework registers every class with an `MtDTI` object: `MtDTI::MtDTI(this=DTI, const char *name, MtDTI *parent, uint size, ...)` at `0x67D860`, called from static initialisers as `push size; push parent; push name; mov ecx, DTI; call 0x67D860; mov [DTI], dti_vtable`. Scanning for that pattern gives class name → DTI address (1,449 classes, 184 resource classes `r*`). The DTI vtable slot `+0x4` is `newInstance`, which reveals the class vtable. `MtDTI::find(typeHash)` is `0x67D950`.

The unpacked exe and the Ghidra project are shared privately. Do not commit them.

## Original source tree

The exe still holds the paths of some of its source files: `__FILE__` strings from asserts, the PDB path, and the paths of a few headers whose inline functions assert. They are in `.rdata`, so the packed exe shows them too (`strings`). All of them (Jan 28 2025): 55 `.cpp` files, 3 `.inl`, 10 headers and the PDB.

```
D:\BH0_PC_KANTAIJI\                 BH0 = Biohazard 0, PC; KANTAIJI (簡体字) = Simplified Chinese
  Game\
    buildout\MasterReleaseWin32\re0hd.pdb      configuration MasterRelease, platform Win32 (PDB not shipped)
    lib\tsl\                        header-only templates: array.h optional.h scoped_array.h scoped_ptr.h
                                     unique_ptr.h tiny_timer.h
    prog\game\
      archive\          sArchiveManager
      camera\           sGameCamera
      chara\            cCharaResource  sGameChara  uCharaBase
        anim\           cAnimControl
        enemy\          sEnemy  uEnemyBase  uEnemy10  uEnemy10Sub  uEnemy2a  uEnemy2b  uEnemy2c
                        uEnemy34  uEnemy3a  uEnemy3bRebecca  uEnemy40
        item\           uSubItem
        player\         sPlayer  uPlayerBase  uPlayerDemo  pl_damage.inl
          think\        cPlayerThink  cPlayerSubThink  cPlayerThinkDamage.inl  cPlayerThinkWeapon.inl
        weapon\         sWeapon
      collision\        sEventCollision  sGameCollision
      demo\             uEventDemoScheduler
      door\             sDoorLoad
      effect\           sGameEffect
      event\            cEventCmd
      excel_tool_table\ rExcelToolTable
      game_id\          chartype.h  scenedef.h
      game_systems\     sInGameSystem  sResidentSystem
      gui\              sGameGUI
        file\           uGUIFile
        save\           uGUISave
        sub\            sSubMenu  uGUISubMenu
      item\             rItemAngle
      movie\            cEventMoviePlayer  sEventMovie
      pad\              cPlayerPad  sGamePad
      resource\         sGameResource
      room\             sRoomControl  cRoomScheduler
        cut\            rRoomCutList
        phase\          cRoomPhaseManager
      scene\            sSceneInfo
      scheduler\        uCharaCreator
      scr\              rCutScrParam
      sound\            SoundData
      unit\             uAttachModel  uGameModel
      upcut\            sUpCut
      utility\          ResourcePtr.h  cScopedResource.h
```

Names without an extension are `.cpp` files. What it shows:

* One class per file, named after the class, in a lower-case folder per game module. A class we only know by its `MtDTI` name can be given a file with confidence, and a folder by guess.
* The GameCube code shows through: enemies are named by their hex enemy ids (`uEnemy10`, `uEnemy2a`, `uEnemy3bRebecca`, like the old `emXX` files), and `pl_damage.inl` keeps a C-style name. Big classes (the player) are split into `.inl` files included by one `.cpp`.
* `prog\game\` suggests other folders under `prog\` (the application, the platform); the exe doesn't name them.
* MT Framework isn't under `Game\`, and none of its paths are left. Its class names are (`MtDTI`, above): the `nDraw::`, `nNetwork::`, `nPhysics::`, `nCollision::`, `nZone::` and `nGUI::` namespaces show it's MT Framework 2.x.
* The game code uses a `game` namespace: one class name is `game::rPrefetchListPS3::cPrefetchData`, which also shows the code is shared with the PS3 HD version.

The [Loader Code Layout](Loader-Code-Layout.md) follows this tree.

## File I/O (Jan 28 2025)

Engine is MT Framework. All game data goes through the resource manager `sResource` (singleton) and a thin file wrapper, **`MtFile`** (its `MtDTI` name; we called it `cFile` before #178, and older pages still do). Other names below are ours (MT Framework conventions); addresses are verified by decompiling the unpacked exe.

### Summary for the loader hook

* **ANSI only.** The game's only `CreateFileA` call is in `MtFile::open` (`0x67ED7D`). `CreateFileW` is only used by the C runtime (`__createFile`, console), never for game data.
* **Absolute paths.** Resource paths become `<cwd>\nativePC\<path>.<ext>`, e.g. `C:\...\Resident Evil 0\nativePC\arc\room\ch\ch02.arc`. `<cwd>` is the current directory when `sResource` is constructed (the game then calls `SetCurrentDirectoryA` on it).
* **Extension is appended by the engine**, from the resource class (`cResource::getExtension`, vtable `+0x18`; for `rArchive` it is `"arc"`). Game code passes paths without extension, e.g. `arc\room\%s\%s%02x`.
* **Lookup order: loaded resources first, then the loose file.** `sResource::create` looks the resource up by (CRC32 of the normalised path, class hash). If a resource with that path and type is already registered (for example, it was an entry of an `.arc` that is already loaded), that one is returned and no file is opened. Only when it is not registered does the engine open `nativePC\<path>.<ext>`. There is no "loose file overrides arc entry" check. The first registration of a path wins.
* **Arcs themselves are loose files** under `nativePC\arc\...`, loaded as resources of class `rArchive` through the same path. Entries inside an arc are registered by their internal path (no extension) and class hash.
* Practical redirect options:
  1. Hook `CreateFileA` (IAT `0xCB1170`) and rewrite paths under `...\nativePC\` to an overlay folder when the overlay file exists. Catches arcs and loose files. Simplest, works on any copy of the exe.
  2. Serve files through `MtFile`'s own file system hook (a table of callbacks, null in this build): what the loader does for zip mods since #178. See [MtFile file system hook](#mtfile-file-system-hook-jan-28-2025-178) below.
  3. Use the engine's own path callback: after `sResource` builds a path, it calls `*(sResource+0xC044)` with `(char *path, void *ctx = *(sResource+0xC048))` (cdecl), if non-null. The callback can rewrite `path` in place (buffers are at least 260 bytes). `sResource*` is at `0xE2D740`. No code patching needed: just write the two fields once `sResource` exists.

### Functions

| Address | Name (ours) | Signature | Notes |
|---------|-------------|-----------|-------|
| `0x67DDC0` | `MtFile::MtFile` | `MtFile* __thiscall(MtFile*, const char *path, int mode)` | Opens immediately if `path != NULL` |
| `0x67EB90` | `MtFile::open` | `bool __thiscall(MtFile*, const char *path, int mode)` | Only game `CreateFileA` call (`0x67ED7D`). Modes: `0x11` read, `0x12` read overlapped, `0x13` write/CREATE_ALWAYS, `0x14` write/OPEN_ALWAYS, `0x15`/`0x16` read+write. Logs `Failed open file. %s %d` on failure. First asks an optional file system hook (`*0xDD4718`, filled only by the unused `sDLC` ctor at `0xC05D20`); if it claims the path, no `CreateFileA`. See [below](#mtfile-file-system-hook-jan-28-2025-178) |
| `0x67DF00` | `MtFile::normalizePath` | `char* __thiscall(char buf[0x104], const char *path)` | Copies path; returns empty string if it contains `\\` or `//` after an optional leading `\\` |
| `0x67E920` | `MtFile::exists` | `bool __cdecl(const char *path)` | `GetFileAttributesA` |
| `0x67F700` | `MtFile::setCurrentDirectory` | `void __cdecl(const char *)` | `SetCurrentDirectoryA` |
| `0x74C7D0` | `sResource::sResource` | ctor | Sets `+0x4024` root = `GetCurrentDirectoryA()`, `+0x4028` = `<root>\resource`, `+0x402C` = `<root>\nativePC`; stores `this` at `0xE2D740`; starts loader threads |
| `0x74EAF0` | `sResource::getResourcePath` | `void __thiscall(sResource*, char *out, cResource *res)` | `sprintf(out, "%s\\%s.%s", root, res->path, res->getExtension())`. Root is `+0x402C` (nativePC) when `res+0x4C` bit 4 (`0x10`) is set, else `+0x4028`. `rArchive` sets that bit. Then calls the `+0xC044` callback |
| `0x74EA40` | `sResource::getResourcePath` (by DTI) | `void __thiscall(sResource*, char *out, MtDTI *type, const char *path)` | Same format, for a class + path |
| `0x74D5E0` | `sResource::create` (vtable `+0x30`) | `cResource* __thiscall(sResource*, MtDTI *type, const char *path, uint flags)` | Hash lookup (`0x74E980`), else load: flags `1` sync (`0x74EF40`), `2` async (`0x74EDE0`), `0x200` create empty (`0x74F620`), `0x80` lookup only |
| `0x74F5D0` | `sResource::normalizePath` | `void(const char *in, char out[0x40])` | Strips leading `\`, collapses `\\`. Paths are max 64 chars |
| `0x74E980` | `sResource::find` | `cResource* __thiscall(sResource*, uint pathCrc, uint typeHash, uint)` | 2048-bucket hash table at `+0x4038` |
| `0x74EF40` | `sResource::loadSync` | `__thiscall(sResource*, MtDTI*, const char *path, uint crc, uint typeHash, uint flags)` | Builds path, `MtFile(path, 0x11)`, calls `res->load(stream)` (vtable `+0x24/+0x28`) |
| `0x74EDE0` | `sResource::loadAsync` | same | Queues to the loader thread (`0x74F200`), which uses the same path code |
| `0x74F620` | `sResource::getOrCreate` | `cResource* __thiscall(sResource*, MtDTI*, const char *path, uint size, int quality)` | Used for arc entries; returns the existing resource if already registered |
| `0x74ED10` | `sResource::exists` | `bool(MtDTI*, const char *path)` | Registered, or loose file exists |
| `0x604480` | `loadResourceIfExists` | `cResource*(MtDTI*, const char *path, uint flags)` | `exists` then `create` |
| `0x4049E0` | `cArcHandle::load` | `bool __thiscall(cResource **slot, const char *path, uint flags)` | `sResource->create(&rArchive_DTI, path, flags)`; used for room arcs etc. |
| `0x7616E0` | `rArchive::load` (vtable `+0x28`) | `bool __thiscall(rArchive*, cStream*)` | Header magic `ARC\0` / `ARCS` / `ARCC` (callback `*0xE2D9B8`), version 7; entry size 0x50; each entry → `getOrCreate(type, entryPath)` |
| `0x761670` | `rArchive::entryFilter` | | Optional filter callback `*0xE2D9B4` (null in practice → load all) |

Globals: `sResource*` `0xE2D740`; `sResource` vtable `0xD1D498`; `rArchive` DTI `0xE2D9DC`, vtable `0xD1F2E0`, extension string `0xD1F31C` (`"arc"`).

### Call chain (room arc)

```
room load (0x611480 / 0x549480): sprintf("arc\room\%s\%s%02x", "ch", "ch", 2)
 └ cArcHandle::load 0x4049E0 (path, 2)
    └ sResource::create 0x74D5E0 (rArchive DTI, "arc\room\ch\ch02", flags)
       ├ sResource::find 0x74E980  → hit: return existing
       └ loadAsync 0x74EDE0 → loader thread → getResourcePath 0x74EAF0
            → "<cwd>\nativePC\arc\room\ch\ch02.arc"  (+0xC044 callback)
          └ MtFile::MtFile 0x67DDC0 → MtFile::open 0x67EB90 → (file system hook | CreateFileA)
          └ rArchive::load 0x7616E0 → per entry sResource::getOrCreate 0x74F620
```

Other path templates in the exe: `arc\game\%s` (items, see below), `arc\game\em\em%02x\em%02x`, `arc\game\d\d%02x`, `arc\room\%s\%s\%sc%02x%02x0`, `arc\scene\%s%02x`, `arc\message\msg_%s`, `arc\arrange\loctbl`, `arc\effect\sdl\water_%s%02x`.

### MtFile file system hook (Jan 28 2025, #178)

`MtFile` (DTI `0xDD475C`, name `"MtFile"`, vtable `0xCF8680`, size `0x138`) asks a table of 8 `__cdecl` callbacks at **`0xDD4718..0xDD4734`** before it calls `CreateFileA`. The table belongs to **`sDLC`** (a `cSystem`, DTI `0xE32DD8`, vtable `0xD3A71C`, ctor `0xC05D20`, dtor `0xC05DD0` clears the slots, singleton `0xE32DD4`). Nothing creates `sDLC` (only `MtDTI::newInstance` `0xC060B0` could; nothing writes `0xE32DD4`), and nothing else writes the table, so it is null: checked statically and in two memory dumps (main menu, first room of a new game). Don't confuse it with `sDlcManager` (`0xCD2B14`), the real DLC handler. The [Loader](Loader.md) fills the table to serve zip mods in place (`overlay.cpp`, `InstallZipFileSystem`). Verified in game.

```c
// Jan 28 2025 build. Names are ours. A handle is any value except -1; MtFile keeps it at +0x134 (-1 = not hooked).
typedef bool     (__cdecl *MtFsClaimFn)    (const char *path);                  // [0xDD4718] only AL is tested
typedef int      (__cdecl *MtFsOpenFn)     (const char *path);                  // [0xDD471C] handle
typedef uint32_t (__cdecl *MtFsSizeFn)     (int h);                             // [0xDD4720]
typedef uint32_t (__cdecl *MtFsReadFn)     (int h, void *buf, uint32_t size);   // [0xDD4724] bytes read
typedef uint32_t (__cdecl *MtFsSeekFn)     (int h, int32_t offset, int origin); // [0xDD4728] new position (__stdcall with the patch below)
typedef void     (__cdecl *MtFsCloseFn)    (int h);                             // [0xDD472C]
typedef void     (__cdecl *MtFsReadAsyncFn)(int h, void *buf, uint32_t size);   // [0xDD4730] result ignored
typedef int      (__cdecl *MtFsWaitFn)     (int h);                             // [0xDD4734] result ignored
```

* **Claim** (`0x67EC1E`, every `open` while the slot is set) gets the raw path and no mode. If it returns true, `open` copies the path to `+0x14`, calls **open** (`0x67EC4D`), sets `+0x8` mode, `+0x10` pos = 0, `+0xC` = **size**(handle) (called even if open returned -1), allocates the unused `0x800` buffer for mode `0x12`, and returns **true whatever open returned**. Claiming a write mode (`0x13`..`0x16`) makes `open` fail silently. So claim only what open will serve.
* **Seek origins** are `MtFile`'s: `1` set, `2` current (clamped to the size), `3` from the end (`size - offset`, clamped to 0). `MtFileStream::seek` (`0x6FB000`) maps `MtStream` origins 0/1/2 to them.
* `MtFile` keeps its own position at `+0x10`: `read` clamps the count to `size - pos` before calling read and adds the result; `readAsync` calls wait, then readAsync, and adds the count it asked for; `tell` (`0x67E870`) returns `+0x10` without asking the table. `write`, `setSize`, `isPending` and `tell` never call the table.
* Call sites: claim `0x67EC1E`, open `0x67EC4D`, size `0x67EC6B` and `0x67E9FA` (`getSize`, modes other than `0x12`), read `0x67EE8F`, seek `0x67F64D`, close `0x67E0DF` (`close`, also run at the start of `open` and by the dtor), wait `0x67F196` and `0x67F3B5`, readAsync `0x67F1A7`.
* The callbacks run on several threads at once: the main thread (sync loads), the `sResource` loader thread (`0x74F200`), the movie reader's threads and the sound streaming code.

**Two engine bugs, patched by the loader** (all bytes checked first):

| Address | Original | Patched | Why |
|---------|----------|---------|-----|
| `0x67EC2B` (`open`, after a claim) | `83 FD 11 74 09 83 FD 12 0F 85 94 01 00 00` (`cmp ebp,0x11; je; cmp ebp,0x12; jne fail`) | `83 FD 13 0F 83 99 01 00 00 6A 12 5D 90 90` (`cmp ebp,0x13; jae fail; push 0x12; pop ebp; nop; nop`) | `read`, `seek` and `tell` look at the hook only in their mode-`0x12` branch. A claimed mode-`0x11` open would `ReadFile(INVALID_HANDLE_VALUE)`. Mode `0x11` is used by synchronous resource loads (`sResource::loadSync`), movies (`rMovieOnDisk` plays through a COM `IStream` over its own `MtFile`, opened at `0x8A6BE0`), `.sngw` streams (`rSoundSourceOggVorbis`, `0xAAC180`) and DLC `KEY.DAT`. Write modes still fail. Side effects: `isAsync()` is true for those files and each gets the unused 2 KB buffer |
| `0x67F653` (`seek`, after the callback) | `83 C4 0C` (`add esp,0xC`) | `89 46 10` (`mov [esi+0x10],eax`) | `seek` returns the callback's position but doesn't store it, so `tell` and the next `read`'s clamp use a stale `+0x10`. `rArchive::load` and the movie `IStream` seek. With the patch the seek callback must be `__stdcall` (it pops its own 12 bytes) |

Verified in game: arcs (async loader thread), `.gui`/`.tex` (the item box screen), the intro movie `mt10_us.wmv` and its `SyukyakuDemo.sngw` (mode `0x11`, the movie seeks) all load and play through the hook, stored and inflated ([Loader](Loader.md) § Zip mods).

**Existence checks never ask the table.** `MtFile::exists` (`0x67E920`, `GetFileAttributesA`) is used by `sResource::exists` (`0x74ED10`, which `sGameResource::createIfExists` `0x604440`/`0x604480` call: the game checks most resources before loading them), `sa\%s\%s` and `sc\%s\%s` shader archives (`0x719160`, `0x75F790`), costumes (`0x54F9C0`) and DLC. `MtFile::FileInfo::find` (`0x67E560`, `FindFirstFileA`/`FindNextFileA`) is used by `cResource::getFileTime` (`0x71C160`), the dev folder scan (`0x74D090`) and DLC scans. A hooked file that isn't also on disk must be reported by `GetFileAttributesA` (and `FindFirstFileA`), or the game treats it as missing.

**zlib 1.2.1** (inflate only, all `__cdecl`, standard 56-byte `z_stream`; run in an emulator from a dump, and used by the loader in game):

| Function | Address | Notes |
|----------|---------|-------|
| `inflate(strm, flush)` | `0xC34FB0` | |
| `inflateEnd(strm)` | `0xC36390` | |
| `inflateReset(strm)` | `0xC366C0` | |
| `inflateInit_(strm, ver, size)` | `0xC36740` | `inflateInit2_(strm, 15, ...)` |
| `inflateInit2_(strm, windowBits, ver, size)` | `0xC36760` | checks `ver[0] == '1'` and `size == 0x38`; `windowBits < 0` = raw deflate (zip method 8). Null `zalloc`/`zfree` become `zcalloc` `0xC37160` / `zcfree` `0xC37180` (the game's CRT `malloc`/`free`, whose heap exists only once the CRT has started) |
| `crc32(crc, buf, len)` | `0xC36B60` | IEEE CRC-32, static tables at `0xD3BE68`; `crc32(0, buf, len)` = zip's CRC. Raw inflate computes no checksum, so zip CRCs are checked with this |
| `zlibVersion()` | `0xC37120` | `"1.2.1"` |

Users: `sResource::DecompressStream` (`z_stream` at `+0x14`, `inflateInit_` `0x74C751`) and `rArchive::DecompressStream` (compressed `.arc` entries, `z_stream` at `+0x3C`, `inflateInit_` `0x761E69`, double-buffered `readAsync`/`wait`). zlib 1.2.1 predates the fixes for CVE-2004-0797 and CVE-2005-2096; fine for mods the user installed.

## Stage items and enemy spawns (Jan 28 2025, static analysis)

**Not verified in game yet.** Based on decompiling the exe and parsing the shipped data.

### `0x4DFA00` is not a placement table: it builds an item's model/arc paths

`0x4DFA00` `getItemAssetPaths(int itemId, int character, char out[4][0x80])` maps an item id to a prefix and an index, using the range table at `0xCC7C38` (`{min, max}` pairs, match `min < id <= max`) and the prefixes at `0xD87DF0`:

| Item ids | Prefix | Folder |
|----------|--------|--------|
| 1–24 | `we` | weapons |
| 26–30 | `cu` | |
| 32–41 | `am` | ammo |
| 43–53 | `re` | recovery |
| 55 | `sa` | |
| 57–141 | `ke` | key items |
| 143–148 | `mp` | maps |
| 150–179 | `fa` | files |

It writes `out[0] = "<p>\<p>NN<s>\<p>NN<s>"` (NN = `id - min` in hex, suffix `<s>` = `s`, or `b` when `character == 0x73`), `out[1] = "arc\game\" + out[0]` (e.g. `arc\game\ke\ke01s\ke01s.arc`), `out[2] = "model\" + out[0]`, and for some ids `out[3] = "motion\" + out[0]`. **Consequence for item randomisation: the pickup model is derived from the item id at runtime**, so changing the id in the placement data should bring the matching model along (as long as the item arc can be loaded in that room; unverified).

### Placement data: `rArrange` (`.loc2`) in `nativePC\arc\arrange\loctbl.arc`

Both enemy spawns and item pickups come from `rArrange` resources (class hash `0x059BC928`, extension `loc2`, DTI `0xDCDA40`, vtable `0xCBA088`). All 14 live in `arc\arrange\loctbl.arc`:

| Resource | Loaded by | When |
|----------|-----------|------|
| `arrange\loctbl0M00` (M = 0,1,2,4,5) | `0x411190 preloadArrange(int mode)` | per game mode; the mode → meaning mapping (difficulty / extra modes) is not confirmed |
| `arrange\loctbl030N` (N = 0..4) | same | mode 3 picks one of 5 variants at random (`rand % 5`). Probably Leech Hunter |
| `arrange\locfix00` | `0x411190`, `0x4112B0` | always (fixed objects, all type `0x70`) |
| `arrange\locfix01..03` | ? | not seen loaded yet |

`rArrange::load` is `0x40EB50` (vtable `+0x28`). File format (little endian, read through a buffered stream):

```c
struct Loc2File {
    char   magic[4];      // "loc2"
    u32    version;       // 1
    u32    groupCount;
    struct Group {
        u16 room;         // room index (0..0xAE), remapped by 0x61FF70
        u16 count;
        Loc2Record records[count];
    } groups[groupCount];
    u16    extraCount;    // usually 0 (loctbl0500: 1 → 151)
    u16    extra[extraCount];
};
struct Loc2Record {       // 32 bytes on disk
    u8  type;             // +0x00  < 0x70: enemy type (em id, matches arc\game\em\emXX); 0x70 fixed object; 0x71 item pickup; 0x78 item (not spawned by 0x410BB0)
    u8  id;               // +0x01  item: item id; enemy: usually 0 (variant?)
    u8  flagA;            // +0x02  spawn condition flag (checked as flag 0x312 + value)
    u8  b3;               // +0x03
    u8  flagB;            // +0x04  second flag (checked as flag 0x712 + value)
    u8  b5;               // +0x05  item: 0xFF; enemy: varies (0x04, 0x08, 0x81, 0x84...)
    u16 amount;           // +0x06  item: amount (e.g. 30/15 handgun ammo); enemy: 0/1; 999 in some modes
    float pos[3];         // +0x08
    float rot[3];         // +0x14  radians, Y is the facing
};
```

In memory each record becomes a 0x54-byte struct (each u8 widened to u32): `+0x00 room, +0x04 type, +0x08 id, +0x0C flagA, +0x10 b3, +0x14 flagB, +0x18 amount, +0x1C b5, +0x20 pos, +0x2C rot, +0x38 u16 scale (100 = 1.0), +0x3C -1`.

### Enemy spawn registry (`0x410BB0`)

* `0x4107B0 initArrangeRegistry(mode)` (called from `0x405460`) resets the 1000-entry registry (0x5C bytes per entry, per-room linked lists at `+0x24CE8`, 175 rooms) and fills it from `loctbl0M00` (`0x410E90`) and `locfix00` (`0x4112B0`). Each registry entry is the 0x54-byte record above at entry `+0x08`, followed by runtime fields; the registry is what goes into the save.
* `0x410E90` sorts records: `type` in 1..0x0F (not 3, 7) or 0x10..0x6F (not 0x3B) → enemy (`0x40F580`), else object/item (`0x40F830(type, id)`).
* `0x410BB0 spawnFromRegistry(this, actorArgs, uint index, arg)` creates the actor: rejects `type == 0` / `0x78` / already spawned (`+0x39`), checks `flagA` (flag `0x312 + flagA`), creates via `0x51FA40(type, id, ...)`, sets position, rotation and scale (`+0x38 * 0.01`), checks `flagB` (flag `0x712 + flagB`).
* Called from `0x4109D0` (room setup, from `0x61B240`) and `0x4109F0` (spawn all entries in a room whose `flagA` matches; called from the script/event code around `0x59BA50..0x59CABF`).

So for randomisation: edit `arrange\loctbl0M00` inside an overlay copy of `arc\arrange\loctbl.arc`. Change `id`/`amount` for type `0x71` records (items) and `type` for enemy records. For enemies the type's model/motion arcs (`arc\game\em\emXX`) must also be loadable in that room (not checked yet).

## Known addresses (Jan 28 2025, from public notes — verify before relying on them)

| Address | What | Source |
|---------|------|--------|
| `0xCD57D8` | `.bes2` script opcode table (312 entries) | Tether RE0_NOTES |
| `0x579010` | Door opcode handler → `sDoorLoad::request` | Tether RE0_NOTES |
| `0x552300` | `sDoorLoad` update (vtable `0xCD3120` slot 6, `0xCD3138`): the door transition's states 0–5, see [Door Skip](Door-Skip.md) | #138 |
| `0x610C60` | `changeRoom(room, entry, flags)` | Tether RE0_NOTES |
| `0x410BB0` | Spawns an actor from the arrange registry (0x5C-byte entries, 1000), filled from `rArrange` `.loc2` | Tether RE0_NOTES, extended |
| `0x4DFA00` | Builds an item's model/arc paths from its id (see [Stage items and enemy spawns](#stage-items-and-enemy-spawns-jan-28-2025-static-analysis)) | Tether RE0_NOTES, corrected |
| `0x4DE500` | Floor item `put` | RE_InventoryMod |
| `0xDCBF44` | `sItem*`: Rebecca bag +0x24, Billy bag +0x64 | RE_InventoryMod |
| `0xDCE0A8` | Dropped floor items (28 × 0x24) | RE_InventoryMod |
| `0xDCC014` | Flag manager | RE_InventoryMod |
| `0xDCDC78` | `sEnemy` | RE_InventoryMod |

Inventory bag: `{ i32 unk; { i32 id; i32 count; } slots[6]; personal item; equipped index }`. Item ID 180 fills the second slot of two-slot items.

## Bot channel and runtime addresses (Jan 28 2025 static analysis)

Statically verified in the unpacked Jan 28 2025 Steam `re0hd.exe` (image base `0x400000`, SHA-256 `67418c3a307b49e9bde8123df4cad1fa910f3a29adc3e4c0ba64eb96524bc14b`):

### Frame loop, timing, areas, and unfocused input

| Address / Offset | What | Notes |
|---|---|---|
| `0x0067CF09` | `sGameTool::move` call site | Calls `[sGameTool+0x24]` (`0x00CB4CB4 + 0x24 = 0x00CB4CD8`, stub `0x009E2AC0`) every frame across all phases before `sRender::flip` |
| `0x00E2D904` | `sMain*` | `+0x20 u64 mTimer`, `+0x30 u32 mFrameTimer`, `+0x38 f32 mFps`, `+0x3C f32 mMaxFps`, `+0x40 u8 mFrameWait`, `+0x64 u8 mPause`, `+0x68 f32 mDeltaTime`, `+0x74 f32 mGlobalSpeed` (multiplied at `0x0075A1DB`, `1.0f` default), `+0x78 f32 mDelayFrame`; timing update `0x00759C70..0x0075A211` |
| `0x00E2D82C` | `sApp*` | `+0x20 u8` run-in-background flag (`0x00755D94` skips frame + `Sleep(1)` when `+0x20 == 0 && +0x2551 == 0`); `+0x2551 u8` window focused flag (`0x00756CC0` `sApp::onActivate`) |
| `0x00CE45E8` | `sGameKeyboard` vtable | `+0x18` (`0x00CE4600`) = `0x005F5CF0` (`sGameKeyboard::move`), calls `sKeyboard::move` (`0x00807A40`) |
| `0x00807A40` | `sKeyboard::move` | Checks `sApp+0x2551` at `0x00807A76` before calling DI poll `0x00807E10`; DI keyboard initialized with `DISCL_NONEXCLUSIVE \| DISCL_FOREGROUND \| DISCL_NOWINKEY` (`0x16`) at `0x00807691`; `0x00807E10` calls `Poll` (`vtable+25`), `Acquire` (`vtable+7`), `GetDeviceState(256)` (`vtable+9`) |
| `0x00E2D8C0` | `sArea*` | `+0x3824 u32 count` (`0..8`), `+0x382C cArea* mAreas[8]` **inline array** (active leaf at `mAreas[count - 1]`); `changeArea(MtDTI*)` at `vtable+0x28` |
| `0x00CB5D20`..`0x00CB5B14` | Active `cArea` vtables (`*(u32*)mAreas[i]`) | `aStartup = 0x00CB5D20` (DTI `0x00DCC110`), `aLogo = 0x00CB5BC4` (`0x00DCC07C`), `aTitle = 0x00CB5DA0` (`0x00DCC140`), `aInGameStart = 0x00CB5A68` (`0x00DCBFE4`), `aGame = 0x00CB5968` (`0x00DCBFB0`), `aResult = 0x00CB5C54` (`0x00DCC0AC`), `aCredit = 0x00CB58D0` (`0x00DCBF7C`), `aStaffRoll = 0x00CB5CCC` (`0x00DCC0E4`), `aLeechHunterStartup = 0x00CB5AB8` (`0x00DCC024`), `aLeechHunterTitle = 0x00CB5B14` (`0x00DCC04C`) |
| `0x00E2D7C8` | `sPad*` | `+0x20 u8` active (`0x007540E0` zeroes state when `0`); slot array stride `0x2CC` (`+0x3C`: `+0x40` slot0 enabled, `+0x43` slot0 deviceType [`0`=none, `2`=DirectInput, `4`=XInput], `+0x4C` slot0 userIndex); `+0xB74 u8` XInput enabled (`0x0074FFFA`); `+0xB8C i32 lastHotplugMs[4]` (`0x3E8` ms probe throttle in `sPad::attachSlot` `0x00753EF0`, reset to `-1024` at `0x007500A5`) |
| `0x00753AE0` | `sPad::tryAttachXInput` | `__thiscall(sPad*, PadSlot*)`: calls `XInputGetCapabilities(user, 1, &caps)` (`0x00C37D34` / ord `4`), matches `caps.SubType` (`+0x01`) against `0x00DC44A8` (`u32[12]`, `[4]=1`), sets `slot->deviceType = 4`; `XInputSetState` ord `3` (`0x00C37D2E`, IAT `0x00CB13BC`), `XInputGetCapabilities` ord `4` (IAT `0x00CB13B8`) |

### Room, scene, players, flags, and inventory helpers

| Address / Offset | What | Notes |
|---|---|---|
| `0x00DCBEB4` | `sRoomControl*` | `+0xCC i32 phase` (`0..23`: Init=0, Main=1, Message=2, MessageImm=3, DoorLoad=4, SubScreen=5, Save=6, UpCut=7, Option=8, Change=9, EventDemo=10, Map=11, Movie=12, Event=13, Dead=14..), `+0xD0 i32 pendingPhase`, `+0x114 i32 loadedRoom` |
| `0x00610C99` | `changeRoom` transition call site | Calls `0x0061E2C0` (`__thiscall(sSceneInfo*, room, entry, flags)`); captures `mEntry` entered by |
| `0x00DCBF40` | `sSceneInfo*` | `+0x20 cScene*`: `+0x08` base room, `+0x0C` resolved room, `+0x10` `cameraCut`, `+0x9F24` entry count |
| `0x0059B8D0` / `0x0059BD50` | `sFlag::getFlag` / `FlagSet` | `sFlag* = 0x00DCC014`, `+0x20` bitset `0x11C` bytes (71 `u32` words = 2,272 bits). `FlagSet`: `void __thiscall(sFlag*, u32 flagId, u32 val)`, `ret 8` (updates side tables for range `0x312..0x411`) |
| `0x00DCBF3C` | `sPlayer*` | `+0x2C` controlled unit, `+0x3C` partner unit, `+0x40 u8 teamMode` (`1`=follow, `0`=stay) |
| `0x00CCFD10` / `0x00CCF5A0` | Player vtables | Rebecca: `0x00CCFD10` (main), `0x00CCF900` (demo), max HP `150`. Billy: `0x00CCF5A0` (main), `0x00CCFA50` (demo), max HP `250`. Safe identification without `0x00522AF0` assert |
| Unit offsets | `cUnit` / `uPlayer` | `+0x40 float pos[3]`, `+0x50 float quat[4]` (`yaw = 2*atan2f(qy, qw)`), `+0xFF0 i32 arrangeSlot`, `+0xFF4 cScene*`, `+0x1030 i32 hp`, `+0x68C4 u32 flags` (`0x0001` poison per `0x00517C24`, `0x4000` invincible) |
| `0x0071AC90` | `cUnit::setYaw` | `void __thiscall(cUnit*, float yawRad)`, `ret 4` |
| `0x004ECC30` / `0x004ECDF0` | `sPlayer::swapPlayer` / `setTeamMode` | `swapPlayer(mode)` (`0=toggle, 1=Rebecca, 2=Billy`, `ret 4`); `setTeamMode(u8 follow)` (`ret 4`) |
| `0x004DB4C0` / `0x004DB2F0` | `BagAddItem` / `BagEquipSlot` | `BagAddItem(bag, id, count)` `ret 8`; `BagEquipSlot(bag, slot)` `ret 4` (`-1..5`). Two-slot table `0x00CE20C8` (8 `u32`s) |

### UI, save/load, and fade states

| Address / Offset | What | Notes |
|---|---|---|
| `0x00E2DAA4` | `sGUIMessage*` -> `+0x3B0 uGUIInGameMessage*` | `+0x278 i32 choiceType`, `+0x27C requestChoice`, `+0x284 i32 phase`, `+0x298 i32 choiceCount`, `+0x2A0 i32 selectedChoice`, `+0x2AC u8 visible`, `+0x2C0 cGUIObjMessageGame*` (`+0x184` group, `+0x188` msgId) |
| `0x00DCEBD0` | `sSubMenu*` | `+0x2C i32 mode` (`13`=closed, `8`=map, `9`=its Options, not the pause menu: corrected 16 Dec 2026), `+0x68 uOptionManager*` (the in-game Options), `+0x5C uGUIFile*` (`*(u32*)(+0x0C) & 0xC00`), `+0x60 uGUISubMenu*` (`+0x2B4` cursor, `+0x2B8` partnerCursor, `+0x2C8` onPersonal, `+0x2C9` partnerOnPersonal) |
| `0x00DCBEA4` | `sFade*` -> `+0x20 uGUIFade*` | `+0x274 u32 colorARGB`, `+0x280 u8 fadeDone` (`0`=fading) |
| `0x00DCBE98` | `sEventDemo*` | `+0x38 u32 flags` (`& 0x8` skippable per `0x00549AB6`) |
| `0x00DCC018` | `sSaveManager*` | `+0x20 cSaveManager*` (`+0x04 op`, `+0x08 busy`, `+0x0C result`, `+0x10 slot`, `+0x14 arg`, `+0xC8 + n*0x1C850` slot records ×20: `+0x04` savePoint, `0x0C` = clear save; `+0x08` = `sGameState+0x60`), `+0x24 i32` current slot (set by a successful save or load), `+0x28 u8 savePoint`. `getResult = 0x00613C10`, `isBusy = 0x00613C30`, **`requestLoad(slot) = 0x00613C40`** (op 5, `ret 4`, one argument; handler `0x00612E30`), `update = 0x00613C50` (op dispatch `0x006133D0`: 1 `0x00612AD0`, 2 `0x00612C40`, 3/4 `0x00613080`, 5 `0x00612E30`, 6 `0x00612D20`), `applySlot([+0x24]) = 0x00613C90`, `requestSave(slot, 0) = 0x00613CB0` (op 3, `ret 8`), `requestCopySave(dst, 0) = 0x00613CC0` (op 4, `ret 8`: copies slot `[+0x24]` over `dst` and **writes** the file; used by the save screen when `sGameState+0x5C == 1`; it does not load). Slot `0x15` = whole file. |
| `0x00DCBE9C` | `sGameState*` | `+0x74` start mode: `setMode = 0x00A891F0` (`ret 4`). `aInGameStart` (`0x00405140`) runs 0 new game (`0x004057A0`), 1 load (`0x00405460`), 2 New Game from a clear save (`0x00406430`), 3 Leech Hunter (`0x00406180`). The title sets 1 for Load Game (`0x005ECAFA`) after `0x0059D530(record[+0x08] != 0)`, which restores the `+0x60` flag, then `sArea::changeArea(0x00DCBFE4)`. `+0x5C` = save screen copy mode. |

Options save (Jan 28 2025): `uGUIOptionTop::move` (`0x005C7C30`, states at `0x005C805C`) state 4 shows "Saving" (`0x005A77F0(0x11, 5, …)`) and calls `requestSave(0x15, 0)` at `0x005C7E42`; state 5 shows message `0x11/0x0E` (saved) or `0x11/0x11` (failed) and nothing is rolled back. `data0.bin` is written with `ISteamRemoteStorage012::FileWrite` at `0x008B3AA1`; on failure `0x008B3AAE` sets the result to 9 when `IsCloudEnabledForApp` (`+0x4C`) else 2. Steam's limits for app 339340 (SteamDB UFS): 3,000,000 bytes, 1 file; the vanilla file is 2,337,008 bytes. See [Options Menu#where-the-game-keeps-its-options-dec-2026-issue-options-not-kept--failed-to-save](Options-Menu.md#where-the-game-keeps-its-options-dec-2026-issue-options-not-kept--failed-to-save).

Save/load screen (Jan 28 2025): dispatch `0x005D2A70`, load page `0x005D3520`, load worker `0x005D18F0` (calls `0x00613C40`), save worker `0x005D1D00` (calls `0x00613CB0`, or `0x00613CC0` when `sGameState+0x5C == 1`), confirm menu `0x005D36F0` (result `+0x3C8`: 3 load, 4 clear-save New Game, 5 Leech Hunter), read by the title in `0x005ECA90`. Until [#127](https://github.com/biorand/re0/pull/127) the bot channel's `LoadSlot` called `0x00613CC0` and mode 2, which is why it started a new game (#95).

See [Bot Channel](Bot-Channel.md) for pipe protocol and client details, and [References](References.md) for links.

### Pause menu, keyboard and game over (Jan 28 2025, 16 Dec 2026)

See [Pause Menu](Pause-Menu.md).

| Address | What |
|---|---|
| `0xDCBEA8` | `sGamePause*` (vtable `0xCE5DBC`, move `0x601610` at slot `0xCE5DD4`): `+0x20 uGUIPause*`, `+0x24` state (0 closed, 1 open, 2 waits for the Steam overlay to close), `+0x28` pause grace (`0x6016F0` sets, `0x601600` reads), `+0x29` its key is read. `disableGamePause 0x600F10`, `enableGamePause 0x600FF0` (asks `isPossibleGamePause 0x6014D0`), `forceDisableGamePause 0x601130`, `initGamePause 0x601420`, `isGamePause 0x6014B0`, `updateGamePause 0x601700` |
| `0x601807` | The keyboard's pause key: trigger bit `0x40000` = `VK_MENU` (Alt); the pad's is Start (`sPad +0x1A0` bit 8). Since `t3/enhanced-c1-esc` Alt never reaches the game's keyboard ([Loader#alt-only-for-altenter-esc-does-what-alt-did-17-dec-2026](Loader.md#alt-only-for-altenter-esc-does-what-alt-did-17-dec-2026)); the loader's Esc opens the menu in play. `0x6017E1`: the Steam overlay opening (`sMain +0x28310`) opens it too |
| `0xE2E148` | `sKeyboard*` (a `sGameKeyboard`): VK-indexed bit arrays `+0x120` on, `+0x140` old, `+0x160` trigger, `+0x180` release; DIK→VK table at `+0x20` (`updateState 0x807E10`) |
| Alt (`VK_MENU`, word 0 bit `0x40000`) | **Every reader of the keyboard's Alt** (a scan of the unpacked exe for `sKeyboard +0x120…+0x1C0` with that bit, and for `+0x134` bits `0x30`, `VK_LMENU`/`VK_RMENU`; 17 Dec 2026): the pause key `0x601807` (trigger); `uGUIPause::phasePauseMenu` `0x5CCC8F` (trigger: Cancel, besides `getPadTrigger`'s Esc); the movie and cutscene skips, trigger `0x8050000` = Esc \| Alt \| Shift: `uEventDemoScheduler::execute` `0x54B4E4`, `cEventCmd::evCmd_wait_movie` `0x576452`, `cEventMoviePlayer::execute` `0x5FAC47`/`0x5FAC93`; "is the keyboard in use" (bound keys plus Esc \| Alt \| Shift \| Enter `0x8052000`, the arrows, the mouse buttons; functions `0x5FE630` on and `0x5FF4E0` trigger in the table at `0xCE54C0`, after the default bindings; also `0x6013D6`); **the game's own Alt+Enter** in the frame loop, `0x755DB2`: `test byte [kb+0x134], 0x30` with Enter's trigger → `0x724840(!fullscreen, &resolution, 0)`. No accessor is called with an Alt VK constant; the keyboard device has no buffer (no `DIPROP_BUFFERSIZE`); `GetAsyncKeyState` reads only the mouse buttons. The key config can name `KB_MENU`/`KB_LMENU`/`KB_RMENU`, but no default binding uses Alt |
| `0xCDFE68` | `uGUIPause` vtable: move `0x5CC820` (slot `+0x20`), `isEndGUI 0x5CC810` (`+0xD8`), `onLoadEnd 0x5CC8F0` (`+0xDC`); `end 0x5CC7D0`, `getResult 0x5CC800`, start `0x5CCF80`, states 1 `0x5CCB40`, 3 `0x5CCC60`, 4 `0x5CCA30`, 5 `0x5CC9B0`; fields `+0x260` state, `+0x268` cursor, `+0x26C` result, `+0x278`…`+0x294` rows, arrow, help, texts, areas |
| `0x5EF420` / `0x5EF340` | `uGameGUI::getPadTrigger` / `getPadRepeat` (static): Enter, F → `sPad +0xB6C` (Confirm), Esc → `+0xB70` (Cancel), arrows → directions |
| `0x8836C0` | `uGUI::duplicateInstance(inst)` (`ret 4`); then `parent->addChild(copy)` `0x8758D0` and `setExecute(1)` `0x875030` (as `uGUIDialLock::onLoadEnd` `0x5A61B4`) |
| `0x5F2E40` | `cGUIObjMessageGame::setMessage(const char*)` (keeps the pointer) |
| `0x5D6400` | `sGameGUI::getLanguageShortName()` (`*0xE2DAA4`) |
| `0x5CC350` / `0x5CB320` | `uOptionManager::start` / `isEnd` (reads and clears `+0x49`); `+0x4B` in game, `+0x4C` Quit Game, `+0x54` state; its units on move line 22 |
| `0x652BC0` / `0x652CE0` | `sGameUnit::isPauseType` / `setPauseType`; masks `0xDB5EF0` (`{move, draw}` ×14; mode 6 `0x9FEFFF7E`); line flags `+0x28 + line*0x18` (`0x2` no move, checked by `sUnit::moveAfter 0x7279E0`, which then needs the unit's `0x400`) |
| `0x5ADCA0` | `sGameOver::initGameOver(unit, cause)` (`*0xDCE11C`): room phase 14; `youAreDeadUpdate 0x5AE100` ends with `aTitle::msbGameReset = 1` and phase `0x17` (`0x5AE79C`) |
| `0xCE6AA0` | `cRoomPhaseExit` vtable, move `0x608820` (slot `0xCE6ABC`): Leech Hunter → `0xDCC024`, `msbGameReset == 1` → `aTitle`, else `0xDCC07C` |
| `0x405140` | `aInGameStart::init` (slot `0xCB5A80`); `aInGameStart`'s parent area type is `aGame`, so starting it from a game keeps that `aGame` |
| `0x61312E` | `execSave`'s success calls `sExtraData` `0x586E50` (its only caller) right after `sSaveManager +0x24 = slot` |
| `0xDCC131` | `game::area::aTitle::msbGameReset` (the original name; was our `uGUITitle::sBackToMenu`): back to the title's main menu (state `0x1F`); `aTitle +0x38` is the `uGUITitle` |
| `0x5AA2C0` / `0x5AA410` / `0x5AA4A0` | `uGUIFade::startBlackIn(seconds)` (from black to clear) / `startBlackOut` (clear to black, from transparent) / `startBlackOutFromCurrent` (to black from the colour now); `uGUIFade` (vtable `0xCDA828`, on move line 22 by `sFade::load`, priority `0x7FFFD28`, below the pause menu's `0x7FFFD32`): `+0x274` colour now, `+0x278` start, `+0x27C` target (ARGB, colour `MtColor::Black` `0xDC20E0`), `+0x280` done. `0x5A28D0` (on `sFade`): the fade is on and its target is black (the status screen skips its fade out then, `0x5D846D`) |
| `0x5D8498` … `0x5D83FD` | The status screen around its Options: mode 6 fades out (1.0 s) unless already black → 7 waits for `+0x280`, starts the manager (`0x5D84F5`) → 9 waits for `isEnd` → 4 → `startBlackIn(0.5)` (`0x5D83FD`). The Options' top list fades in from black on opening (`0x5C7D88`, 0.5 s) and out on every exit (`0x5C7FDF`, `0x5C8780`, 0.5 s), and waits |
| `0x5CBE29` … `0x5CBE76` | `uOptionManager` state `0x15` with `+0x4C` (Quit Game): rumble off `0x661090`, sound `0x649D10(300)`, `forceDisableGamePause`, state `0x16` (the title). Nothing undoes the pause menu's sound pause there |
| `0xDD20A0` | `game::sound::sBH0Sound::mpInstance` (an `sSoundManager`, DTI parent `0xDD20E8`, size `0x1FF0`). `0x643C10` (our `DemoMasterVolDown(bgm, env, frames)`, the pause menu's start `0x5CCC2A`: 30%) and `0x643B00` (our `DemoMasterVolReset(frames)`, `phaseGameReset` `0x5CCA04`, frames = `uGUIPause +0x274` (0.2) × `sMain +0x38`) set fades in `+0x1F2F`…`+0x1F5C` (4 channels: value, start, target bytes, length and time floats; `sBH0Sound::move` `0x646940` applies them and resets the bytes at the end: read the volume in effect from `sSound`) |
| `0x64A7A0` / `0x64B050` | `sSoundManager`: our `pauseSound` (sets `+0xED8`, pauses the pausable sounds at `+0xBB8`; the pause menu's start `0x5CCC35`) / our `resumeSound(discard)` (clears `+0xED8`; 0 resumes and plays the queue, 1 stops and frees; `phaseGameReset` `0x5CCA11` with 0). While `+0xED8` is set `playSoundImpl` (`0x64AB7B`) queues pausable sounds (32 × 8 bytes at `+0xDBC`) |
| `0xE2E088` | `sSound*`: master volumes in effect, `+0x5BAA8` BGM (`setBgmMasterVolume 0x7F0AB0`), `+0x5BAAC` ambience (`setEnvMasterVolume 0x7F0CE0`); SE `0x7F3740` |
| `0xE2D904` | `sMain*`: `+0x38` frames a second (30 in game) |

### The switch-character button held (Jan 28 2025, 16 Dec 2026)

Used by co-op's hold to swap ([Co-op#swap-and-spectating-label-16-dec-2026](Co-op.md#swap-and-spectating-label-16-dec-2026)). The `cPlayerPad` slots (`+0x4C` change character: `0x5FF9D0` for the keyboard, `0x5FDE50` for the pad) only answer "pressed this frame"; the held state is read from the data they read.

| Address | What |
|---|---|
| `0xCE55E0` | `cPlayerPad` (composed input): `+0x04` the pad scheme (`cPadControl`), `+0x08` the keymap (`cKeyControl`) |
| `0xCE52F8` / `0xCE5388` | `cPadControl` vtables (channel 0 / 1): `+0x04` the `sPad` slot it reads, `+0x08` the control type (0..7) |
| `0xCE54C0` | `cKeyControl` vtable: `+0x04` `keys[21]` (VK codes); key 16 (`+0x44`) is change character (V by default) |
| `0xE2D7C8` | `sGamePad` (`sPad`): slot *n* at `+n*0x2CC`; `+0x198` held buttons, `+0x1A0` pressed this frame |
| `0xDD10E8` | Button masks, one `0x2C` row (11 words) per control type; word 6 (`+0x18`, `0xDD1100` for type 0) is change character (`0x5FDE6B`) |
| `0xE2E148` | `sKeyboard*`: `+0x120` on bits (VK-indexed), `+0x160` trigger bits |
### config.ini, sApp and sound (Jan 28 2025, static, 15 Dec 2026)

| Address | What |
|---|---|
| `0x007559E0` | `sApp::run` (from `WinMain` `0x00401F32`): the message loop (`PeekMessage`, `SteamAPI_RunCallbacks` `0x00755A51`, `0x00757420`) until `WM_QUIT`; then writes `config.ini` (`0x00756A40` at `0x00755A6C`) and later `SteamAPI_Shutdown` (`0x00755B05`) |
| `0x00755D40` | The game thread (created at `0x00756356`): `sApp::loadItem(0xFFFF)` (`0x00756850`), writes `config.ini` once (`0x00756A40` at `0x00755D76`), then the frame loop; with `sApp+0x20 == 0 && +0x2551 == 0` it only sleeps (`0x00755DA3`) |
| `0x00756A40` | Writes every `sApp` item to `config.ini` by section (table `0x00D1DEE8`: `{char* name, u32 mask}` ×8: GAME 1, GRAPHICS 2, DISPLAY 8, ETC 0x10, DEVELOP 0x20, SOUNDS 4, CPU 0x40, JOYPAD 0x80). `sApp::saveItem` (our name; `ret`, no arguments): `__thiscall(sApp*)`. Items `sApp +0x144` (`Item*[256]`), count `+0x544`; `sApp::Item` (vtable `0x00D1E198`): `+0x04` u16 sections, `+0x06` u8 type (1 enum, 2 flags, 3 real `%f`, 4 int `%d`, 5 bool `ON`/`OFF`), `+0x08` `MtProperty`, `+0x40` enum names `{char*, u32}`. After `WM_QUIT` the main thread calls it **without waiting for the game thread**, then deletes the items (`0x00755A87`). The loader writes with it when the Options close ([Options Menu#configini-written-when-the-options-close-loader-16-dec-2026](Options-Menu.md#configini-written-when-the-options-close-loader-16-dec-2026)) |
| `0x00DC1FA0` | The `config.ini` `MtRegistry` (path at `+4` = `0x00DC1FA4`, `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini`): `getString` `0x00681F40`, read with fallback `0x00681D00` (`GetPrivateProfileStringA` IAT `0x00CB11D4`), `setString` `0x006821B0` / `0x00682210` (`WritePrivateProfileStringA` IAT `0x00CB11D8`), skipping the keys listed at `+0x10C` |
| `0x00759460` | `sMain::exit`: `SendMessageA(hwnd, WM_DESTROY)` (Quit Game): a clean exit |
| `0x006FBD60` / `0x006FD2C0` / `0x006FD420` | `MtProperty` value getters `saveItem` uses (our names `getBool`, `getF64` (x87), `getS32`) |
| `0x005CB5A0` | `uOptionManager::move` (vtable `0x00CDFDA8` slot `+0x20`); runs on an MT job thread (move line 22). State `0x15` (`0x005CBD60`) releases the pages, then `mState` 0 + `mEnded` `+0x49`, or `0x16` after Quit Game |
| `0x005CB240` | `uOptionManager::isChangedSaveData`: `sPad +0xBB8`, the 21 keyboard bindings (`0x006005C0(i)`), the Video page's 8 values (`0x005C6E90`), `sGameConfig` (`0x005451A0`): true saves `data0.bin` when the list closes |
| `0x0067CD00` | `sGameMain::move` (vtable `0x00CF8278 + 0x18`, called by the game thread at `0x00755E07`): first `call sMain::move` (`0x00759C70`) at `0x0067CD09` |
| `0x00755F96` | `CreateMutexA("sGameMain")`; with `ERROR_ALREADY_EXISTS` it finds the other window (`FindWindowW`), `ShowWindow(SW_RESTORE)` and quits: a second instance without the co-op hooks restores the first one's window |
| `0x007E5F50` | `sSound::NativeSystemXAudio2` engine start: XAudio2 **2.7** through `CoCreateInstance` (IAT `0x00CB1424`), mastering voice on device 0. See [Audio](Audio.md) |
| `0x007E5D80` | Its submix voices (reverb, stages 1 and 2) |

Test PCs: with the display off (no vblank) `VSYNC=ON` held a windowed, unfocused game at about 8 frames per second, and movies decode at about 6; `VSYNC=OFF` in `config.ini` gave 60 again (put the file back afterwards). Suspending the game's threads to sample them can deadlock the render handshake (`sRender` events `+0xD0` / `+0xD4`, `0x00723060` and `0x007202EA`): don't.

### Window, device and full screen (Jan 28 2025, static, 17 Dec 2026)

Found for the [Loader#full-screen-and-alt-1617-dec-2026](Loader.md#full-screen-and-alt-1617-dec-2026) (borderless full screen, Alt+Enter). Static analysis of the unpacked exe; the loader's hooks on them were checked in game.

| Address | What |
|---|---|
| `0x7569B0` | Registers the window class (`RegisterClassExW`, style `CS_HREDRAW \| CS_VREDRAW`, black brush): **window procedure `0x7547D0`** (Unicode) |
| `0x7547D0` | The window procedure. `WM_SYSKEYDOWN` (`0x104`): `VK_F4` with Alt and every other key go to `DefWindowProcW`; `WM_SYSKEYUP`, `WM_SYSCHAR` and `WM_SYSCOMMAND` too (so Alt alone or F10 makes `SC_KEYMENU`: menu mode for the system menu). `WM_KEYDOWN` and `WM_COMMAND` return 0, `WM_MENUCHAR` `MNC_CLOSE`. Jump table `0x754C38` (by message − 2, bytes at `0x754C64`): `WM_DESTROY` `0x754989` (writes `[Window]` x/y from `GetWindowRect`, posts `WM_QUIT`), `WM_ACTIVATE` `0x75490D` and `WM_ACTIVATEAPP` `0x754853` (`sApp::onActivate` `0x756CC0`: `sApp +0x2551`), `WM_KILLFOCUS` `0x754B5D` (`ClipCursor(NULL)`), `WM_PAINT` `0x75494B` (`0x722D60`: waits for the renderer while running device requests; then `BeginPaint`/`EndPaint`), `WM_CLOSE` `0x75481B` (`sMain::exit` `0x759460` if the game agrees, vtable `+0x24`), `WM_NCACTIVATE` `0x7548A7`, `WM_NCLBUTTONDOWN`/`WM_NCHITTEST` (`sApp +0x26A0`: the caption is being dragged). `WM_POWERBROADCAST` `PBT_APMRESUMEAUTOMATIC` sets `sApp +0x269C`; `WM_IME_SETCONTEXT` clears the `ISC_SHOWUI*` bits |
| `0x7564D0`…`0x756644` | Makes the window (`CreateWindowExW`) at `[Window]` x/y from config.ini, size from the resolution through `AdjustWindowRect` with style `sApp +0x140`, kept within the desktop (the first back buffer can be smaller: 2560×1215 on a 2160-pixel monitor); then trims the system menu (`DeleteMenu` `SC_MAXIMIZE`, `SC_RESTORE`, …) |
| `sApp` (`*0xE2D82C`) | `+0x12C` the window, `+0x130`/`+0x13C` other windows, `+0x140` the windowed style, `+0x2551` active, `+0x2680` **device request** (3 `IDirect3D9::CreateDevice`, 4 `IDirect3DDevice9::Reset`, 5 `TestCooperativeLevel`; 1 `0x755390` and 2 `DestroyWindow` for another window), `+0x268C` the IDirect3D9 or device, `+0x2690` CreateDevice's six arguments, `+0x2694` Reset's present parameters, `+0x2698` the HRESULT (Reset, TestCooperativeLevel; CreateDevice's goes to the error log only) |
| `0x757420` | `sApp::doRequest` (our name): makes the request on the main thread and sets `+0x2680` back to 0, then cursor show/hide/set. Called by the message loop (`0x755A59`, `0x755AE0`) and from `WM_PAINT`'s wait (`0x722DEF`). Requesters: `0x7571A0` (Reset: sets `+0x268C`, `+0x2694`, request 4, sleeps until done), `0x7573D0` (TestCooperativeLevel) |
| `0xE2D40C` | `sRender*` (vtable `0xD1B278`): `+0x22` **full screen** (config.ini `[DISPLAY] FullScreen`; read at `0x7219B9`; the item's getter `0x602C50`, registered at `0x71CD78` in section 8, DISPLAY), `+0x98` the `IDirect3DDevice9`, `+0xB8`/`+0xBC` the viewport, `+0x433E50`/`+0x433E54` the resolution (the back buffer), `+0x433E94` the display change to apply (1 full screen changed, 4 the parameters and window again; `0x7236E4` clears it), `+0x447DE8` full screen allowed (1 from `0x7219A8`) |
| `0x724560` | `sRender::setFullScreen(bool)` (our name; the FullScreen item's setter, `ret 4`): if it changes, asks `TestCooperativeLevel` through `0x7573D0` (waits for the main thread: never call it there), recomputes the viewport, sets `+0x22` and `+0x433E94` (`\|= 4`, `\|= 1`, clears 2 when going full screen) |
| `0x723270` | The display change (our name), called by the frame loop at `0x755DFE` while `+0x433E94 != 0`: finds a display mode for the resolution (`0x721550`; none → `+0x22 = 0`), builds the present parameters (`D3DFMT_A8R8G8B8`, one back buffer of the resolution, `D3DSWAPEFFECT_DISCARD`, `Windowed = !+0x22`, the mode's refresh rate when full screen), keeps the windowed rects when going full screen (`0x7233B5`), `Reset` through `0x7571A0` (`0x723547`), then the window: full screen `SetWindowLongA(GWL_STYLE, WS_POPUP)` and `SetWindowPos(HWND_NOTOPMOST, 0, 0, SM_CXSCREEN, SM_CYSCREEN, SWP_FRAMECHANGED \| SWP_SHOWWINDOW)`, windowed the style `sApp +0x140` and the kept rect (`0x7235B1`); then waits while `TestCooperativeLevel` says `D3DERR_DEVICELOST` (`0x7236A5`). The exe's only callers of `SetWindowPos` (IAT `0xCB1358`) are here |
| `0x8088F2` | `sMouse::move`'s cursor (`0x8087F0`, only while `sApp +0x2551`): `GetCursorPos`, `ScreenToClient` (`0x808953`, the exe's only call; IAT `0xCB12CC`), then scaled from `GetClientRect` to the resolution when windowed; **with `sRender +0x22` set the client area is taken as the resolution** (no scaling). `0x8086D8`: `ClipCursor` to the client area |
| `0x5F5CF0` | `sGameKeyboard::move` (vtable `0xCE45E8 + 0x18`): calls `sKeyboard::move` (`0x807A40`) at `0x5F5CF9`, then clears the mouse buttons (VK 1, 2, 4) while `sMouse +0x20/+0x24` is off the picture |
| `0x807A40` | `sKeyboard::move`: `+0x140` old = `+0x120` on, on from DirectInput (`updateState 0x807E10`, only while `sApp +0x2551` and `+0xA00`), `+0x160` trigger, `+0x180` release, `+0x1A0` changed, `+0x1C0` repeat (timers `+0x1E0 + 8·vk`, timing `+0x9E0`/`+0x9E4`) |
| `sMain` (`*0xE2D904`) `+0x28310` | **The Steam overlay is open**: set by the `GameOverlayActivated_t` callback (`SteamAPI_RegisterCallback(…, 331)` at `0x67AF68`, handler `0x67BD50`). `sGamePause` opens the pause menu when it is set (`0x6017E1`) and its state 2 waits for it to clear; the title (`0x5ED490`) holds too. Not the window's focus (that is `sApp +0x2551`) |
## Co-op addresses by loader class (Jan 28 2025)

Since 15 Dec 2026 (branch `t3/coop-layout`) the co-op code reaches the exe through these `game/` and `mt/` classes (`src/loader/src/`), not raw addresses. The field offsets are in each header's `///< +0x...` comments; the rules are on [Loader Code Layout](Loader-Code-Layout.md). The hook sites, vtable slots and patch bytes are still in `enhanced/coop/` (see [Loader Code Layout#co-op-notes](Loader-Code-Layout.md#co-op-notes)).

| Header | `@address` tags |
|---|---|
| `game/area/aGame.h` | `vtable 0xCB5968 aGame` |
| `game/area/aInGameStart.h` | `vtable 0xCB5A68 aInGameStart`, `0xDCBFE4 DTI` |
| `game/area/aTitle.h` | `vtable 0xCB5DA0 aTitle`, `0xDCC140 DTI` |
| `game/arrange/sArrange.h` | `0x40FB10 alloc`, `0x40FE40 enemyNode`, `0x40FFC0 findNode`, `0x410070 find`, `0x410BB0 spawnUnit`, `0xDCF2E4 sSpawnFlags`, `0xDCC010 instance` |
| `game/chara/cCharaResource.h` | `vtable +0x18 type` |
| `game/chara/enemy/uEnemy10.h` | `vtable 0xCBDCD8 uEnemy10` |
| `game/chara/enemy/uEnemy47.h` | `vtable 0xCC3710 uEnemy47`, `0x4C05F0 subMotion`, `0x4C0C80 hitTest`, `0x4C21E0 update`, `0x4C2D20 spitMachine`, `0xCC36A0 sSoundStart`, `0xD84C58 sSoundEvents` |
| `game/chara/enemy/uEnemyBase.h` | `vtable 0xCC3A60 uEnemyBase`, `0x4C8B80 hitEffect`, `vtable +0x8C damage`, `vtable +0xFC setAction` |
| `game/chara/player/sPlayer.h` | `vtable 0xCC98BC sPlayer`, `0x4ECC30 swapPlayer`, `0x4ECCF0 refresh`, `0x4ECDF0 setTeamMode`, `0x96CD30 getPartner`, `0xDCBF3C instance` |
| `game/chara/player/think/cPlayerThink.h` | `vtable 0xCCBBE8 cPlayerThink`, `0x4FB2A0 changeState`, `0x4F7E30 subThink`, `0x5077E0 think` |
| `game/chara/player/uPlayerBase.h` | `vtable 0xCCFD10 uPlayerBase`, `0x509730 playMotion`, `0x50D870 setWeapon`, `0x512050 clearStatus`, `0x512570 damage`, `0x517340 setGrabPhase`, `vtable +0x88 hit` |
| `game/chara/sGameChara.h` | `0x51F460 deleteUnit`, `0x51FED0 unitOfSlot`, `0xDCC0D0 instance` |
| `game/chara/uCharaBase.h` | `0x41EFD0 motionEnded`, `0x521A00 alive`, `0x521AC0 setMotion`, `0x521B00 setMotionLayer`, `0x521D20 shapeOverlap`, `0x522AF0 charId`, `0x526490 getScene`, `0x528760 pushOut`, `0x528EC0 clearCollision`, `0x528EE0 setCollision`, `0x71AC90 setYaw`, `vtable +0xA4 update`, `vtable +0xB0 applyResource`, `0xDCF33C sMotionFlags` |
| `game/collision/sEventCollision.h` | `vtable 0xCD1A3C sEventCollision`, `0x53F7A0 followCamera`, `0xDCE9DC instance` |
| `game/flag/sFlag.h` | `vtable 0xCD9184 sFlag`, `0x59BD50 setFlag`, `0x59C320 setEnemyFlag`, `0x59CD20 setFlagRaw`, `0xDCC014 instance` |
| `game/gui/GuiSound.h` | `0x5EECC0 playGuiSound` |
| `game/gui/dialog/sDialog.h` | `0x5A7130 close`, `0x5A74D0 result`, `0x5A77F0 open`, `0x5A78F0 openYesNo`, `0xDCBEA0 instance` |
| `game/gui/message/sGUIMessage.h` | `0xE2DAA4 instance` |
| `game/gui/save/uGUISave.h` | `vtable 0xCE07E0 uGUISave`, `0x5D2A70 update` |
| `game/gui/submenu/sSubMenu.h` | `0xDCEBD0 instance` |
| `game/gui/title/uGUITitle.h` | `vtable 0xCE2A08 uGUITitle`, `0x881860 playSequence`, `0x5EAB80 createPrompt`, `0x5EB280 intro`, `0x5EBAD0 update`, `0x5EDA00 toTitle` |
| `game/item/sItem.h` | `vtable 0xCC6D78 sItem`, `0x4DB4C0 addItem`, `0x4DB6B0 reload`, `0x4DB910 removeItem`, `0x4DB9C0 useAmmo`, `0x4DD580 weaponOf`, `0xDCBF44 instance` |
| `game/item/sItemPut.h` | `0x4DE500 put`, `0x4DE730 pickup`, `0xDCE0A8 instance` |
| `game/item/uItem.h` | `vtable 0xCC7CE0 uItem` |
| `game/pad/cPlayerPad.h` | `vtable 0xCE55E0 cPlayerPad`, `vtable +0x44 action`, `vtable +0x48 actionPressed`, `vtable +0x4C changeCharacterPressed`, `vtable +0x88 mapPressed`, `vtable +0x8C inventoryPressed`, `0xDD10E8 ButtonMasks` (16 Dec 2026: `cPadControl`, `cKeyControl`, the held button) |
| `game/pad/sGamePad.h` | `0x600630 getPlayerInput`, `0xE2D7C8 instance` |
| `game/room/sRoomControl.h` | `vtable 0xCE75D8 sRoomControl`, `0x60E290 startCamera`, `0x60F710 startCaption`, `0x610E00 requestPhase`, `0xDCBEB4 instance` |
| `game/save/cSaveManager.h` | `0x6127D0 applySlot`, `0x612AD0 opCreate`, `0x612C40 opDelete`, `0x613080 opSave`, `0x6136D0 capture` |
| `game/save/sSaveManager.h` | `0xDCC018 instance` |
| `game/scene/sSceneInfo.h` | `vtable 0xCE83A4 sSceneInfo`, `0x618C10 setCameraCut`, `0x619E30 addChara`, `0x61B100 removeChara`, `0x61D460 storeScenes`, `0x61DDE0 teardownScene`, `0xDCBF40 instance` |
| `game/script/sTrigger.h` | `0x57CC10 argSize`, `0x57CCC0 readArgs`, `0x569270 opCheckBgChange`, `0x56AC60 opTimeAttackEnd`, `0x56FDD0 opSubDelete`, `0x577970 opSetEnemyFlag`, `0x57F800 start`, `0x57F840 running`, `0x57FD70 record`, `0xCD57D8 sOps`, `0xD97368 sConditions`, `0xDCBEBC instance` |
| `game/state/sGameState.h` | `0x59D530 restore`, `0xA885B0 flags`, `0xA891F0 setMode`, `0xDCBE9C instance` |
| `game/system/sAccountManager.h` | `0x402550 isBusy` |
| `game/system/sGameOver.h` | `0x5ADCA0 start`, `0xDCE11C instance` |
| `game/system/sGamePause.h` | `0x600FF0 openMenu` |
| `game/unit/sGameUnit.h` | `vtable 0xCF3BE0 sGameUnit`, `0x652CE0 setPauseMode`, `0xE2D434 instance` |
| `game/unit/uGameModel.h` | `0x6534F0 setHideReason` |
| `mt/sApp.h` | `0xE2D82C instance` |
| `mt/sArea.h` | `vtable +0x28 changeArea`, `0xE2D8C0 instance` |
| `mt/sKeyboard.h` | `0xE2E148 instance` (16 Dec 2026) |
| `mt/sMain.h` | `0xE2D904 instance` |
| `mt/sSound.h` | `0x643490 refreshBgm`, `0x644740 playSe`, `0xDD20A0 instance` |

## Co-op research addresses (Jan 28 2025 static analysis)

Static only, from [#139](https://github.com/biorand/re0/issues/139). Details, tables and what is inferred: [Co-op](Co-op.md).

| Address / Offset | What |
|---|---|
| `0x5177E0` | `uPlayer::swapThink(this, other, attach)`: swaps the think `unique_ptr` at unit `+0x67B8` (getter `0x533930`); `0x4FC7A0` swaps think state back, `0x4FB290` sets `think+0x04` owner |
| `0x4EB980` | `sPlayer::swapSlots`: swaps `mCharPlayer[0]` (`+0x20`) and `[1]` (`+0x30`); getters controlled `0x4EC780`, partner `0x96CD30` |
| `0xCCBBE8` / `0xCC99B8` | `cPlayerThink` (DTI `0xDCEBAC`, size `0xD0`) / `cPlayerSubThink` (DTI `0xDCEB7C`, size `0x1A0`) vtables; input getter at vtable `+0x50` (`0x4F9F10` channel 0, `0x4F4BE0` channel 1) |
| `0x600630` | `sGamePad::getPlayerInput(channel)`: `+0xC24 + channel*8`, dummy `+0xC34` when input is off; channels built by `0x600AB0`, `0x600C50` |
| `0x526B30` | `uCharaBase` move (vtable `+0x20`): non-player charas outside the current scene return early when game-state flags bit 14 is set; ends with the per-type update (vtable `+0xA4`) |
| `0x61A2B0` / `0x61D7F0` | `sSceneInfo::getCurrentScene` / `setCurrentScene`; scenes `cScene*[4]` at `sSceneInfo+0x2DC70` |
| `0x6534F0` | `uGameModel::setHideReason(bit, visible)` (`+0xFC8` mask → `cUnit+0x0C` `0x4000`) |
| `*0xE2D434` | `sGameUnit*`: move lines at `+0x28` (stride `0x18`: flags, head), line count `+0x620`; pause-mode mask `+0x33D8D0`; `setPauseMode(mode, on)` `0x652CE0`, `isPauseMode` `0x652BC0`, line update `0x652BE0`; mode line masks `0xDB5EF0` (14 × 8 bytes) |
| `0x8FB300` | `uCharaBase::getMoveLine` → `9` (all players and enemies) |
| `0x51FA40` / `0x726EC0` | `sGameChara::create(type, id, flags)` / `sUnit::add(line, unit)` |
| `0x60BF20` / `0x60C030` | `cRoomPhaseSubScreen` enter (pause modes 7, 8) / update; leave turns them off at `0x60C5B4` |
| `0x684D90` / `0x684CF0` / `0xE2CCB0` | `MtRandom::next` (xorshift128) / `seed` / the global RNG state |
| `0x6136D0` / `0x6127D0` | `cSaveManager` capture slot (game → record, no disk) / apply slot (file mirror → game) |
| `0x59BA30`/`0x59B9A0`, `0x59D4A0`/`0x59D400`, `0x4DDDD0`/`0x4DDCE0`, `0x4ECBB0`/`0x4ECA20`, `0x404340`/`0x403430` | Save/load serialisers: `sFlag`, `sGameState`, `sItem`, `sPlayer`, `*0xDCBF38` |
| `0x521AC0`, `0x521B00` | `uCharaBase` motion setters *(inferred)* |
| `0x571890`, `0x56E180`, `0x5714C0`, `0x56F180` | Opcodes `Demo_Start`, `PlayMovie`, `EventExec`, `GameOver` |
| `0xCE5100` / `0xD1E7B8` | `sGameNetwork` / `sNetwork` vtables (MT network layer, no P2P transport in this exe) |
| `0xCCFDB4` / `0xCCF644` | Rebecca / Billy vtable slot `+0xA4` (per-type update `0x513190` / `0x51B680`), reached from `jmp [eax+0xA4]` at `0x526D4E`; the puppet hook site ([Co-op#puppeting-the-player-static](Co-op.md#puppeting-the-player-static)) |
| `0x513190` | `uPlayerBase::update`: think `+0x14` at `0x513541`, `+0x18` at `0x51356D`, then move, collision `0x526DB0`, think `+0x40`; early-out path (motion and model only) when game-state flags bit 1 is set |
| `0x509730` | `uPlayerBase::setMotion(u32 motion, u32 flags, float interp, float startFrame)`, `ret 0x10`; bank search `0x509CD0` over `+0xEF4[16]`; `0x500 \| n` forces bank 5 |
| `0x521AC0` / `0x521B00` | Play packed motion on layer 0 `(packed, flags, interp, start)` `ret 0x10` / on layer n `(layer, packed, flags, interp, start)` `ret 0x14`; both `this += 0xFF8` → `0x4144D0` → model vtable `+0x6C` → `uModel::setMotion` `0x73EC00` |
| unit `+0x4A0 + n*0x140` | Motion layer n: `+0x04` u16 packed motion (layer 0: unit `+0x4A4`), `+0x44` interp left (`+0x4E4`), `+0x4C` frame (`+0x4EC`), `+0x54` last frame (`+0x4F4`), `+0x5C` speed (`+0x4FC`) |
| `0x5286C0` / `0x73E990` | vtable `+0x7C` motion advance / `uModel::updateMotion`; `0x71ACE0` local matrix from `+0x40` pos and `+0x50` quat |
| `0x50D870` / `0x517250` | `setWeapon(itemId)` (`+0x6950`, loads the weapon model) / `setAimDir` (`+0x6954`), both `ret 4` |
| `0x50A810` | `uPlayerBase::checkCondition()`: the condition for `+0x68BC`, 0 Fine, 1 Caution (life under 100, or poisoned), 2 Danger (life under 40). `uPlayerBase`'s update stores it every frame (`0x5132E9`) |
| `0x50A710` | `uPlayerBase::updateCondition()` (our name), `__thiscall(unit)`: stores `checkCondition()` in `+0x68BC` and calls `cPlayerThink::changeCondition` `0x4F8960` (that condition's motions). The inventory calls it when a heal changed the condition (`0x5D789D`) |
| `0x50E1D0` | `uPlayerBase::getPlayerMaxLife()`: 150 for chara ids 1..3 (Rebecca), else 250 |
| `0x4FB2A0` | `cPlayerThink::changeState(state, sub, step)`, `ret 0xC`; state `+0x08` (0 move, 1 weapon, 2 damage, 3 death), sub `+0x0C`, step `+0x10`; table `0xD8A6F0` (`{fn0 = vtable +0x14, fn1 = vtable +0x18}` per sub) |
| `0x4ECDA0` / `0x4ECE00` / `0x50F980` | `sPlayer::setControlled` (new `cPlayerThink`, ctor `0x4F8010`) / `setPartner` (new `cPlayerSubThink`, ctor `0x4F3540`) / `uPlayerBase::setThink` |
| `0xCE55E0` | Composed pad input vtable (`+0x04` pad scheme `0xCE52F8`/`0xCE5388`, `+0x08` keymap `0xCE54C0`); slots `+0x4C` change character, `+0x50` partner command, `+0x5C` aim, `+0x88` map, `+0x8C` inventory, `+0x38` camera-relative move vector; default keys `0xCE5468` |
| `0x60935F` / `0x609527` | `cRoomPhaseMain` change-character / partner-command branches (`je` to skip); phase push `0x60A340(9)` at `0x6093DA`, team toggle `0x4EBD50` at `0x609587` |
| `0xCE6854` / `0x607100` | `cRoomPhaseChange` vtable / update (`swapPlayer(0)` at `0x607304`) |
| `0x5E6000` | Inventory switch character (`swapPlayer` at `0x5E6162`), `ret 4`; team buttons `0x5E1BB3`, `0x5E9255` |
| `0x5FB240` | `sPlayer::getTeamMode` (`+0x40`) |
| `0x619E30` / `0x61ED50` / `0x61E920` | `sSceneInfo::addChara(scene, unit)` `ret 8` / `cScene::placeAtEntry(unit, entry, slot)` `ret 0xC` (table `scene+0x9AA4`, `0x18` per slot) / `placePartner` |
| `0x5294E0` / `0x5175F0` | Unit scene `+0xFF4` raw set / vtable `+0xD4` set (with attached units) |
| `0x512570` | `uPlayerBase::damage(attacker, hitPos, group, index, u32)` vtable `+0x88`, `ret 0x14`; reaction table `0xD8D6F8` (`{kind, motionFront, motionBack, speed}`, kinds 17..19 fatal); `0x528EF0` `+0x8C` wrapper |
| `0x517340` | `setGrabPhase` (`+0x69CC`), called by enemy code during grabs; attacker `+0x68FC` (`0x5176F0`) |
| `0x4F82C7` / `0x4FD010` | `think->die()` thunk (damage subs 17..19) / instant kill (life 0, state 3 sub 4) |
| `0x5ADCA0` | `startGameOver(uUnit*, reason)` `ret 8`, `this = *0xDCE11C` → phase `0xE` |
| `0x4F4E80` | `cPlayerSubThink::getSubThinkParam`: with no target given it takes the unit's (`0x50E400`, unit `+0x68FC`, the last attacker; `0x512570` onHit stores it, null too) and asserts `target != nullptr` (`cPlayerSubThink.cpp:1867`, line `0x74B`). Read unchecked by the escape (routine 4, `0x4EEB50`) and fight (routine 5, `0x4EF350`) of the 21-routine SubThinkTable at `0xD89988` (think `+0xD0` routine, `+0xD4` step, `+0xFC` counter) ([Co-op#robustness-two-game-asserts-the-resync-leftovers-a-resync-audit-branch-t3coop-robust](Co-op.md#robustness-two-game-asserts-the-resync-leftovers-a-resync-audit-branch-t3coop-robust)) |
| `0x4FADD0` | `cPlayerThink` owner check: asserts `(mOwner) && (mOwner->getThink()==this)` (`cPlayerThink.cpp:1022`); a second Billy (pl0f T4's respawn without `SubDelete`) trips it |
| `0x4ECC30` / `0x4ECCF0` | `sPlayer::playerChange(mode)` (1 Rebecca, 2 Billy; swaps the units' thinks through `0x5177E0`, no repositioning) / `resetAfterChg` (each unit's vtable `+0x104`: Billy `0x51B940`, Rebecca `0x516400`, the think's `+0x2C`) |

### Co-op shared state, enemies and story (Jan 28 2025 static analysis)

Static only (#139 M2, M5, M6). Details: [Co-op#shared-state-static](Co-op.md#shared-state-static), [Co-op#enemies-static](Co-op.md#enemies-static), [Co-op#story-hooks-static](Co-op.md#story-hooks-static).

| Address / Offset | What |
|---|---|
| `0x59BD50` / `0x59BA50` / `0x59C050` / `0x59C730` / `0x59C980` / `0x59CD20` | `sFlag` writers: `setFlag(id, val)` `ret 8` (side effects for `0x312..0x411` enemy spawn/despawn, `0x412..0x611` effects, `0x712..0x811` display), effect variant, set-with-param, enemy-only, `setBits(id, count, bits)`, raw bit (no side effects) |
| `0x59B980` / `0x59B920` / `0x59C320` | `sFlag` clear all / `getBits(id, count)` / `SetEnemyFlag` worker (loads arcs, then `0x59C730`) |
| `0x2C8..0x2CE`, `0x2D2..0x2F0` | Flags for maps (`0x8F..0x95`) and files (`0x95..0xB3`) obtained; `0x5D7440`, `0x4DD7D0` set, `0x4DC490` clear |
| `*0xDCBEBC + 0x58` / `+0x34` / `+0x5C` | Script manager: room local flags (u32) / `Param` slots (u16) / item id for item-use probes; threads at `+0x114` (8 × `0x88`) |
| `0x4DC8B0` / `0x4DC8E0` / `0x4DCA00` | `sItem::getBag(charId)` (`+0x20` Rebecca, `+0x60` Billy) / controlled bag / partner bag |
| `0x4DB910`, `0x4DAF30`, `0x4DB270`, `0x4DB8E0`, `0x4DB9C0`, `0x4DB6B0`, `0x4DBBE0` | `Bag` remove item, set slot, clear slot, set count, use ammo (weapon fire), reload, use recovery item |
| `0x4DDDD0` / `0x4DDCE0` | `sItem` save / load (`0x7C` bytes: 2 × `0x3C` bag + `+0xA0/+0xA1`) |
| `0x5E1D10` | Inventory exchange and drop (bag writes, `sItemPut::put`) |
| `0x4DE730` | Pickup removes the floor item: `(this unused, uItem*)` `ret 4`; record `type = 0`, or frees the node of a dropped item |
| `0x4DE500` | Drop: `sItemPut::put(Item*, float* pos, float* rot)`; new `uItem` + free `sArrange` node (`0x40FB10`), saved with `0x412C30` |
| `0x5E66D0`, `0x5D8040`, `0x5D75D0` | Pickup flow (result, remove, `addItem`) |
| `0x40FD70` / `0x40FE10` / `0x40FDD0` / `0x40FFC0` / `0x412060` / `0x4129A0` | `sArrange` record(slot) / first(room) / next(slot) / find(room, type, id) / free node / sort room list |
| `0x412C30` | `sArrange::saveRoomOnExit(unit)` `ret 4`: unit → record (type, id, pos, rot, then vtable `+0x94`; 1 → `removed`, 2 → free node). Called per chara by `teardownScene` (`0x61D2C0` callback `0x61D510`) and by the capture |
| record `+0x39` / `+0x3C` / `+0x40` / `+0x41` / `+0x50` | `sArrange` runtime fields: removed / enemy HP or item amount / HP valid (`0xFF`) / saved / enemy variant |
| `0x613C90` / `0x405460` | `applySlot` (`0x6127D0(sSaveManager+0x24)`) / `aInGameStart` mode 1 (load) |
| `0x5313B0` | `sWeapon::hit(target, attacker, hitPos*, float dist, weaponId, skip)` `ret 0x18`: builds `HitInfo` (`0x18`: level, weapon, extra1, extra2, attacker, skip) and calls `target->vtable[+0x8C]` |
| `0x52F520`, `0x52FD10`, `0x530A50` | Player hit-scan shots → `0x5313B0` |
| `0xD90B38` / `0x531750` | `WeaponDataTable` (`0x20` per weapon id `0..0x18`) / getter |
| `0x4200C0` | `uEnemy10::damage` (vtable `+0x8C`) `(attacker, hitPos*, HitInfo*)` `ret 0xC` |
| `0x528EF0` / `0x528F50` | `uCharaBase` `+0x8C` (→ `+0x88`) / `+0x88` (→ `+0x8C` with skip, so a no-op unless overridden) |
| `0x4CBDB0` | Enemy vtable `+0x130`: record hit (attacker `+0x6860`, weapon `+0x6864`, crit roll, `+0x6A0C` bits) |
| `0x4CA650` → `0x4CA6A0` | Enemy damage amount (weapon table × `0x416F30`) |
| `0x4C81B0` / `0x417BF0` | Enemy death report (once, `+0x6A0C` `0x80000`) / kill stats |
| `0x4CC670` | Enemy `setAction(routine, sub, step, arg)` (vtable `+0xFC`), `+0x67A4..+0x67B0`; routines = vtable `+0x104..+0x114` (thunks `0xD7AB60`) |
| `0x4CC370` | Enemy play motion `(packed, flags, interp, start)` `ret 0x10` → `0x521AC0` |
| `0x4CB930`, `0x4CB4D0`, `0x4CB940`, `0x4CB950` / `0x4CBD90`, `0x4CC3C0` | Enemy flag tests `+0x6840`, `+0x6848`, `+0x684C`, `+0x6A0C` / set, assign `+0x6A0C` |
| `0x420F70`, `0x421B20` | Zombie update (vtable `+0xA4`) / target choice (nearer player in the room → `+0x6B80`) |
| `0x41E260`, `0x41EA80`, `0x41DB20`, `0x41EB70`, `0x41DCA0` | Zombie routines 0..4 (init, AI, damage, special, death) |
| `0x420CE0` / `0x420DB0` | Zombie vtable `+0x90` load from record / `+0x94` save to record |
| `0x4B05B0`, `0x4A6E80`, `0x4A7110`, `0x488F50` | Child spawns: Marcus `0x43` → `0x44`/`0x45`/`0x41`; `0x3A` → `0x3B` (via `0x51FA40`/`0x51FA20`, no arrange slot) |
| `0x57EA70` → `0x568270` | `evalRoomTriggers(current room)` from `cRoomPhaseMain` (`0x6097E7`); conditions `0xD97368` |
| `0x57F800` / `0x57F6F0` | Trigger fired `(room, index, type)` / start script thread |
| `0x567E90`, `0x568080` | Item-use trigger probes |

### Co-op, checked in game (Jan 28 2025)

Used by the co-op loader spike (`src/loader/src/enhanced/coop/coop.cpp`). Results: [Co-op#in-game-results-jan-28-2025](Co-op.md#in-game-results-jan-28-2025).

| Address / Offset | What |
|---|---|
| `0x4ECC30` | `sPlayer::swapPlayer(mode)` `ret 4`: `swapPlayer(2)` from the `cRoomPhaseMain` hook makes Billy the controlled character (camera, HUD, status screen, WASD follow) |
| `0x569869`, `0x58242B`, `0x5824E8`, `0x582964`, `0x5829E6`, `0x58404B`, `0x5840CD`, `0x5E6162`, `0x607304`, `0x60F115`, `0x60FC71` | The 11 `call swapPlayer` sites. In game: V (before the key patch) → `0x607304` (`cRoomPhaseChange`), inventory Change → `0x5E6162`, loading a save → `0x60F115` (`swapPlayer(1\|2)` by the arrange record) |
| `0x4ECCF0` | `__thiscall(sPlayer*)`: calls vtable `+0x104` on both units; `CharChange2` calls it after the swap |
| `0x53F7A0` / `*0xDCE9DC` | Camera follow `__thiscall(cam, cScene*, float* pos)` `ret 8` / its object; `CharChange2` calls it after a swap within one scene |
| `0x526490` | `uCharaBase::getScene` (`__thiscall`, returns unit `+0xFF4`) |
| `0x610E00` | `sRoomControl::requestPhase(phase)` `__thiscall` `ret 4`. `push 9` (Change) callers: `0x4FED48`, `0x50395E`, `0x57FCA8`, `0x5696F7` (`CharChange`), `0x56977C`; the V key uses `0x60A340(9)` at `0x6093DA` instead |
| `0x4ECDF0` | `setTeamMode` call sites: `0x512BFB`, `0x569EAB`, `0x569F2B`, `0x5737DA`, `0x59D084`, `0x5E1BB3` (inventory Team button, seen in game), `0x5E9255`, `0x60FCCB`, `0x61E43B` |
| `0x60935F`, `0x609527`, `0x5E6000` | Zap patches checked in game: V does nothing, E does nothing (see [Co-op](Co-op.md)) |
| `0xCC99CC` → `0x4F7E30` | `cPlayerSubThink` vtable (`0xCC99B8`) slot `+0x14`, the partner AI think, `__thiscall(think, unit)` `ret 4`. Called from `0x513190`. Skipping it leaves the partner inert, still drawn and animated |
| `0x521AC0` | Play packed motion on layer 0 `__thiscall(unit, packed, flags, float interp, float start)` `ret 0x10`. In game, Rebecca's packed ids played on Billy give the same action |
| unit `+0x4A4` / `+0x4EC` | Layer 0 packed motion (u16) / frame (float), read every frame for the state log |
| `*0xDCBE9C + 0x50` | Game-state flags (`0xA885B0`). Seen in game: `0` playing, `0x300` loading a save or door (room phase 4), `0x200` phase 9. Bit 14 never set |
| `*0xE2D434 + 0x33D8D0` | `sGameUnit` pause-mode mask (u32). `0` while playing |
| `0x6090D6`/`0x6090E5`, `0x609120`/`0x60912F`, `0x60924A`/`0x609259`, `0x6092D9`/`0x6092E8`, `0x6093E9`/`0x6093F8`, `0x609837`/`0x609846` | `cRoomPhaseMain::update` turns pause modes 7 and 8 on before requesting a phase; the phase's leave turns them off |
| `0x60BF30` / `0x60BF3F` | `cRoomPhaseSubScreen` enter `setPauseMode(7\|8, 1)`; called with `on = 0` it gives a non-pausing inventory |
| `*0xE2D82C + 0x20` | `sApp` run-in-background byte; setting it to 1 keeps an unfocused instance running |
| `0xCCFD98`, `0xCCF988`, `0xCCF628`, `0xCCFAD8` | Vtable slot `+0x88` (`uPlayerBase::damage` `0x512570`, `ret 0x14`) of Rebecca main/demo and Billy main/demo; returning 0 there for the puppet drops zombie hits (attacker vtable `0xCC5508`, group 0, index 0) |

### Co-op M1, checked in game (Jan 28 2025)

Used by the networked puppet (`src/loader/src/enhanced/coop/coop.cpp`, `partner=network`). Results: [Co-op#m1-networked-puppets](Co-op.md#m1-networked-puppets).

| Address / Offset | What |
|---|---|
| `0x421BFE`..`0x421C08` | Zombie (`uEnemy10`) update: `getScene(partner)` then `mov ecx, [eax+8]` with no NULL check. A partner with `scene == NULL` crashes here (access violation at `0x421C06`) as soon as the room has a zombie; so a puppet can't be parked with `vtable[+0xD4](NULL)` |
| `0x619E30` | `sSceneInfo::addChara(cScene*, unit)` `__thiscall` `ret 8`: puts the partner into the current scene (moves it out of the scene it stayed behind in). Players' vtable `+0x9C` and `+0xA0` (called by it) are empty (`0x9E2AC0`, `0x727270`); `+0x98` is the room-enter reset (`0x512080` Rebecca, `0x51B670` Billy) |
| `0x6534F0` | `uGameModel::setHideReason(u32 bit, bool visible)` `ret 8` (`this` = unit, mask at `+0xFC8`): bit 8 hides the puppet, bits 2 and 8 cleared shows it again (unit flags `0x00010C4A` hidden, `0x00014C4A` drawn) |
| `0x61DDE0` | `sSceneInfo::teardownScene(cScene*)` `__thiscall` `ret 4`, called by the transition at `0x61E4E5`. Clears the scene's in-use bit (`+0x04` bit 0) and leaves the object in its slot for the next load; used to free rooms the puppet left empty |
| `*0xDCBF40 + 0x2DC70` / `+0x20` | `sSceneInfo` scene slots `cScene*[4]` / current scene |
| `0x61E2C0` | Transition: all doors and warps around the Hall had flags `0x20001` |
| `0x521B00` | Play a packed motion on any layer `__thiscall(unit, layer, packed, flags, float interp, float start)` `ret 0x14`: layer 1 of the puppet |
| unit `+0x5E4` / `+0x62C` / `+0x4F4` / `+0x4FC` | Layer 1 packed motion / layer 1 frame / layer 0 last frame / layer 0 speed (sent in `PlayerState`) |
| `0x50D870` | `setWeapon(item)` `ret 4`: called on the puppet when the remote weapon changes (not triggered in the tests). Unit `+0x6950` read 3 (`we03`, Billy's handgun) for B's Billy and its puppet on A. Changing the bag's equipped slot (`0x4DB2F0`) and going through a door did not change `+0x6950`: the room-change `setWeapon` at `0x61E70E` re-applies the unit's own weapon (`0x50F740`), so a weapon change needs the inventory's Equip |

### Co-op M2, checked in game (Jan 28 2025)

Used by the shared-state glue (`src/loader/src/enhanced/coop/sync_glue.cpp`). Results: [Co-op#m2-shared-state](Co-op.md#m2-shared-state).

| Address / Offset | What |
|---|---|
| `0x401F50` | `fatalAssert(file, line, fmt, ...)` `__cdecl`: formats into a stack buffer, then writes `0x4D2` to address 0 (crash at `0x401F78`; nothing is logged). Starts `81 EC 80 03 00 00` |
| `0x618C10` / `0x618C94` | Camera setup `__thiscall(sSceneInfo*, u32 cut, bool)`: asserts `cut < 20` (`tsl/array.h:50`) at `0x618C94`. Hit when a save record is loaded with `aInGameStart` mode 1 straight from `aGame`, and at a demo's end with the controlled unit outside every camera zone (the Demo 26 crash, see [Co-op demo 26 crash](#co-op-demo-26-crash-guest-tr0f-join-checked-in-game-jan-28-2025)) |
| `0x5120B2` | In `0x512080` (player vtable `+0x98`, room-enter reset): `getScene(unit)+8` without a NULL check. Crashed a guest load whose record had the partner wearing a weapon its bag doesn't map to (re-equip `0x4DB430` → `setWeapon` `0x50D870` during `spawnUnit`) |
| `0x4DB430` / `0x4DB2F0` | `Bag::reequip()` = `Bag::equipSlot(bag+0x3C)`; `equipSlot` maps the item with `0x4DD580` and sets `+0x3C` |
| `0x4DD580` | `__thiscall(sItem*, i32 charId, i32 item)` → weapon id (the value at unit `+0x6950`, e.g. item 3 → 2, item 6 → 5) or −1 |
| `0x4ECBB0` / `0x4ECA20` | `sPlayer` save / load block: team mode `+0x40`, `+0x44`, `+0x48`, the Rebecca unit's vtable `+0x12C`/`+0x134` values, `+0x4C`, `+0x50`. No weapon, position or HP |
| `0x6127D0` | `cSaveManager::applySlot(slot)` `__thiscall` `ret 4`: mirror → slot record, then the six loaders. The title's Load Game op runs it after the disk read, and `aInGameStart` mode 1 (`0x405460`, through `0x613C90`) runs it again |
| `0x59D530` | `__thiscall(sGameState*, bool)` `ret 4`: the title's Load Game calls it with `record[+0x08] != 0` before `setMode(1)` |
| `0xA891F0` (`sGameState+0x74`) | Start mode, checked: 1 = load the slot `sSaveManager+0x24` (works from the title), 2 = New Game from a clear save (plays the intro text) |
| `0xDCC140` | `aTitle` DTI: `sArea::changeArea(0xDCC140)` from `aGame` goes to the title screen; a record load from there works |
| `0x61D460` | `sSceneInfo::storeScenes(1)` `__thiscall` `ret 4`: every in-use scene's units → `sArrange` (`0x61D2C0`), as a save does; used before a hand-off snapshot of a room still loaded |
| `0x40FB10` / `0x412060` | `sArrange::alloc(room)` (takes the head of `+0x24FA4`, links it into the room, record scale 100) / `free(slot)` (unlinks `0x412D90`, pushes the slot on `+0x24FA4` if < 1000, else `+0x24FA8`) |
| `sArrange+0x24FA4` / `+0x24FA8` / `+0x24FAC` | Free-list heads (i32 slot, −1 empty, linked through node `+0x00`) / number of `loctbl` slots = first dynamic slot (`0x410130`) |
| `0x410BB0` | `sArrange::spawnUnit(cScene*, slot, *0xDCF2E4)` `__thiscall` `ret 0xC`: returns the existing unit of that slot (`0x51FED0`) or creates it; skips type 0, `removed`, type `0x78`, and records whose enemy flag is clear. The unit's position is the record's (scene-relative): add scene `+0x20` |
| `0x4DE730` | Pickup `__thiscall(?, uItem*)` `ret 4` (callee pops; `ecx` unused). Call sites `0x5D85C6`, `0x5D8CB0`, `0x5E67A0`, `0x5E69B8` |
| `0x4DE500` | `sItemPut::put(Item*, float* pos, float* rot)` `ret 0xC`, returns the new `uItem*` (node already saved). Call sites `0x5E4B84` (inventory), `0x581B53` (script) |
| `uItem+0x67A0` / `+0xFF0` | Pointer to its `sItemPut` slot (`+4` item id, `+8` amount) / arrange slot (`0x526510` returns it) |
| `0x643490` | BGM refresh `__thiscall` with `ecx = *0xDD20A0` (`SetBGMFlag` op at `0x577E5C`) |
| `0x5ADCA0` | `startGameOver(uPlayer*, cause)` `__thiscall` `ret 8`, `ecx = *0xDCE11C`; returns at once if the room phase is already 14. Called by the player think (`0x5037F1`, `0x4FED6D`) |
| `*0xDCBEB4 + 0xCC` | `sRoomControl` current room phase (14 = `cRoomPhaseDead`) |

### Co-op M5, checked in game (Jan 28 2025)

Used by the enemy glue (`src/loader/src/enhanced/coop/enemy_glue.cpp`). Results: [Co-op#m5-enemies](Co-op.md#m5-enemies).

| Address / Offset | What |
|---|---|
| `0x4A01CD`, `0x4449A9`, `0x4CCC28`, `0x4BFFAD`, `0x4A01D5` | The five AI routine thunks (routines 0..4), 8 bytes each: `8B 01 FF A0 <0x104 + r*4>` (`mov eax,[ecx]; jmp [eax+disp]`). Routines take no stack argument (`ecx` = unit; the zombie update `0x420F70` calls `table[+0x67A4]()`). Patched with a `jmp` to a trampoline: skipping the routine leaves every other step of the update running |
| enemy vtable `+0x8C` | Damage entry `u32 __thiscall(unit, attacker, vec4* hitPos, HitInfo*)` `ret 0xC`, hooked in 35 class vtables (zombie `0x4200C0` in `0xCBDCD8`, `0xCC4F28..0xCC5970`, `0xCC5DD8..0xCC6530` step `0x178`; the others per [Enemy IDs](Enemy-IDs.md)). `HitInfo +0x14` (skip) set → nothing happens |
| enemy vtable `+0xFC` | `setAction(routine, sub, step, arg)` `ret 0x10`: step 0 re-inits the sub; used for a takeover |
| `0x512570` | `uPlayerBase::damage(attacker, vec4* hitPos, group, index, extra)` `ret 0x14`, returns a bool in `al` (the upper bytes of `eax` are garbage). The zombie bite: `group 0, index 0`; Marcus: `group 21, index 1/3`. A grab only proceeds when it returns true |
| `0x4FB2A0` | `changeState(think, state, sub, step)` `__thiscall` `ret 0xC`: leaves the old state (`0x4FA7F0`), enters the new (`0x4FA5B0`), writes think `+0x08/+0x0C/+0x10`. Used to fire/reload on the puppet `(1, 5|6, 0)` and to put its think state back after a forwarded hit |
| `0x4FD160` / `0x4FD370` | Player damage state (`pl_damage.inl`, think state 2): grab steps by phase. Crashed at `0x4FD370` (read `[0+8]`, from `0x513570`) on a puppet left in this state after the zombie let go |
| `0x517340` | `setGrabPhase(phase)` `__thiscall` `ret 4`: `unit+0x69CC = phase`. Zombie grab: phase 0 at the bite, 1 at the release |
| player `+0x68FC` | The enemy attacking (grabbing) this player |
| `0x4DB9C0` | `Bag::useAmmo(unit, n)` `__thiscall` `ret 8` → rounds left (`0xFFFF` infinite). 3 call sites (`E8` scan) |
| `0x4DB6B0` | `Bag::reload()` `__thiscall` → 1 if reloaded. 1 call site |
| `0x528EE0` / `0x528EC0` | `+0x16EC \|= bits` / `&= ~bits & 0x3FF`: bit 1 makes the puppet not solid (checked: the local player stands inside it) |
| enemy `+0x6810` | Velocity (`float[4]`); zeroed on puppets |
| `sArrange` node `+0x0C` | Record type = chara id of the unit with that arrange slot; enemies `0x10..0x6F` except `0x3B` |

### Co-op M6, checked in game (Jan 28 2025)

Used by the story glue (`src/loader/src/enhanced/coop/story_glue.cpp`). Results: [Co-op#m6-story](Co-op.md#m6-story).

| Address / Offset | What |
|---|---|
| `0x57F800` | Trigger start `__thiscall(sTrigger*, room, index, type)` `ret 0xC` → the script thread or 0. Called from `0x567F9C`, `0x56818E`, `0x56852B` (the three `E8` sites hooked). `room` is the scene's base room (`scene+8`) |
| `0x57F840` | `__thiscall(sTrigger*, room, index)` `ret 8` → the thread already running that trigger, or 0 |
| `0x57FD70` | `__thiscall(sTrigger*, room, index)` `ret 8` → trigger record: `+0` condition type, `+0x0C` subject |
| `*0xDCBEBC + 0x114` | 8 script threads, `0x88` each: `+0` active byte, `+4` room, `+8` script, `+0xC` pc, `+0x30` float result, `+0x34` i16 trigger index, `+0x38` op step (0 = first call) |
| `0xCD57D8` | Op table, 314 × 12 bytes `{cdecl int handler(thread*), arg signature, name}`. A handler returns 0 to run again next frame. The next op is at `pc + 2 + 0x57CC10(signature)`; `0x57CCC0(thread, out...)` reads the big-endian args |
| `0x571890` / `0x56E180` | `Demo_Start` (op `0xE3`) / `PlayMovie` (op `0xB7`, args `U2U1`). The handler returns 1 only after the demo/movie phase. Run on a private thread with the script `00 <op> <id hi> <id lo>`, it plays the event without its room script |
| ops `0x7E 0x7F 0x80 0x83 0x84 0x85 0x86 0x90 0x91 0x94 0xCE` | `CharChange`, `CharChangeNC`, `CharChange2`, `SubAreaCheck`, `TraceOff`, `TraceOn`, `TraceCheck`, `TimeAttack`, `TimeAttackEnd`, `SubMove`, `SubDelete`: the split ops hooked in the table |
| ops `0x3C 0x3F 0x79 0xBF` | `item_get`, `item_sub`, `Sub_GetItem`, `ItemPut`: skipped in a replayed script |
| `sGameState` (`*0xDCBE9C`) `+0x50` | Flags; bit `0x2` = player pause (set while a co-op event holds). `+0x54` is written only at `0x4052B5` (0) and `0x4FD143` (1, in `pl_damage`): not a cutscene skip flag |
| `0xCCBBE8 + 0x14` | `cPlayerThink` vtable slot → `0x5077E0` `__thiscall(think, unit)` `ret 4`: hooked so a spectator's unit is driven from the network |
| `sApp` (`*0xE2D82C`) `+0x2551` | Window focused (u8), checked by `sKeyboard::move` (`0x807A76`); the keyboard isn't read while 0 |
| condition `0x564620` (type 6) | Scene `+0x10` (the active camera cut) == p1 |
| condition `0x564D00` (type 12) | The room's p1-th enemy record (types `0x10..0x6F` except `0x3B`) is dead |
| condition `0x564200` / `0x564F40` (types 4 / 14) | The subject / either character is in b-zone p1 (`unit+0x16E0`); level-triggered |

### Co-op M6b, checked in game (Jan 28 2025)

Results: [Co-op#m6b-desync-after-the-join-direct-playback-splits-trades-pad-skip](Co-op.md#m6b-desync-after-the-join-direct-playback-splits-trades-pad-skip).

| Address / Offset | What |
|---|---|
| `0x569C30` (op `0x81` `PlayerCheck`) | Writes thread `+0x30` = 0.0 (controlled char id < 5, Rebecca) or 1.0 (Billy), advances the pc, returns 1. Hooked: in a thread whose `CharChange2`/`CharChange` was skipped by the co-op glue, the result is flipped |
| `0x57F800` → `0x57F6F0` | Trigger start: no thread if `0x57F840` finds one running; else the first free thread (`+0` = 0) of the 8 gets `+0`=1, `+4` = current room (`0x545760`), `+8` = room script (`0x9FF790`), `+0xC` = the trigger record's offset (`0x57D0D0(index)+4`), `+0x10..+0x2C`, `+0x30`, `+0x38`, `+0x54`, `+0x58`, `+0x84` = 0, `+0x34` = index, `+0x74` = `0xFFFF`. The co-op glue starts one this way after a direct playback and sets `+0xC` to the op past the event |
| `+0x6AB0` (zombie unit) | Variant, rolled 0..2 at the first spawn on each PC; saved in node record `+0x50` (node `+0x58`). A puppet now takes the owner's |
| `0x60A410` | `cRoomPhaseManager::setPhase(phase)`: asserts `phase >= 0 && phase < Phase::Num` (`cRoomPhaseManager.cpp:258`, 24 phases). Hit by a debug `WarpRoom` into tr0a during the brake time attack |
| `0x60A3D0` | `requestPhase(phase)` (writes `+0x18`; same assert at line 209) |
| `0x4FADD0` | `cPlayerThink` method: asserts `mOwner && mOwner->getThink() == this` (`cPlayerThink.cpp:1022`; `getThink` `0x533930`), then calls the owner's vtable `+0xC4` (motion `0x82`). Callers `0x4FA5B0`, `0x4F0700` (×2), `0x4F5610`, `0x502230` (×2). Hit after a mid-game spectate's swap back (pl0f T4) |
| `XInputGetState` (ordinal 2) hook | `debugmenu.cpp`; the co-op skip vote reads Start (`0x10`) / Back (`0x20`) there |

### Puppet weapons, collision and enemy puppets (static)

Static only. Details: [Co-op#puppet-weapons-static](Co-op.md#puppet-weapons-static), [Co-op#enemy-puppets-static](Co-op.md#enemy-puppets-static).

| Address / Offset | What |
|---|---|
| `0xD8AC98` | Think state 1 (weapon) rows `{fn0, fn1}`: sub 0/2 `0x506C50`/`0x503C60` raise and hold, 1 `0x507600`/`0x5057A0` aim direction, 3/4 turning, 5 `0x507230`/`0x504250` fire, 6 `0x507740`/think `+0x68` reload, 7/8 `0x506F80`/`0x503E70` Wesker charge |
| `0x4F8300` | Try to fire: fire pressed and ammo → `changeState(1, 5, 0)`; empty → reload (1, 6) or the dry-fire SE |
| `0x504250` | Fire dispatch by weapon category (`0x531CF0` = `WeaponDataTable[id]+0`): 0/5 `0x504320` launched/thrown, 1/2 `0x504770` guns, 3 think `+0x6C` `0x5050C0` automatic, 4 `0x504E50` melee; think `+0xA8` set: `0x505440` (Wesker) |
| `0x505900` | Reload (think `+0x68`): motion `0xA4`, bag `0x4DB6B0`, gun motion, SEs and casings at fixed frames |
| `0x509B30` | Unit vtable `+0xC4` `playAttachedMotion(slot, index, flags, float interp, float start)` `ret 0x14`; slot 3 = the weapon model (`+0x67D8 + slot*0x20`): the gun's own animation |
| `0x532BB0` | `sWeapon` SE `__thiscall(sWeapon* = *0xDCE0A4, unit, fxId 0x1E00..0x290C, float vol)` `ret 0xC`; flagged SEs set the scene noise bit `+0xB480 \|= 4` |
| `0x50CB40` | Muzzle flash `__thiscall(unit, u32 kind, float)` `ret 8`, only in the controlled player's scene |
| `0x530EC0` | `sWeapon` spawn `__thiscall(sWeapon*, unit, mtx*, mode)` `ret 0xC`: mode 0 projectile (chara `0x72`, kind `0x532A70(id, 0)`, shooter at `+0x67B4`, `getShooter` `0x533900`; the projectile is the hit's attacker), 1/2 casing / magazine (cosmetic, current scene only) |
| `0x50E490` | `__thiscall(unit, out, which)` `ret 8`: weapon matrix (0 muzzle, 1 ejection port) |
| `0x52F520` / `0x52FD10` | Gun hit-scan `__thiscall(sWeapon*, unit, skip)` `ret 8` / spread `(sWeapon*, unit, id, skip)` `ret 0xC`; `skip` goes to `0x5313B0` (no hit when set); no unit hit → wall impact effect, decal `0x55DE00`, ricochet `0x532880` |
| `0x52EF90` | Knife hit test `__thiscall(sWeapon*, unit, int)` `ret 8`: calls the target's `+0x88` directly |
| `0x530A50` | Wesker glare hit `__thiscall(sWeapon*, unit)` `ret 4` → `0x5313B0(..., 0x1B, 0)` |
| `0x4FA790` | `cPlayerThink` `+0x60`: shots-fired statistic (`cPlayerSubThink`: `0x415550` `ret 8`) |
| `0x4FAC40` | `cPlayerThink` `+0x3C`: pad rumble (`cPlayerSubThink`: `0x727270` `ret 4`) |
| `0x4DB9C0` | Bag: subtract ammo `__thiscall(bag, unit, n)` `ret 8`; bag = `0x50DC70(unit)` |
| `0x4DB6B0` | Bag: reload (rounds from the bag into the weapon) |
| `0x4DBBE0` | Recovery item use `(unit, item)` from the inventory (`0x5E329F`): heal table `0xCC697C`, poison table `0xCC69AC` |
| `0xCC9A08` | `cPlayerSubThink` vtable slot `+0x50` (`0x4F4BE0` = `getPlayerInput(1)`): puppet input hook point |
| `0x600630` | `getPlayerInput(ch)`: returns the dummy `+0xC34` while game-state flags `& 0x102` |
| `0x528760` | Chara-vs-chara push-out `bool __thiscall(unit, vec4* move)`, called at `0x527A53` in `0x526DB0`; skips units with `+0x16EC & 1`, off for `& 0x209` |
| `0x521D20` | Hit-shape overlap test (`0x526DB0` puts `pos` back on overlap); 0 for `+0x16EC & 1` |
| `+0x16EC` | Unit collision word: `1` not solid, `0x100`/`0x200` zombies don't attack, `0x8`/`0x200` own push-out off. Get `0x522B30`, `\|=` `0x528EE0`, `&= ~` `0x528EC0`, `=` `0x529260` |
| `scene+0xB480` | Per-frame noise bits: 4 gunshot (`0x4C8100`), 1/2 steps (`0x4C8140`), 8 weapon raised |
| `0x421B20` | Zombie target: nearer of `sPlayer+0x2C` / `+0x3C` in the same room; forced target `attrC & 6` has no NULL check |
| `0x96CD30` | `mov eax,[ecx+0x3C]; ret`: identical-code-folded getter (215 callers, also `sPlayer::getPartner`); don't hook |
| `0x4A01CD`, `0x4449A9`, `0x4CCC28`, `0x4BFFAD`, `0x4A01D5` | Enemy AI routine thunks 0..4 (`jmp [vtbl+0x104+r*4]`), shared by all 17 routine tables; hook point for enemy puppets |
| `0xD7AB60` `0xD7BFCC` `0xD7C6F8` `0xD7CEF0` `0xD80248` `0xD82408` `0xD82BD0` `0xD8607C` | Routine tables: zombie, crow, Plague Crawler, Hunter, Eliminator, leech, Marcus, Cerberus |
| `0xD7D588` | Lurker routine table (own routine 3/4: `0x44D890`, `0x44D8F0`) |
| `0x4C8B80` | `__thiscall(enemy, vec4* hitPos, int part, u32 weapon)`, `ret 0xC`: hit blood effect by weapon (12 classes) |
| `0x4C7490` | Enemy hit effect on the nearest joint (`0x55A800`) |
| `0x4256A0` | Zombie gore: `__thiscall(enemy, kind, int)`, 2 = head, 4 = body |
| `0x4C8730` | `__thiscall(unit, partHide, partShow)`: swap model parts in the mesh bits `unit+0x110` |
| `0x4CC220` / `0x421F70` | `attrA = x` / `attrA, attrC, attrD = a, c, d` |
| `0x4CBD90` / `0x4CBD20` | `state (+0x6A0C) \|=` / `&= ~` |
| `0x4CBDA0` / `0x4CBD40` / `0x4CB990` | `attrB (+0x6844) \|=` / `&= ~` / test |
| `0x4CB930` / `0x4CB4D0` / `0x4CB940` | test `attrA` / `attrC` / `attrD` |
| `0x4CBD50` | pose `+0x67C8 \|=` (`0x80` = zombie head gone) |
| `0x4CC370` / `0x4CC280` | Enemy setMotion (`0x521AC0` + speed reset) / the same, only if not already playing |
| `0x4CC6A0` | Copy the action `+0x67A4..+0x67B0` to `+0x67B4..+0x67C0` |
| `0x4C81B0` | Enemy death report (once, `state \|= 0x80000`) → `0x417BF0` stats |
| `0x403DA0`, `0x403C80`, `0x403FE0` | `sEnemy` death statistics, boss bits, kill-type stats (achievements through `0x520510`) |
| `0x41DCA0` | Zombie routine 4 (death) |
| `0x41EA80` | Zombie routine 1; sub tables `0xD7AB78` (checks) / `0xD7ABD8` (bodies) |
| `0x42AD10`, `0x42AEC0` | Zombie routine 1 sub 0 (idle), sub 1 (walk/chase) |
| `0x421B00` | Zombie walk motion from the variant `+0x6AB0` |
| `0x420CE0` / `0x420DB0` | Zombie `+0x90` load (HP and variant rolled on first spawn) / `+0x94` save (re-rolls the pose) |
| `0x410BB0` | `sArrange::spawnUnit(cScene*, u16 slot, u32 flags)` |
| `0x51FED0` | Live unit with an arrange slot, or 0 |
| `0x5295C0` | `setArrangeSlot` (`+0xFF0`) |
| `0x4A6E80`, `0x4A7110` | Marcus: create a `0x45` piece / a `0x41` leech |
| `0x4B0C40` | Marcus (`0x43`, leech form) update: creates missing `0x45` pieces, routine, advances its own and the body child's (`+0x6B0C`, type `0x44`) motion, `0x4AED90`, `0x4AE760` ([Co-op#m6d-plain-user-run-spectator-esc-leech-puppet](Co-op.md#m6d-plain-user-run-spectator-esc-leech-puppet)) |
| `0x4AED90` → `0x4A8CC0` | Marcus physics, then the leech pieces: one state machine per piece (`+0x6F90 + i*4`, 18 × u32), flags `+0x6AB8 + i*4`, matrices `+0x6B10 + i*0x40`. The states 5/6/7 are set by routine code (`0x4AA318`, `0x4AB820`, `0x4ABCD1`, `0x4ABD57`) |
| `0x4AE760` | Marcus visibility: hide reason 1 from `attrA` `0x8`/`0x2000`/`0x1000`, the body child's mesh bits from `attrA`, and each shown piece's rotation and position from its matrix |
| `0x73EED0` | `setMotionBank` `__thiscall(unit, rMotionList*, bank)`, `ret 8`: releases the old `+0xEF4[bank]` (`0x71C1E0`), takes a reference to the new one (`0x71BE40`), and marks the layers that use that bank. The leech-form Marcus's body has bank 0 on the owner and none on a puppet's PC ([Co-op#m6e-leech-form-marcus-pieces-not-visible-yet](Co-op.md#m6e-leech-form-marcus-pieces-not-visible-yet)) |
| `0x653560` → `0x73E650`, `0x73EC00` | Unit setMotion (vtable `+0x6C`, reached by `0x521AC0` → `0x4144D0` through `unit+0xFF8`): on layer 0 it refuses a motion whose bank `+0xEF4[(m >> 8) & 0xF]` is null (`0x73E650`). `0x73EC00` sets the layer at `+0x4A0 + layer*0x140` and refuses (motion `0xFFFF`) when the unit has no model (`+0xF0`) |
| `0x4CC280` / `0x4CC370` | Enemy `setMotion(packed, flags, interp, start)` (motion speed 1 or 0, then `0x521AC0`); `0x4CC370` is a variant with the same arguments *(inferred)*. Marcus calls both on the body child `+0x6B0C` too |
| `0x51F570` | `sGameChara::bindResource(chara, 0, key*)` (`this` = `*0xDCC0D0`), from `create` `0x51FA40`: the map entry's resource (`+0x5C0`, key `(type, id)` → node `+0x18`), else the first dependency (`+0x5C8`..`+0x5CC`) whose vtable `+0x18` type and `+0x1AE0` id match the unit's type and `+0xFE8` id → unit vtable `+0xB0(res)`. Then `0x645790(type)` / `0x647E60` for enemy types ([Co-op#m7-leech-form-marcus-visible-game-over-split-4](Co-op.md#m7-leech-form-marcus-visible-game-over-split-4)) |
| `0x5203D0` | `sGameChara::requestSet(type, id, arg)` `ret 0xC`: creates the resource (DTI `0x81000000 \| type`, `+0x14(id, arg)`), and on its first creation each dependency (`res +0x1AD4` begin/end, `(type, id)` pairs) through `0x5206B0`, which pushes it into the dependency vector (`0x520510`) |
| `0x520850` / `0x51F7F0` | Release one resource set `(type, id)` and the dependencies no other set holds / release the sets the room's arrange doesn't need (from `sSceneInfo::transition`) |
| `0x5291A0` | Unit vtable `+0xB0` `applyResource(res)` (Marcus's body `0x44` and pieces `0x45`): model `res+0x630` → vtable `+0x54` (`0x739260`, `setModel`), motion lists `res+0xC60 + i*0x108` (6) → `0x73EED0`, `res+0x1290` → `+0x6790`; each only when loaded (`+0x50` bit 0). Called once at creation: a chara made before its resource is loaded keeps `+0xF0` null |
| `0x739260` | `uModel::setModel(rModel*)` (vtable `+0x54`): returns if `+0xF0` is already it, else rebuilds the joint and layer buffers and sets `+0xF0` |
| `0x5ADCA0` call sites | `0x48278E`, `0x4FED6D`, `0x5037F1`, `0x503A31`, `0x503B98` (player think deaths), `0x56F264` (`GameOver` op), `0x57FD50`, `0x65DD58` (up-cut) |
| `0x56F180` | Op `0xC0` `GameOver(U4 who, S4, S4 cause)`: `who` `0x20000` the controlled player, `0x30000` the partner; starts the game over at once (no condition of its own: the trigger's condition decides) |
| `0x5653C0` | Trigger condition 18 (TimeAttack expiry): while the room phase isn't 5 (and game-state flags bit 4 and `0x652BC0(0)` are clear), decrements the timer `*0xDCBEBC + 0x2C` (when ≥ 0) and fires when it reaches 0 (then sets −1.0). The train rooms' T0 (`GameOver 0x20000, -1, 1`) and sh1e/sh1f T0 (`Demo_Start 63`, `GameOver 0x30000, -1, 2`) use it |
| `0x56AB70` / `0x56AC60` | Ops `0x90` `TimeAttack(n, k)` (starts the timer `*0xDCBEBC + 0x2C` = n only when it's stopped, `+0x64` = k) / `0x91` `TimeAttackEnd` (timer = −1.0; a null thread doesn't advance) |
| `0x57AFD0` / `0x57B3C0` / `0x57B480` | Ops `0x56` `UpCutStart` (room phase 7, `0x65E480`: sUpCut `*0xDCBFD0` `+0x20` = the thread, `+0x28` id, `+0x8AC` proc) / `0x58` `UpCutProc(id)` (sUpCut `+0x38` = id, thread `+0x30` = −1.0f, waits until the proc writes a result: tr00 T2's brake panel: 0.0 cancel, 1.0 solved, 2.0 *(inferred from the script's branches)* wrong; `RegRes` reads it as a float) / `0x59` `UpCutWorkSet(i, v)` (sUpCut `+0x3A + i*2`) |
| `0x576850` / `0x5768A0` | Ops `0x0D` `gosub` / `0x0E` `ret`. Thread call stack: return pc at `+0x3C + depth*4` (the gosub's own pc; `ret` goes past it), depth `+0x54`, per level `+0x58 + d*4` and `+0x74 + d*2`. A `ret` at depth 0 reads `+0x38` (the step) as the pc and runs the script from its start |
| `+0x6810` | Enemy velocity (vec4), used by the collision move |
| `+0x1004` | Motion speed (`cMotionCtrl` at `+0xFF8`, `+0x0C`) |
| `+0x110` | Model part visibility bits |
| `DAT_00DCE4E0 = 3`, `DAT_00DCE4E4 = 0xC0` | State bits set on death (initialised at `0xC88950`, `0xC888C0`) |

### Co-op trigger audit: EventProc and scene display (static)

Static only. Decisions: [Co-op#unsure-triggers-decoded-static](Co-op.md#unsure-triggers-decoded-static).

| Address / Offset | What |
|---|---|
| `0x56ACE0` → `0x583260` | `op_EventProc(id)`: `this` = `*0xDCBEBC`, jump table `0x5834D8` (ids 0..46; 17 and 18 unused) |
| `0x585640` | `EventProc 19`: once per period of the script manager's `+0x2C` timer, SE `0xA2B` and `0xA08` (`0x644940`), then `0x50CA20` on the controlled unit |
| `0x50CA20` | uPlayer: frees the effect handle at `+0x6A30` (`0x55D350`) and starts a short effect (`0x55ABA0`, update `0x50FAB0` blinks draw bit `0x800` of the effect and deletes it after a time) |
| `0x582310` | `EventProc 33`: partner in room 65, flag `0xB2` clear and `0xB9` set, not motion `0x73` → `swapPlayer(0)`, `PlayerEventStart 4`, script manager `+0x698` = partner `+0x6950` (`0x50F740`), `swapPlayer(0)` |
| `0x583F90` | `EventProc 34`: partner in room 10, flag `0x6F`, not motion `0x71` → swap, `PlayerEventStart 1`, swap; tr0a objects `0x28`/`0x29` to the end of motion 2 |
| `0x582870` | `EventProc 35`: partner in room 164, flag `0x11D` or `0x11E`, not motion `0x78` → swap, `PlayerEventStart 8`, swap |
| `0x57EDA0` → `0x57EC70(id, flag)` | `EventProc 39`: current room's object `(0x70, id)` for ids `0x92`/`0x93`, rotation `(0, 0, v·k)` (`0x719F20`), v = 4-bit flag value at `0x1A8`/`0x1AC` (`0x59B920(flag, 4)`, multi-bit read) |
| `0x4F9A20` | `cPlayerThink` vtable `+0x48`: n = 1 / 4 / 8 → owner motion `0x71` / `0x73` / `0x78` (`0x509730`, uPlayer setMotion), think state 15 |
| `0x526490` | uPlayer `+0xFF4`: its scene (scene `+8` = room id) |
| `0x4ECCF0` | `sPlayer` refresh after a swap: both units' vtable `+0x104` |
| `0x51FED0` | `sGameChara`: the unit of an arrange node (scans 90 slots for `0x526510() == node`) |
| `0x581FE0` / `0x57EE10` | Script ops: save the subject's (`0x20000`/`0x30000`) `+0x6950` in script manager `+0x698` / r0 = 1.0 if it differs now |
| `0x56FC90` / `0x56FBD0` | `scene_disp_on` / `scene_disp_off`: clear / set game-state bit `0x40` (`sGameState+0x50`); `_off` also `0x645070(0, 4)` in room 11 when thread `+0x34` = 6. `0x571F60` also sets it |
| bit `0x40` of `sGameState+0x50` | Scene display off. Read by `0x566F70` (condition type 37: the tick timer at script manager `+0x30` doesn't count down), `0x63B620` (draw, vtable `0xCE9934`), `0x654D70`, `0x646E30` (rooms 156/164), `0x5BF1D0` (UI) and `0x608A70` (pointer at `0xCE6BB8`, next to `cRoomPhaseMain`) |
| `0x5675C0` | Condition type 41: this PC's current scene's room ≠ script manager `+0xAC` (one character in the scene) or `+0xAE` (both) |
| `0x564410` | Condition type 5: the subject is in this room and not in zone p1 (level-triggered, like type 4 `0x564200`) |
| `0x577F50` | `SetLocalFlag n, v`: bit n of `*0xDCBEBC + 0x58` |

### Co-op M8, checked in game (Jan 28 2025)

Countdown timer, room phases and the script ops of [Co-op#m8-shared-countdown-timer-split-4s-skipped-ops-either-character-zones-split-8](Co-op.md#m8-shared-countdown-timer-split-4s-skipped-ops-either-character-zones-split-8).

| Address / Offset | What |
|---|---|
| `*0xDCBEBC + 0x2C` / `+0x64` | TimeAttack timer: f32 ticks (30 a second, −1.0 stopped) / mode (1 = not drawn by the HUD `0x5BF070`) |
| `0xD973B0` | Condition table entry 18 (`0xD97368 + 18*4`) → `0x5653C0`, `cdecl(room, record)` → `al`. Hooked by co-op: the guest swallows its firing |
| `0x5653C0` | Cond 18 runs in `cRoomPhaseMain`'s update, so the timer doesn't count down while this PC's player is in a message (phase 2), the inventory (5) or the map (11) (in game). Its decrement uses `0xCB49DC` (1.0f), `0xCBDF68` (30.0f) and `sMain`'s fps and delta |
| `0x65D3E0` | Up-cut panel update: counts the timer down too. At 0, in rooms below `0x24` it calls startGameOver (call site `0x65DD58`), else it sets the timer to 1.0 |
| `0x5BF070` | HUD timer draw (nothing drawn when mode `+0x64` = 1). `0x5BF1D0` skips it while game-state bit `0x40` is set *(inferred)* |
| `0xE2D904` | `sMain*`: `+0x38` f32 fps, `+0x68` f32 frame delta (frames) |
| `0x610E00` | `requestPhase(2)` from the `mes` / `mesSel` ops: a script message is room phase 2 |
| `0x564200` / `0x564410` | Conditions 4 / 5: pure reads of the record's subject `+0x0C` (`0x10000` any, `0x20000` controlled, `0x30000` partner) and the unit's cached b-zone `+0x16E0`. Co-op evaluates pl0d T7/T8 and sh0e T12/T13 (+ bgchange variants) for both characters by setting `+0x0C` around the call |
| `0x577220` / `0x5772F0` | Ops `0x1F` `ParamFlagMB n` (param slot n → flags) / `0x20` `FlagParamMB n` (flags → slot at script manager `+0x34 + n*2`) |
| `0x577C00` / `0x577DC0` | Ops `0x2B` `SetEffectFlag n` (flag `0x412 + n`) / `0x2D` `SetBGMFlag n` (flag `0x812 + n`, then the BGM refresh `0x643490`) |
| `0x56C620` | Op `0x9E` `PlayerPause` (game-state bits `0x2` / `0x4000`; the event's end clears them) |
| `0x572E70` / `0x572EF0` | Ops `0xF2` `BgSePause` (sets game-state bit `0x800`) / `0xF3` `BgSeContinue` (clears it) |
| `0x571F60` | Op `0xE5` `UpCutEndDoff`: closes the up-cut (and sets the scene-display-off bit `0x40`) |

### Co-op M9, checked in game (Jan 28 2025)

Splits 5–7 and 11, the timer in menus and saving: [Co-op#m9-splits-5-6-7-and-11-timer-edge-cases-saving](Co-op.md#m9-splits-5-6-7-and-11-timer-edge-cases-saving).

| Address / Offset | What |
|---|---|
| `0x59C320` | `__thiscall(sFlag, id, value)` → `bool`, `ret 8`: the enemy-flag setter of the script's `SetEnemyFlag` (op `0x27`, `0x577970`). Multi-frame: it loads the enemy's chara resources first (state at `sFlag + 0x13C`) and returns 1 once the flag is set and the enemy spawned. `0x59C680` tells whether a load is needed; `0x59C730` sets the flag and spawns. `setFlag` (`0x59BD50`) spawns at once, without the resources |
| `0x4861C0` (from `0x487F8E`) | Centurion motion event lookup: indexes the 20-entry table `0xD809B8` by the unit's motion (`+0x4A4`). It read past the table for motion `0xFFFF` (crash at `0x4862DD`) |
| `0x583260` | `EventProc` dispatcher (ops `0x92` `EventProc` `0x56ACE0`, `0x93` `EventProcWait` `0x56AD80`). 23 → `0x583ED0` (true when the Queen Leech, type `0x47`, has HP < 2); 24 → `0x583990` (the partner's motion `0x75`, the pl18 valve); 31 → `0x57D780` (Billy's map: `requestPhase(11)`); 44 → `0x57FE40` (Rebecca into dm05 scene `0x5B`, dm02 unloaded with `0x61DEE0(0x58)`, Billy's scene made current) |
| `*0xDCBEB4 + 0xB8` | `sRoomControl`'s phase manager: `+0xCC` current phase, `+0xD0` pending, `+0xD4 + 4n` stack, `+0xF4` depth. `requestPhase` `0x610E00` → `0x60A340` pushes; `0x610DF0` → `0x60A330` pops. Phases: 2 message, 4 door, 5 inventory, 6 save, 7 up-cut, 9 room change, 10 demo, 11 map, 12 movie, 13 event, 14 dead |
| `0x56CBE0` / `0x56CD10` | Ops `0xA5` `EventPhaseIn` (push 13) / `0xA6` `EventPhaseOut` (pop) |
| `0x5ADCA0` | startGameOver, `__thiscall(*0xDCE11C, unit, type)`, `ret 8` (the `GameOver` op `0x56F180` calls it; types 6 and 2 are the time-up fades). Called while the inventory was open, it crashed at `0x522AF0` (from `0x4DC917`, the subscreen) |
| `0x618C10` / `0x61AB90` | Camera cut set (asserts when the cut is above 19) / scene reset (sets the cut to −1). A player teleported outside every camera zone at a demo's end hit the assert |
| `0xCC3710` | Queen Leech (type `0x47`) vtable. Its update doesn't use the five routine thunks, so the enemy puppet doesn't drive it. M10 hooks the update slot instead; see [Co-op M10](#co-op-m10-checked-in-game-jan-28-2025) |
| `0x57A9D0` | Op `0x51` `save_point id`: "There is a typewriter", the Ink Ribbon (`0x37`) check, *Record data?*, then `sSaveManager + 0x28` = id and `requestPhase(6)`. `id | 0x80` is the Box mode's item box |
| `0x613080` / `0x6136D0` / `0x8B3280` | `cSaveManager_opSave` / fill slot n (`+n*0x1C850`) from this PC's state (game state `0x59D4A0`, flags `0x59BA30`, `sArrange`, items `0x4DDDD0`, player `0x4ECBB0`, then a copy to the file mirror at `+0x23A7C8`) / write the save file |

### Co-op M10, checked in game (Jan 28 2025)

| Address | What |
|---|---|
| `0xCC3710` `+0xA4` → `0x4C21E0` | Queen Leech (type `0x47`) update. While routine `+0x67A4` is 1 it calls `0x4C43B0` and then the sub table `0xD85338` (16 subs); with routine 0 it only runs timers, effects, sounds and the motion. Co-op hooks this vtable slot |
| `0x4C43B0` | Queen Leech target pick. It reads valve flags `0x17A`..`0x17D` into flags bits `0x8000`..`0x40000`, goes for Rebecca while `+0x6A5C > 100` (Billy's damage) and back to Billy when a valve flag is set |
| `0x4C1540` | Fills `+0x6A10` (Billy's unit) and `+0x6A14` (Rebecca's unit) |
| `0x4C17B0` | Queen Leech damage entry. Never takes HP below 1; with flags bit `0x40` hits only add to `+0x6A5C` |
| `0x4C2D20` | Spit attack machine: mode `+0x6AA0`, step `+0x6AA4`, timer `+0x6A78`, layer-1 motions `0x11`..`0x16`. Returns early while `+0x6A10`/`+0x6A14` are null. Projectiles hit a player through its `+0x88` (group `0x19`), then `0x516760(0x77)` (think `+0x3C`, rumble only) |
| `0x4C56F0` | Queen Leech motion set `__thiscall(?, index, frame, …)`: motion index `+0x6A24`, frame `+0x6A20`, then the sound event index `+0x6A48` is moved past the events before that frame (tables `0xCC36A0` index → `0xD84C58` 8-byte entries, frame first) |
| Queen Leech `+0x6A18` / `+0x6A1C` / `+0x6A24` / `+0x6A48` / `+0x6A5C` / `+0x6AAC + i*0x10` | Flags / target unit / motion index / sound event index / damage taken from Billy / sub-model idle timers (random, 6 sub-models) |
| `0x583ED0` | EventProc 23: waits for the Queen Leech's HP < 2 (pl18 T2) |
| `0x583990` | EventProc 24: waits for the partner to play motion `0x75`, then cuts the camera to her (`0x582E60` sets bit `0x4000` through `0x512E90`). The partner getter call at `0x5839D5` (→ `0x96CD30`) is patched in co-op to return Rebecca's unit on either PC |
| `0x57F1A0` | EventProc 29: the end of the game (after Movie 35), then the staff roll (area 8 phase 16) |
| `0x4F1520` | `cPlayerSubThink` valve job (mode `0x12`, set by `PlayerEventStart 6`). Stand points (room x, z, facing a, wheel #): (421.615, 1956.454, π, 0), (217.712, 571.806, −π/2, 3), (2279.074, 1946.187, π/2, 1), (123.692, 1323.769, −π/2, 2); scene offset `(0, 2700, −7350)`. Wheel = n-th arrange record `(0x70, 0x5D)` in room `0xA5`, found with `0x410070` then `0x51FED0`. Flags 377 (started) and 378 + n (valve n done) |
| `0xD8A6F0` | Player think state table (8-byte entries); state `(0, 0xE)` has both handlers null (the valve turn) |
| `0x4FB2A0` | Player think `changeState(state, sub, ?, ?)` |
| `0x509730` | Player motion set `(motion, interp, …)`; the valve turn is `0x75` (frames 0–280, repeat from 100), SE `0xF524` at frame 40 through `0x644740` (`ecx = *0xDD20A0`), the wheel plays its motion 1 (`0x41EFD0`) in frames 35–90 and from 215 |
| `0x50E0A0` | Player motion id compare: `+0x4A4 & 0xFF` (the field holds the bank in its high byte, e.g. `0x175`) |
| `0x5175C0` / `0x516600` | Set / clear the held object at player `+0x6A00` |
| `0x528EE0` / `0x528EC0` | Set / clear unit bits (`0x200` = solid) |
| `0x600630(*0xE2D7C8, 0)` vtable `+0x48` | Pad: Action pressed this frame (what the trigger scanner reads) |
| `0x59C320` | Enemy flag set with resource load. Keeps one load state for all callers in `sFlag + 0x13C` (0 idle, 1 loading); in state 1, once loads finish it sets the flag of the id it is called with (`0x59C730`). Co-op serializes it with op `0x27` |
| `0xCD57D8 + 0x27*12` → `0x577970` | Script op `0x27` `SetEnemyFlag` (calls `0x59C320`; returns 0 to run again next frame) |

### Co-op M11, checked in game (Jan 28 2025)

| Address | What |
|---|---|
| `*0xDCC018 + 0x20` (`cSaveManager`) `+0x04` / `+0x08` / `+0x0C` / `+0x10` / `+0xA0`,`+0xA4` / `+0x23A7C8` | Op (1..6) / step (1 begin, 2 wait, 0 done) / result (0 ok; 5 = not this Steam user's file) / slot (0..19, `0x15` whole file, `0x18` all slots) / the save header's owner SteamID (filled when the file is read; 0 on a PC that never read it) / file mirror |
| `0x6133D0` | Op dispatch: calls op 1 `0x612AD0` at `0x6133E0`, op 2 `0x612C40` at `0x6133E8`, ops 3/4 `0x613080` at `0x6133F0`, op 5 `0x612E30` at `0x6133F8`, op 6 `0x612D20` at `0x613400`. Co-op hooks the first three on the guest (refused like the owner check: result 5, step 0) |
| `0x612AD0` | Op 1: a new save file. All 20 slots are blanked and the mirror is copied, then the file is written (`0x8B3280` at `0x612C18`) |
| `0x612C40` | Op 2: **deletes** the save file: `0x8B3170` → `0x8B35C0`, `ISteamRemoteStorage` vtable `+0xC` `FileDelete` (corrected in M12; M11 said it writes) |
| `0x612600` | `opSave`'s owner check: `SteamUser()->GetSteamID()` == `+0xA0/+0xA4`. False → result 5, no write |
| `0x613CB0` / `0x613CC0` | `requestSave` / `requestCopySave`: `mov ecx, [ecx+0x20]`, then `jmp 0x6134C0` / `0x613500`. Callers: `0x5C7E42` (options, slot `0x15`), `0x5D16C7` (start-up file creation), `0x5D1EE7`/`0x5D1F6A`/`0x5D1EB8` (the save list worker `0x5D1D00`) |
| `0x5D1D00` | Save list worker: step 7 requests the slot (copy if `sGameState+0x5C == 1`), step 8 waits; a nonzero result shows *Failed to save game.* then *Cancel save?*; on success step 9 also writes `0x15` |
| `0x5CF220` / `0x5CF4C0` | Results phase (room phase 17, after the staff roll's phase 16): screen setup / update (`__fastcall`, called only from `0x60B7C6`, returns 1 when done; the caller then increments the counter at `0x59CEC0()` and pops the phase with `0x60A330`, back to room phase 6, the Save Game list). Screens `+0x08` results (`0x5CFA60`), `+0x0C` mode unlocks (`0x5CF730`), `+0x10` weapon unlocks (`0x5D10D0`, vtable `0xCE0640`), `+0x14` clear save (`0x5D0360`, vtable `0xCE0500`). Step `+0x18`: 2/3/4 start the save screen (`0x5D0BA0`: screen `+0x264` = 1) and go to 5; 5 waits; 6 done |
| `0xCB5C54` (`aResult`) | Same four screens (setup `0x407750` requests room phase `0x11`; update `0x4079C0`, step `+0x30`), but **not used** after the campaign's ending: its update didn't run (M11) |
| `0xCB5CCC` `+0x1C` → `0x407C70` | The area active after the ending (labelled `aStaffRoll` above): its update just runs `sRoomControl` (vtable `+0x18`), so the staff roll, the results and the clear save are room phases 16, 17 and 6 |
| `0xCBD01C` | `sPlayer` character slot (`+0x20`, `+0x30`: 0x10 bytes, unit at `+0x0C`) is a tracked reference: `swapSlots` `0x4EB980` unregisters / registers it through `0x771C80` (registry), `0x771BE0`, `0x771C40`. A deleted unit leaves the slot one frame after `0x51F460` (unit vtable `+0x3C`) |

### Co-op M12, checked in game (Jan 28 2025)

| Address | What |
|---|---|
| `0x5D2B20` / DTI `0xDD0974` (`uGUISave`) / vtable `0xCE07E0` | The Save Game / Load Game screen (`ui\13_save\save`). Its update is vtable `+0x20` (slot `0xCE0800` → `0x5D2A70`): `0x5EFB50`, then while `+0x254` is set it runs a page by mode `+0x3E8` (step `+0x3EC`) |
| `0x5D2A70` pages | 1 `0x5D31D0` setup (resource by `sSaveManager +0x28`: save point `0x0C` = the clear save; `+0x3C4` 1 = load), 2 `0x5D3400` fade in, 3 `0x5D2E00` first page (→ 4 the list, or → 10), 4 `0x5D42B0`, 5 `0x5D3FA0`, 6 `0x5D3C00` save worker (`0x5D1D00`), 7 `0x5D3520` load page, 8 `0x5D36F0` confirm menu, 9 `0x5D3010` *Return to title screen without saving?* (`0x5A78F0(0x11, 0xF, …)`; Yes → 10, No → 4), 10 `0x5D3100` fade out (then 11 when `+0x3E4` is set, else 12 = close), 11 `0x5D3B50` to the title (`DAT_00DCC130 = 1`, `sArea` vtable `+0x28` `changeArea(0xDCC140)`) |
| `uGUISave +0x3E4` (u8) | "Go to the title": set by the cancel answers (3 / 9); read by page 10. Co-op sets it on the guest with page 10 at page 3 step 0 of the clear save |
| `*0xDCC018 + 0x28` (u8) | `sSaveManager` save point of the current save screen; `0x0C` = the clear save after the ending |
| `0x5EBAD0` | Title update: state `+0x27C`. 0x14 `0x5EBF20` waits for the boot read (op 6): result 0 → 0x19, 3 (no file) → 0x15, 4/5/other → error messages. 0x15 `0x5EAB80` *Create save data?* (`0x5A78F0(0x11, 1, …)`), 0x16 `0x5EC2F0` its answer (Yes → 0x17, No → `0x5A7130`, `0x881860(+0x360: 0x0B, 0)`, state 6), 0x17 `0x5EAA40` requests op 1 (`0x613BE0`), 0x18 `0x5EC110` waits: 0 → *created* message, else *Failed to create save data* (`0x5A77F0(0x11, 0xD, …)`) → state 6. The switch reaches 0x15 by a tail `jmp 0x5EAB80` at `0x5EBBE9` |
| `0x612D20` | Op 6 (the boot read): `0x8B34A0` reads the file; no file or busy (8) → result 3; a file whose header owner isn't this Steam user → 5 |
| `0x613080` slot `0x15` | The options save: `0x6139F0`, then the header `+0x23A718`, then `0x8B3280` writes **the whole file** from the mirror. So a guest's options save would rewrite every slot from its own mirror; it stays refused |
| Queen Leech vtable `0xCC3710` `+0xC4` → `0x4C05F0` | Sub-model motion `__thiscall(unit, layer < 7, motion, a3, float interp, a5)`, `ret 0x14`: `0x521A50` → `0x4144D0` on the slot `unit + 0x6C18 + layer*0x20` (`+0x00` the sub-model unit; layers 1–5 used). The update's idle loop (`0x4C296D`) calls it per layer when the counter `+0x6AAC + layer*0x10` goes below 0: motion `rand % 3`, `a3 = *0xDCF33C`, interp 5.0; new counter 30–90 frames (layer 0: 30/60/90, or 60/120 for motion 2) |
| Queen Leech vtable `+0x100` → `0x4C0C80` | Spit glob hit test `__thiscall(ql, player, float* pos, float radius)` → hit part or −1, `ret 0xC` (ECX unused) |
| `0x4C2D20` | Queen Leech spit machine `__fastcall(unit)`, called from the update; returns at once unless both players (`+0x6A10`, `+0x6A14`) are set. State `+0x6AA0` (0 idle: picks layer-1 motion `0x12 + rand % 3`; 2 range check by `0x521BD0`, `0x4CC0D0(2|6, 1)`, `0x4C1170`), sub `+0x6AA4` (attack: 0 mouth motion `0x11`, 1 wait, 2 spawn: effects 2/3, SE `0x1D19`, four globs, 3..5), timer `+0x6A78`. `0x4C1170`: motion index `+0x6A24` is 0–3, 9, 10, 0xD, 0x10 or 0x19. Glob records `+0x6B10 + i*0x40`: `+0x00`/`+0x04` the two effects, `+0x10` velocity (gravity each frame), `+0x20` last position, `+0x30` frame counter mod 4 (hit test every 4th frame, then the player's `+0x88` with the Queen Leech as attacker and `0x516760(0x77)`); a ground hit (`0x5426E0`) or the end of `+0x29C` bursts it (effect 4, SE `0x1D1B`) |
| Marcus `0x43` update `0x4B0C40` (vtable `0xCC25D8 +0xA4`) | After the routine (`0xD82BD0[+0x67A4]`): motion advance (vtable `+0x7C`, `+0x48`, `+0x64(2)`) on it and its body (`+0x6B0C`), `pos -= +0xED0`, then `0x4AED90`: velocity `+0x6810` (gravity), move with collision `0x526DB0`, `0x5264E0`, transform (`+0x4C`), the body takes the parent's position, the pieces `0x4A8CC0`, then `0x4AE760` |
| unit `+0x16EC` bit `0x8` | No push between the unit and the characters. A leech-form Marcus has it while it grabs (sub 10, body motion `0x15`); the collision move `0x526DB0` reads bits `0x2`, `0x4`, `0x10`, `0x20`, `0x40`, `0x80` itself, not `0x8`. Set / cleared with `0x528EE0` / `0x528EC0` |


### Co-op M14, checked in game (Jan 28 2025)

| Address | What |
|---|---|
| `0x405140` | `aInGameStart` init: switches on the mode `sGameState +0x74` (getter `0x81BED0`, setter `0xA891F0`): 0 → `0x4057A0` new game, 1 → `0x405460` load, 2 → `0x406430`, 3 → `0x406180`. The opening movie (`mt00`) plays here, before `tr07.arc` loads |
| `0x5EBAD0` / title vtable `0xCE2A08` (update slot `0xCE2A28`) | Title update, switch on the state `title +0x27C`. Seen from boot: 3 and 5 (logos, attract demo), 6, 7 (*Press any key*), 0xE, 0x10, 0x14, 0x1F, 0x20 (main menu), 0x22 (difficulty), 0x2F, 0x31 (New Game starts) |
| `title +0x288` (i32) | Main menu cursor: 0 Load Game, 1 New Game, 2 Options, 3 Extras |
| `0x5EC810` (title state 0x22), `title +0x2A0` (i32) | Difficulty menu; cursor 0 Easy, 1 Normal, 2 Hard. Confirm writes `sGameState +0x34` (`0x59CEC0` = `sGameState +0x2C`, `+8`), then state 0x2E |
| `0x5ED170` (title state 0x31) | New Game: `0x59D530(sGameState, 0)`, `0xA891F0(0)` (mode), `sArea` `changeArea(0xDCBFE4)` (`aInGameStart` DTI). `0x5ED910` (state 0x39) is the same with `sGameState +0x34 = 1` and `0x59D530(…, 1)` |
| `0xC443CA` | Access violation (write to 0) when a new game is started over the title's attract movie; stack `0x8AA129` `0x8A7D49` `0x8A965B` `0x6F9E0F` (movie player) |
| `0x56AD80` | Script op `0x93` `EventProcWait(id)`: `0x583260(id)` (`EventProc` jump table `0x5834D8`); 0 → step `+0x38` = 1, wait; else pc on |
| `0x585820` | `EventProc 30`: for n = 0..2, `0x40FE40` the n-th enemy arrange node of the thread's room, `0x51FED0` its unit; returns 0 (wait) if one is alive by `0x521A00`. tr06 T9/T10 wait with it before Movie 8 |
| `0x40FE40` | `__thiscall(sArrange*, room, n)`: the n-th arrange node of the room whose type is 0x10–0x6F and not 0x3B (enemies), or −1. List head `sArrange +0x24CE8 + room*4`, nodes `+0x28 + i*0x5C` (`+0x00` next, `+0x0C` type) |
| `0x51FED0` | `__thiscall(sGameChara*, node)`: the unit whose arrange node (`0x526510`, `unit +0xFF0`) is `node`, or null |
| `0x521A00` | Enemy alive `__fastcall(unit)`: `!(unit+0x4A6 & 4)` (`0x73E980` on the motion `unit+0x4A0`) and the float `unit+0x1004` > 0 (vtable `+0xC8` = `0x5219F0` → `0x4146A0` on `unit+0xFF8`) |

### Co-op M15, checked in game (Jan 28 2025)

| Address | What |
|---|---|
| `0xCD57D8` | Script op table: 314 entries of 12 bytes (`handler`, `signature`, `name`). A hooked handler advances the pc itself (thread `+0x0C`); thread `+0x00` active byte, `+0x08` script, `+0x30` result (float), `+0x34` trigger, `+0x38` step |
| `0x5780B0` / `0x578320` / `0x578580` / `0x5787B0` / `0x578B20` / `0x570800` | Ops `0x31 mes`, `0x32 mesSel`, `0x33 mes_common` (*Use the key?* in door scripts), `0x34 mesSE`, `0x35 mes_commonSE`, `0xD5 mes_blend`: `requestPhase(2)` unless the room is in phase 7 (up-cut); the chosen row (1-based, 0 without a choice) to thread `+0x30` when the message closes |
| `0x568980` | Op `0x73 Sub`: opens the item-get / select sub-screen (`requestPhase(5)`, submenu 6 for a pickup) |
| `0x568B80` | Op `Sub_ReadyGet`: only prepares the sub-screen (`0x5D75D0`) |
| `0x568E30` | Op `0x78 Sub_GetResult`: the sub-screen's result (`0x5D74E0`) to thread `+0x30` |
| `0x57B3C0` | Op `0x58 UpCutProc`: waits while thread `+0x30` is −1 |
| `0x579010` / `0x5790D0` / `0x56FD10` | Ops `0x38 door`, `0x39 door_camera`, `0xCD door_no_fade_out`: take the script's controlled character through (zone doors such as tr0f T1, the stairs) |
| `0x5731A0` | Op `0xF6 PlayerDamage(U4 subject, F4, S4)` |
| `0x56B6E0` | Op `0x99 PlayerClimb(U4 subject, S4, F4)` (tr11 T3 after Movie 10: `PlayerClimb 0x20000, 8, 90`) |
| `0x57A9D0` | Op `0x51 save_point` |
| `0x601610` | `sGamePause` update: pause mode 3 (bit 3 of the mask at `[0xE2D434]+0x33D8D0`) follows game-state flags (`0xA885B0`) bit 15 (0x8000). Mode 3 is the system-error freeze (every move line but 30), not the pause menu, which is mode 6 (static analysis: [Co-op Steam Invites](Co-op-Steam-Invites.md#2-freezing-the-game)) |
| `0x4021E0` | State machine on `+0x2C`, called from `0x402585`: case 1 sets flags bit 0x8000, `0x661090`, `0x5A77F0(0xC, 3, 3, 0, 10, 1)`; case 2 waits for `0x5A74D0`; case 3 clears 0x8000, `0x5A9FB0` (fade), `sArea` vtable `+0x28` |
| `0x57F61F` | Crash in `EventProc 13` (both games) when tr0f T6 ran with flag 98 set by hand before Demo 2 (tr08 T11, flag 85) |
| `0x618C94` | `array.h:50` assert (stack `0x61DB59` `0x53F900` `0x60859B`) on the guest at the end of Demo 26. M15 blamed the warp (T6 starting before the guest followed); the real cause is the guest's unparked Billy outside every camera zone, see [Co-op demo 26 crash](#co-op-demo-26-crash-guest-tr0f-join-checked-in-game-jan-28-2025) |
| Room phases | 1 main, 2 message, 4 door, 5 sub-screen (inventory, item get), 7 up-cut, 11 map, 12 movie |
| Keys (keyboard) | F action, C inventory (toggle), Q map (Q/E zoom inside), Backspace closes the map. Esc in DirectInput state closes neither; the buffered Esc does |

### Co-op M16, checked in game (Jan 28 2025)

| Address | What |
|---|---|
| `0x60BF20` | `cRoomPhaseSubScreen` enter: pause modes 7 and 8 on, `0x6264F0(1)`, `0x8925D0(0)` / `0x605910(0)` (room control `+0x30` object flag `0x400`), `0x5D9030` (sub-menu open), state `+8` = 0 |
| `0x60C030` | `cRoomPhaseSubScreen` update: state 0 runs the sub-menu (vtable `+0x18`) until it is closed (`0x5D7E70`), then modes 7 and 8 off (`0x60C5B4`/`0x60C5C3`) and states 2/3 (fade, camera, pop): **the phase stays 5 for some frames after the sub-menu closed** |
| `0x60A530` / `0x60A680` | `cRoomPhaseMap` enter (modes 7, 8 on) / update: when the sub-menu closes, modes 7 and 8 off (`0x60A6E9`/`0x60A6F8`) and the phase pops in the same frame |
| `0x5D8040` | `sSubMenu` update (vtable `+0x18`), mode `+0x2C`: 0–5 opening, **6 the inventory** (waits for `0x5DC9A0`), **7** after a command (waits for the fade; result 1 → mode 8 its map, 2 → mode 9 its second command's screen, 3 → exit), 10 item get (`+0x30` = 6), **0xB → 0xC → 0xD (13) closed** |
| `0x5D7E70` | `sSubMenu` closed: `+0x2C == 13` |
| `0x5D9030` | `sSubMenu` open: mode 0 (mode 1 for an item get, `+0x30` = 6); loads `arc\ui\item_tex` |
| `*0xDCBEB4 + 0xD4` / `+ 0xF4` | Room phase stack (u32 × 8) / depth. Main: `[0, 15]`; the inventory or the map over main: `[0, 15, 1]` |
| `0xDAEEE0` | The room phase objects (one pointer per phase, `0xDD1658` …) |
| `0xD8D6F8` | `pl_damage.inl` hit table: per group 8 bytes (begin, end), entries of 16 bytes (damage type, motion, motion 2 or −1, f32 multiplier). Group 0: types 6, 9, 2, 1, 19, 9, 19; group 1: 1, 7, 7, 8, 17, 19; group 2: 5, 19; group 3: 1, 1, 1, 1, 8, 1, 1, 17, 19. **Type 6 = the zombie's bite** (group 0 index 0; the victim's think is 2/6 while held). `uPlayerBase::damage` (`0x512570`) sets think state (2, type, 0); types 4 and 0x10–0x13 skip its guard check |
| Types 1 and 2 | Don't take the last HP point (a hit at 1 HP left 1, in game) |
| `0x517C20` | Poison tick: −1 HP while HP > 1 (poison never kills) |
| `0x5037F1` | The `startGameOver` call when the player's death animation ends (in game: 4 s after the killing bite) |
| sGameState `+0x50` bit `0x8000` | Written by hand: pause mode 3 on (mask `0x8`), everything frozen, no menu shown (it is the system-error state of `0x4021E0`, not the pause menu) |
| `dinput8.dll` `EnhancedDebugState` `+0x38` / `+0x3C` | M16: menu state (0 none, 1 paused, 2 running, 3 closing) / enemy inbox size |

### Co-op #176 (Steam invites), checked in game (Jan 28 2025)

Details: [Co-op Steam Invites](Co-op-Steam-Invites.md#implementation-176).

| Address | What |
|---|---|
| `0x682680` | The game's `GameLobbyJoinRequested_t` (333) handler (MT lobby helper). Starts `56 8B 74 24 08`; the loader replaces it with a `jmp` and registers its own 333 callback |
| `0x5A77F0` / `0x5A78F0` / `0x5A7130` / `0x5A74D0` on `sDialog *0xDCBEA0` | Open (type 1 = status box), openYesNo, close, result (0 waiting, 1 Yes, 2 No). Draws in game, under game-state flag `0x8000`, and over the logos |
| `sDialog +0x20` (uGUIDialog) `+0x280` / `+0x290` / `+0x294` | open, message group, message id; `+0x29C → +0x260 → +0x1A8` the text's cached id (-1 = read again) |
| `sGUIMessage *0xE2DAA4` `+0x158 + g*4` / `+0x1A4 + g*4` | group `g`'s rGUIMessage (table `+0x98`, count `+0x88`) / its reference count (0 = not loaded). Group `0x11` ids 6-11, 23-26 are free |
| `0xA885B0` (`sGameState *0xDCBE9C`) | game-state flags pointer (`+0x50`): `0x8000` the full freeze, `0x10` play time stops. Under them the picture, players and play time stop; sound and a playing movie's sound go on |
| `0x652CE0` on `sGameUnit *0xE2D434` | `setPauseMode(mode, on)`; `(3, 1)` freezes in the same frame |
| `0x402550` at `0x610C1E`, `0x65DC0A` | "is busy" checks of `sRoomControl::move` and the up-cut timer (patched to true while frozen) |
| `0x600FF0` at `0x6017E1`, `0x601815` | `sGamePause` opens the pause menu (skipped while frozen) |
| `0x5EECC0` | play a system sound (`cdecl`, id); `0x805` the fail sound |
| `title +0x29C` | the idle timer's flags (1 running, 2 expired, 4 paused): 4 keeps the attract demo off |
| title states `0x24` / `0x25` | Load Game: `0x25` = Continue / Restart / Back (Continue highlighted on entry, `+0x2A0` = 0); Continue loads the profile's latest save at once |
| title states `0x08..0x10`, `0x1F` | the save notice (Enter), "Load successful" (Enter opens the main menu) |

### Co-op #176 M19 (closing, the session's end, Load Game in step, the start caption), checked in game (Jan 28 2025)

Details: [Co-op Steam Invites, M19](Co-op-Steam-Invites.md#m19-closing-the-game-the-sessions-end-load-game-in-step-the-start-caption).

| Address | What |
|---|---|
| `0xCB145C` | IAT slot of `steam_api.dll!SteamAPI_Shutdown`. The game calls it when it closes (the window's X too); the interfaces it frees must not be used after it. The loader hooks it to stop its network thread and leave its lobbies first |
| `0x60EA10` (`sRoomControl *0xDCBEB4`, state `+0x120`) | The room start's step machine (states 0..6), run until the first playable frame of a game start. State 0 calls `0x60F710` (at `0x60EA2F`), state 1 `0x60FCE0` (waits until the start caption is closed: `0x5D65B0` → `uGUIInGameMessage +0x284 == 7`), then the room plays. Seen: 1 while the caption is up, 6 after |
| `0x60F710` → `0x60F760` (`jmp` at `0x60F74C`; `0x60F8F0` when `[sGameState] +0xC == 2`) | Sets up the room's start (BGM, `0x6061F0`) and opens the start caption: `sGUIMessage::openTimed` `0x5D5080` at `0x60F8E0` with `(0, id = sRoomControl +0x138, 1, 8.0f, 2.0f)`; returns true. `0x5D5080` passes `(a1, a2, a3, a5)` to `uGUIInGameMessage 0x5BEE50`: `+0x288` = 1, `+0x290` = `+0x294` = 2.0 (the 8.0 is dropped) |
| `0x611090` | Sets the caption id (`sRoomControl +0x138`): New Game (`aInGameStart` mode 0, from `0x405ED1`) and mode 2 (`0x40645C`) `0x58` (commonmsg "The door to safety is shut…"); Load Game (`0x405710`) `0x59 + 0x61A520(room)` (a per-area caption); `0x60B2D3` `0x5F` |
| `uGUIInGameMessage` (`*(sGUIMessage *0xE2DAA4 +0x3B0)`), vtable `0xCDE668` | Phase `+0x284` (jump table `0x5BE838`): 0 the text types out (`0x5BDF44`; `+0x28C` counts frames; the layout `+0x2C0` reveals one letter at a time: `+0x194` letters shown, `+0x188` 1 while typing; 54 letters ≈ 7.2 s), 5 the full text held (`0x5BE790`: `+0x294` −= dt), 6 → 7 closed. At phase 5's end: `+0x2AF` ≠ 0 shows it again (phase 0); else, with `+0x2AC` = 1, `0x5BD980` hides the layouts and phase 6 follows. Not skippable in the game (Esc does nothing) |
| the caption's skip (loader) | Phase 0 or 5 → `+0x2AF` = 0, `+0x294` = 0.0f, `+0x284` = 5: the next update closes it; the room plays 0.15 s later instead of ~9 s. (Phase 5 with `+0x2AF` = 1 loops back to phase 0.) |
| `sSaveManager *0xDCC018 +0x24` | the slot `applySlot` (`0x613C90`) loads; at `aInGameStart` mode 1 it's the slot the title's Load Game chose (its record is in the save mirror `+0x23A7C8 + slot * 0x1C850`) |
| `0x522AF0` | the save function's capture (`0x6137E8` …) crashes there (null read) when called from the room start's step (state 0): no capture before the first playable frame |
| `0x57F61F` | a crash seen only in test instances after bot-forced flag changes (flag 85, see `Join-Fast2`); not related to closing |
| WM_CLOSE in the first ~2 s | the game (with or without the loader) ignores a close that early in its boot; it closes normally later |

### Co-op Demo 26 crash (guest, tr0f join), checked in game (Jan 28 2025)

The guest asserted at `tsl/array.h:50` from `0x618C94` at the end of Demo 26 (tr0f T6, Billy's join), after a skip and at the demo's natural end alike. Details: [Co-op, Demo 26 crash](Co-op.md#demo-26-crash-on-the-guest-tr0f-join).

| Address / Offset | What |
|---|---|
| `0x6081C0` | `cRoomPhaseEventDemo_update` (`__fastcall(phase*)`, state `+8`). State 1: `getOrLoadScene` of the demo's scene and `0x61D7F0` into it. State 2 (the demo is over, `0x5499E0`): if the controlled unit's scene (`0x526490`) isn't the current one (`0x61A2B0`), `0x61D7F0(unit's scene)`, `0x53F7A0(scene, unit+0x40)`, then `0x618C10(scene+0x10, 0)` at **`0x608596`** without checking that a cut was found. Then, unless game-state flags bit 7 is set, `0x618C10(current+0x10, 0)` again at **`0x60864F`** |
| `0x61D7F0` | `__thiscall(sSceneInfo*, cScene*)`: makes the scene current (`sSceneInfo+0x20`), sets its cut `+0x10` to −1, and sets a camera only if `0x53F7A0` finds a zone for the controlled unit (when that unit is in the scene) |
| `0x53F7A0` | Camera zone search `__thiscall(cam (unused), cScene*, float* pos)`, `ret 8`, returns `al`. Camera data: `ResourcePtr` at scene `+0x9908` (none: returns 0). With the scene's cut `+0x10` valid and its zone (`vt+0x24`, `vt+0x18`) still holding pos: returns 0, unchanged. Otherwise it tests every zone (`count = res+0x6C`, zone `i` = `[res+0x78][i]`, hit = zone `vt+0x1C(float seg[8], float* dist)`, a segment from pos to pos + `(*0xD92790..98)`) and sets `+0x10` to the nearest hit's index: returns 1 if it changed the cut. With `+0x10` set to −1 first it is a pure "is pos in a camera zone" test (the loader's `InCameraZone`, the cut put back afterwards) |
| scene `+0x10` | `i32` current camera cut (index into the `tsl::array<…, 20>` at `+0x38`, stride `0x140`); −1 after `0x61D7F0` until a zone is found |
| `0x56B4A0` | Op `0x98 ChPosSet(U4 subject, F4 x, F4 y, F4 z, F4 yaw)`: the position is relative to the **current** scene's translation (`0x61A2B0` `+0x20..+0x28`), not the unit's scene, so a unit parked in another room still gets the spot in the current room. tr0f T6 `@0x2E7`: `ChPosSet 0x30000, 6.77, 0, -1.81, 90` = world `(6877, 250, 181)` (Billy before Demo 26) |
| tr0f camera zones | `(6683, 250, -109)` (120 units to the side of Rebecca at `(6683, 250, 11)` facing +90°) is in none: outside the car |
| `*0xDCBE9C + 0x50` = `0x300` | Also set for ~0.4 s right after a new game's first room becomes playable (the room's start-up load; seen in tr07 since the M19 start caption can be skipped) |
