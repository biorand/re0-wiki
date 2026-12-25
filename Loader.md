# Resident Evil 0: Enhanced (the loader, `dinput8.dll`)

Since [#186](https://github.com/biorand/re0/issues/186) the loader is its own product, **Resident Evil 0: Enhanced**, by IntelOrca and Namsku: a mod loader (the `mods\` folder, `mod.ini`, `patches.dat`) and enhancements to the game ([Options Menu](Options-Menu.md) → Enhanced, [Item Box](Item-Box.md), [Debug Menu](Debug-Menu.md), [Door Skip](Door-Skip.md), [Title Screen](Title-Screen.md)). BioRand uses it to run its seeds, and every seed zip ships it as `dinput8.dll` next to `mods\biorand.zip`. The loader itself does not mention BioRand; it may move to its own repository later (`src/loader` is self-contained: its own `README.md`, `LICENSE` and `.gitignore`; `build.ps1 -Destination` says where to copy the DLL, by default where the generator embeds it).

| Name | Use |
|---|---|
| `<game>\enhanced.log` | The log, rewritten on every start ([below](#enhancedlog)). |
| `<game>\enhanced-debug.ini`, or the file `RE0_ENHANCED_DEBUG_INI` names | Debug options for tests ([below](#debug-options-enhanced-debugini)); never read from a mod. |
| `<game>\enhanced-itembox-layout.ini` | Item box screen layout while the game runs, debug only ([Item Box Screen](Item-Box-Screen.md)). |
| `\\.\pipe\re0-enhanced-bot` | The [Bot Channel](Bot-Channel.md) (`bot=1`). |
| `ENHANCED_VERSION`, `ENHANCED_COMMIT` | Build variable and macros for the version ([Building](#building)). |
| `[ENHANCED]` in the game's `config.ini` | The player's Enhanced settings ([Options Menu](Options-Menu.md)), the Full screen mode among them ([below](#full-screen-and-alt-1617-dec-2026)). |

Before #186 these were `biorand.log`, `biorand-debug.ini`, `BIORAND_DEBUG_INI`, `biorand-itembox-layout.ini`, `biorand-re0-bot` and `BIORAND_VERSION`/`BIORAND_COMMIT`; there is no fallback to the old names.

Source: `src/loader` (C++, CMake, 32-bit), laid out like a decompilation: see [Loader Code Layout](Loader-Code-Layout.md). The shipped DLL is a MinGW-w64 build made by the `Dockerfile` (see [Building](#building)). CI uploads it as the `dinput8` artifact.

All addresses are for the **Jan 28 2025** build (image base `0x400000`, no ASLR).

## Building

Since [#115](https://github.com/biorand/re0/pull/115) ([#99](https://github.com/biorand/re0/issues/99)), the loader is built from the same checkout as the generator, so a deployed image always has the loader of its own commit. Nothing is downloaded.

| Way | Command | Notes |
|---|---|---|
| Docker (MinGW) | `tools/build-loader.sh` | Runs the `Dockerfile`'s `loader-dll` target and writes `src/BioRand.RE0/data/dinput8.dll`. |
| MinGW, no Docker | `cmake -S src/loader -B build/loader -G Ninja -DCMAKE_TOOLCHAIN_FILE=cmake/mingw-i686.cmake` then `cmake --build build/loader` | Debian/Ubuntu: `g++-mingw-w64-i686-posix cmake ninja-build`. With 32-bit Wine installed, `ctest --test-dir build/loader` runs the tests under Wine. |
| MSVC (Windows) | `src/loader/build.ps1`, or `cmake -S src/loader -B build/loader -A Win32` then `cmake --build build/loader --config Release` | Output `artifacts/loader/Release/dinput8.dll`. Static CRT. |

**Dockerfile stages.** `loader` (Debian trixie) runs the four format tests natively, then builds the DLL with MinGW. `loader-test` adds `wine32:i386` and runs every loader test under Wine, `guard_test` included. `loader-dll` exports only the DLL. `test` embeds the DLL, depends on `loader-test`, and runs `dotnet test`. The default target, the deployed image, does not depend on `loader-test`, so it has no Wine. `docker build --target test .` reproduces CI's `Build and test` job. CI's `Loader (MSVC)` job builds `src/loader` with MSVC on `windows-latest` and runs its tests, so the `_MSC_VER` branches keep compiling. The shipped DLL is the MinGW one.

**File metadata and version** ([#148](https://github.com/biorand/re0/issues/148)). `src/version.rc.in` gives the DLL a `VERSIONINFO` resource, shown in Explorer's Properties > Details. Because the DLL stands in for the system `dinput8.dll`, it says plainly that it is Resident Evil 0: Enhanced:

| Field | Value |
|---|---|
| FileDescription | `Resident Evil 0: Enhanced` |
| ProductName | `Resident Evil 0: Enhanced` |
| CompanyName | `IntelOrca, Namsku` |
| LegalCopyright | `(C) IntelOrca, Namsku 2026` |
| OriginalFilename / InternalName | `dinput8.dll` / `re0-enhanced` |
| FileVersion, ProductVersion (strings) | the short git commit, e.g. `8cb741a` (the same 7 characters as the `Version:` line of the spoiler log header, #147) |
| Comments | that it is not Microsoft DirectInput and forwards `DirectInput8Create` to the system DLL |

The numeric file and product versions are `1.0.0.0`: Explorer's "File version" shows those numbers (checked with `System.FileVersion`), and "Product version" shows the commit. `cmake/version.cmake` writes `version.h` and `version.rc` (from the `.rc.in` template, `@ENHANCED_VERSION@` filled in) at build time: the `loader_version` target, so a new commit needs no reconfigure, and each file is only rewritten when it changes. The `.rc` is generated rather than including `version.h`, because the Visual Studio generator ignores `OBJECT_DEPENDS` and would keep the old resource on an incremental build. The version is `-DENHANCED_VERSION=<commit>` if given (not kept in the cache, so the next configure without it goes back to git; a value that isn't hex warns and gives `unknown`), otherwise `git rev-parse HEAD`, otherwise `unknown`. The Dockerfile's `loader` stage has no `.git`, so it takes `ARG ENHANCED_VERSION`. Only that last stage uses it: `loader-base` builds and tests the loader unversioned (native and, in `loader-test`, Wine), and `loader` restamps it (recompiling `main.cpp` and the `.rc`), then reads the metadata back with `strings -el`, failing unless the CompanyName (a string only the resource has) and the short commit are there. The build isn't reproducible (the log line's `__DATE__`/`__TIME__` and the PE timestamp change each build); that is out of scope here. CI passes `${{ github.sha }}` (the commit the .NET side reads from `.git`, so both versions match), and `tools/build-loader.sh` passes `git rev-parse HEAD`. MinGW uses `i686-w64-mingw32-windres` (set in `cmake/mingw-i686.cmake`). The first log line names the version too: `Resident Evil 0: Enhanced 8cb741a (commit <full sha>, built <date> <time>)`.

**Imports.** The MinGW DLL imports only `KERNEL32`, `USER32`, `GDI32`, `ADVAPI32` and `msvcrt.dll`. libstdc++, libgcc and winpthread are linked in statically (`-static -s`). `--enable-stdcall-fixup` keeps `dinput8.def`'s undecorated export names.

**GCC code generation** (`mingw_codegen` in `CMakeLists.txt`, applied to the DLL and to the tests):
* `-mincoming-stack-boundary=2 -msse2 -mfpmath=sse`: the game calls our hooks with 4-byte stack alignment, and GCC otherwise assumes 16 for SSE spills.
* `-fno-strict-aliasing -fno-delete-null-pointer-checks`: the casts into game memory and the null checks follow MSVC rules.

**Things that differ from MSVC:**
* **SEH guards.** GCC has no `__try`/`__except`, and clang's i686-mingw target crashes on them. Every guarded game read (`bot.cpp`, `room.cpp`, `spawn.cpp`, `debugdraw.cpp`) calls `enhanced::Guarded`, `GuardedOr` or `GuardedResult` (`src/enhanced/guard.h`).
  * Under MSVC, `GuardedCall` is a plain `__try`/`__except (EXCEPTION_EXECUTE_HANDLER)`.
  * Under GCC (`src/enhanced/guard.cpp`), it pushes an x86 `EXCEPTION_REGISTRATION_RECORD` on `fs:[0]`. On a fault the handler calls `RtlUnwind`, which runs and pops the unwind handlers of any game frames above it, then `__builtin_longjmp`s back into `GuardedCall`.
  * In both cases destructors inside the guarded lambda are skipped on a fault, so guarded code holds no C++ objects with destructors.
  * `test/guard_test.cpp` covers faults, exception codes, nested guards, `RaiseException`, unwinding through an inner SEH frame and, under GCC, a guard entered at each 4-byte stack offset.
* **`DllMain` is `extern "C"`.** Otherwise MinGW silently links its own empty `DllMain` and the loader never initialises.
* **Return address in `Hook_SceneForRoom`** (the [entry check](#how-the-warp-works)). MSVC uses `_AddressOfReturnAddress()`. GCC uses `&room - 1`, the slot below the first stack argument. `__builtin_frame_address(0) + 1` is wrong there: GCC realigns that frame to 16 bytes, and `ebp+4` is then a copy of the return address, away from the arguments. To catch a compiler change that moves `room` off its incoming slot, the hook compares that slot with `__builtin_return_address(0)`. On a mismatch it logs `error: entry check: the return address is not below the stack arguments; check off` once and skips the check.

**Verified** (Jan 28 2025 exe):
* Under Wine (`tools/re0-wine.sh`, [Linux and Wine](Linux-and-Wine.md)): New Game reaches `tr07`, the F5 menu works, and a room jump to `tr08:0` loads `tr08`.
* On Windows without the Steam client (gbe_fork, [Workflow](Workflow.md) § Without the Steam client), with CI's MinGW DLL: every hook logs `ok`, the spawn log is written in `tr07`, and the warps to `tr08:0` and `tr08:9` (clamped to 0) load `tr08`.

## How it hooks into a SteamStub exe

* `re0hd.exe` imports `dinput8.dll`, so Windows loads our proxy before the SteamStub stub runs. The exports (`DirectInput8Create`, `DllCanUnloadNow`, `DllGetClassObject`, `DllRegisterServer`, `DllUnregisterServer`, `GetdfDIJoystick`) forward to `<system dir>\dinput8.dll`, which is loaded on first use.
* SteamStub encrypts only `.text`. The **import table is intact**, so import (IAT) hooks can go in from `DllMain`. All hooks are IAT hooks on the exe (`src/loader/src/enhanced/hook.cpp`).
* Code that needs decrypted game code runs at the game's **first call to `GetSystemTimeAsFileTime`**. The CRT makes that call in `__security_init_cookie` at the original entry point. At that moment `0x00C48248` (original entry point) reads `E8 54 B8 00 00 E9 …` (`call __security_init_cookie; jmp __scrt_common_main`), which means `.text` is decrypted. `CreateFileA` and `DirectInput8Create` are fallback triggers, serialized by a recursive `CRITICAL_SECTION`; all triggers defer without latching while `.text` is still encrypted.
* Build check: the loader scans the exe's non-executable sections for `MasterRelease `. The Jan 28 2025 exe contains `MasterRelease Jan 28 2025 16:45:59`. If the build differs, the loader shows a message box once the game runs, still forwards DirectInput, and does nothing else.
* Under Wine it works with `WINEDLLOVERRIDES="dinput8=n,b"`, with the unmodified exe started by the gbe_fork Steam emulator. Tested in [Linux and Wine](Linux-and-Wine.md) (#5).
* At startup (in `DllMain`, before the file hooks go in) the loader lists the mods (see [Mods](#mods)): folder listings and each zip's central directory, nothing else. During deferred init it first checks the zip mods' stored entries and installs the engine file system hook that serves the zip mods (`InstallZipFileSystem`, [Zip mods](#zip-mods-read-in-place-178)), then reads every mod's `mod.ini`, applies `patches.dat` from the mods (if any), loads `*.asi` files in the game folder, and then installs the [Item Box](Item-Box.md) code patches. Before every mod in `mods\` the list has a built-in mod, `(built in)`: files the loader's own features need (the item box's archive and list screen), RCDATA resources of `dinput8.dll` served as stored zip entries read from memory, so a mod's copy of one of them wins ([Item Box Model#the-box-archive](Item-Box-Model.md#the-box-archive)) (`InstallItemBox`, `itembox.cpp`). No entry data is read before deferred init (`DllMain` reads only each zip's central directory and local headers): CRCs and inflating use the game's own zlib, which is still encrypted in `DllMain`.

## Mods

Since [#109](https://github.com/biorand/re0/issues/109) the loader reads everything from `<game>\mods\`. Source: `src/loader/src/enhanced/mods.cpp` (Windows side), `src/loader/src/enhanced/overlay.cpp` (file hooks and the engine file system hook) and `src/loader/src/enhanced/mod_format.h` (zip directory reader, load order, `mod.ini`; tested by `src/loader/test/mod_format_test.cpp`).

A seed zip holds only:

```
dinput8.dll
mods/
  biorand.zip
```

Installing a seed (extract into the game folder, overwrite) replaces `mods\biorand.zip` as a whole, so no file of an older seed is left behind.

**What is a mod.** Every `.zip` file and every folder in `<game>\mods\`. Names that start with `.` (hidden files, the `.cache` folder of older loaders) are skipped, and so are loose files that aren't zips (logged as `mods: ignoring <name>`).

**Layout of a mod.** It mirrors the game folder:

| Path in the mod | What |
|-----------------|------|
| `nativePC\<path>` | Replaces `<game>\nativePC\<path>` (whole files, e.g. `nativePC\arc\arrange\loctbl.arc`, `nativePC\arc\scene\tr02.arc`). |
| `patches.dat` | [Memory patches](#memory-patches). |
| `mod.ini` | [The mod's name, description and loader settings](#modini) ([#147](https://github.com/biorand/re0/issues/147)). |
| anything else | Ignored by the loader. A seed has `config.json` (seed, profile, config, version) and `log.txt` (spoiler log, with a header: version, generation time, seed, changed options) here. |

**Load order.** Mods load in name order: case-insensitive (ASCII), with names that differ only in case ordered ordinally, so the order never depends on the file system. A later mod wins on the same file, and every such conflict is logged: `mods: conflict: nativePC\arc\x.arc is in a.zip and b; using b`. This applies to `patches.dat` too: only the last mod's file is used. `mod.ini` files are merged instead, key by key (see [mod.ini](#modini)). A zip and a folder with the same base name are two mods (`biorand` sorts before `biorand.zip`).

### Zip mods: read in place (#178)

Since [#178](https://github.com/biorand/re0/issues/178) zip mods are **not extracted**: there is no cache and nothing is written to the game folder. At startup the loader reads each zip's end record and central directory (two reads), checks every entry's local header, and adds the entries to the file index. The zip stays open (one handle, shared for reading, so it can't be replaced while the game runs) and is read with positional reads (`ReadFile` with an `OVERLAPPED` offset), which several game threads can do at once. It is never mapped or loaded as a whole (a 32-bit process).

* **Stored entries** (method 0) are read straight from the zip on every read. Their CRCs are checked once, at deferred init, before the game opens anything (`VerifyZipMods`, the game's `crc32`, read in 1 MiB pieces): `mods: biorand.zip: CRC of 24 stored files (1690522 bytes) ok`. This is done for each zip with up to 64 MiB of stored files, which covers every seed; a larger zip is not checked and says so (`mods: <zip>: N MiB of stored files; their CRCs are not checked (only up to 64 MiB are)`). A mismatch drops the whole zip mod (see below).
* **Deflated entries** (method 8) are inflated whole into memory when the game opens them, with the game's own zlib 1.2.1 (`inflateInit2_` with window bits -15, raw deflate; our own `zalloc`/`zfree`, because deferred init runs before the game's C runtime has a heap), and their CRC-32 is checked with the game's `crc32`. The memory is freed when the game closes the file. See [Executable](Executable.md) § MtFile file system hook for the addresses.
* The generator stores every `.arc` in `mods/biorand.zip` (`ModBuilder.GetCompressionLevel`), so the loader serves them straight from the zip and holds nothing in memory. That costs size: an arc's entries are zlib streams, but its header is zero-padded to `0x8000` bytes, so raw deflate takes a vanilla arc to about 55% (`loctbl.arc` 76,900 → 41,890 bytes), and a seed with 24 arcs is about 0.8 MB bigger stored (1.69 MB instead of 0.90 MB). Other files (`mod.ini`, `patches.dat`, `config.json`, `log.txt`, the item box `.gui`/`.tex` files) are deflated.
* **How the game gets them.** `MtFile::open` (our old name `cFile::open`) asks an optional table of 8 callbacks before it calls `CreateFileA`. The loader fills it (after checking that it is all zero and that the patched code and the zlib functions have the expected bytes) and patches two engine bugs that otherwise break hooked files. A path is claimed only when the last mod that has it is a zip mod. If anything differs, the log says `zip: error: ...` and `mods: error: <zip> is not used (the engine's file system hook could not be installed)`, and every zip mod is dropped (folder mods still work). Without zip mods nothing is patched.
* **Existence checks.** The game checks many files with `GetFileAttributesA` (`MtFile::exists`) before it opens them, and never asks the table there. The loader's hook answers `FILE_ATTRIBUTE_NORMAL` for a file that a zip mod serves (`GetFileAttributesA <path> -> zip <mod>`). `FindFirstFileA` with an exact name (no wildcards) gets one synthesized match (name, size, the zip's modified time) on a find handle the loader owns; `FindNextFileA` then says no more files and `FindClose` frees it. (Not called during boot or a new game, so this answer is untested in game.)
* **The loader's own files** (`mod.ini`, `patches.dat`, `other_box.gui` lookups, `.bscn` reads for warps) are read from the zip into memory (`ReadModFile`), the same way.
* **Older loaders** extracted zips to `<game>\mods\.cache\`. If that folder exists, it is deleted at startup (a junction or symlink there is removed, never followed): `mods: deleted <game>\mods\.cache (zip mods are read in place now; older loaders extracted them there)`.

Supported: one-disk zips with stored (0) and deflate (8) entries, UTF-8 or code page 437 names, data descriptors. Not supported: zip64 (so 4 GiB per zip), encryption, other methods. Entry names that could land outside the mod or alias another name on Windows (absolute paths, drive letters, `:`, empty, `.` or `..` segments, `<>"|?*` and control characters, segments ending in `.` or space, device names such as `CON` or `NUL`) are skipped with a warning. A bad central directory (or one over 16 MiB) or an entry that can't be read (encrypted, other method, bad local header, stored sizes that differ) keeps that mod from loading at startup (`mods: error: ...`, then `mods: error: <mod> is not loaded`). A zip mod **dropped** at deferred init (a stored entry's CRC mismatch: `mods: error: zz-bad.zip: patches.dat: CRC mismatch; the mod is not used`, or the hook could not go in) is taken out of the file index (`mods: file index rebuilt without the dropped zip mods: N files`), so the mods before it win its files again, `patches.dat` included, and its `mod.ini` is not read. A deflated entry that fails to inflate or its CRC check is logged (`zip <path>: error: could not be read; the game gets an empty file`) and served as an empty file, so the game sees a failed load. Limits: 512 MiB per inflated entry, 100,000 files per mod.

**Redirection.** The file list of all mods is taken once at startup. When the game reads `<game>\nativePC\<path>` and a mod has `nativePC\<path>`, the mod's file is used: a folder mod's file through the `CreateFileA`/`CreateFileW` hooks (`redirect <path> -> <mod file>`), a zip mod's file through the engine hook above (`zip <path> <- <mod> (stored|inflated, N bytes)`). Writes are never redirected. Hooked imports: `CreateFileA`, `CreateFileW`, `GetFileAttributesA`, `FindFirstFileA` (exact names only, no wildcards), `FindNextFileA`, `FindClose`. A file edited in a folder mod while the game runs is picked up; a file added while it runs is not.

**Verified in game (#178).** Jan 28 2025 exe, gbe_fork launcher, loader from `t3/178-zip-in-place`:

| Test | Setup | Result |
|------|-------|--------|
| Seed | seed 1234 with `itembox/mode: box` and `health/enemy/random: true` (24 stored arcs; `mod.ini`, `patches.dat`, `other_box.gui`, two `.tex` deflated), `verify-seed.ps1 -Rooms tr04,tr05,tr02,ch05,sh00,pl01,dm03,bt04` | 8/8 rooms in 1 launch, 38 records: 31 ok, 7 gated, 0 mismatched; no crash. `mod.ini` and `patches.dat` (11 patches) read from the zip at deferred init. Every scene arc, `loctbl.arc` and the box model `ia7f.arc` logged as `zip ... <- biorand.zip (stored, ...)`. No `mods\.cache` was created. |
| Inflate path | the same mod re-zipped with every entry deflated, plus the intro movie `movie\pc\mt10_us.wmv` (13.7 MB) and its sound `sound\movie\eng\SyukyakuDemo.sngw` | A `mods\.cache\biorand\` left there was deleted and logged. Boot without skipping: the intro movie played from the zip (`zip ...mt10_us.wmv <- biorand.zip (inflated, 13765168 bytes)`, screenshots of the movie frames), the sound stream too (audio endpoint peak meter above zero for 212 of 364 samples). New game, warp to `tr04`: `tr04.arc` and `ia7f.arc` inflated, the box stands in the room; the debug menu's Open item box loaded `other_box.gui` and the two `.tex` (inflated) and showed the RE1HD box list. |
| Dropped zip | (after review fixes) the deflated mod plus `zz-bad.zip` with a stored `patches.dat` and `tr04.arc`, one byte of `patches.dat` flipped | `mods: error: zz-bad.zip: patches.dat: CRC mismatch; the mod is not used`, `mods: file index rebuilt ...`, `patches: patches.dat from biorand.zip`, and on a warp `tr04.arc <- biorand.zip (inflated, ...)`: the earlier mod won both files again. |
| Folder mod | the stored seed, `mods\zz-folder\nativePC\arc\arrange\loctbl.arc`, and `mods\zz-media.zip` with the movie and sound stored | `mods: conflict: nativePC\arc\arrange\loctbl.arc is in biorand.zip and zz-folder; using zz-folder`; on a new game `redirect ...loctbl.arc -> ...mods\zz-folder\...`. The movie (an `IStream` over `MtFile` that seeks) and the `.sngw` (mode `0x11` opens) played from the stored zip; warp to `sh00` read `sh00.arc` from `biorand.zip`. |

Before #178 (with the pre-#109 `biorand\` overlay, which used the same redirection hooks): a copy of `arc\room\tr\tr07.arc` with every entry recompressed by our ARC writer. The redirect is logged and the first room renders and plays normally.

**Uninstall.** Delete `dinput8.dll` and the `mods` folder.

## Memory patches

For data or code that lives inside `re0hd.exe` (Jan 28 2025, image base `0x00400000`, no ASLR), the generator writes `patches.dat` at the root of the mod (`mods/biorand.zip`) via `MemoryPatchFile` / `ModBuilder.MemoryPatches` (`src/BioRand.RE0/Mod/`) and the loader applies it from `src/loader/src/enhanced/patches.cpp` during `RunDeferredInit()` (after SteamStub unpacks `.text`, before `*.asi` plugins load).

**Status:** verified in game ([#22](https://github.com/biorand/re0/issues/22)); see [Verified in game](#verified-in-game-22) below.

### `patches.dat` binary format (`BRPT` v1)

All multi-byte integers are **little-endian**. All addresses are 32-bit virtual addresses in `re0hd.exe` (`0x00400000` base).

```c
// Header: 16 bytes
struct PatchFileHeader {
    char magic[4];      // +0x00  "BRPT" (0x42 0x52 0x50 0x54)
    u32  version;       // +0x04  1
    u32  flags;         // +0x08  0 (reserved; must be 0 in v1)
    u32  patchCount;    // +0x0C  number of PatchEntry records (0..65536)
};

// Entry: 12 + size * 2 bytes
struct PatchEntry {
    u32 address;        // +0x00  32-bit VA in re0hd.exe (base 0x00400000)
    u32 size;           // +0x04  byte length (1..1,048,576; address + size <= 0x100000000)
    u32 flags;          // +0x08  0 (reserved; must be 0 in v1)
    u8  bytes[size];    // +0x0C  replacement bytes to write
    u8  expected[size]; // +0x0C + size  required original bytes at `address`
};
```

Validation limits (enforced identically by `src/loader/src/enhanced/patch_format.h` and `MemoryPatchFile.cs`):

* Max file size: `16 MiB` (`16,777,216` bytes)
* Max patch size: `1 MiB` (`1,048,576` bytes), min `1` byte
* Max patch count: `65,536`
* Rejects bad magic/version, non-zero header or entry flags, `address + size` 32-bit overflow, truncated headers/payloads, trailing bytes, and overlapping address ranges (adjacent non-overlapping ranges are allowed).

### Post-SteamStub timing and safety checks

1. **Unpack gating**: Every `RunDeferredInit()` trigger checks `IsExeTextEncrypted` first and returns without latching if OEP `0x00C48248` is still encrypted. Primary execution at `Hook_GetSystemTimeAsFileTime` (`__security_init_cookie` at OEP) runs once `.text` is unpacked.
2. **Pre-flight exe checks (`ApplyMemoryPatches`)**: Requires `exe` base `0x00400000`, valid 32-bit PE headers, and `0x00C48248` inside an allowed executable section (`.text`) matching decrypted bytes `E8 54 B8 00 00 E9`.
3. **Two-pass all-or-none validation and apply**:
   * **Pass 1 (validate)**: Checks every entry is non-overlapping, lies wholly within a single readable non-discardable `.text`, `.rdata`, or `.data` section, does not overlap `IMAGE_DIRECTORY_ENTRY_IAT`, and matches its mandatory `expected` bytes in memory. Any failure logs `patches: entry N ...; skipping all M patches` and writes nothing.
   * **Pass 2 (apply)**: Writes each validated patch via `WriteMemory` (`VirtualProtect` `PAGE_EXECUTE_READWRITE` → `memcpy` → restore protection with warning log on failure → `FlushInstructionCache`) and logs `patch[N] 0x...` followed by `patches: applied all M patches` (rolling back earlier entries if a mid-apply write fails).
4. **Safe failure & logs**: Missing (`patches: no mod has a patches.dat`) or malformed `patches.dat` logs to `enhanced.log` and skips patching without crashing the game. Grep `enhanced.log` for `patches:` (file-level summary/validation skip) and `patch[` (`patch[N] 0xADDRESS (N bytes, .section): applied (...)`).

### Verified in game (#22)

Jan 28 2025 exe, loader from `staging` at `b24876d`, before #109: `patches.dat` was read from `<game>\biorand\`, and the log lines below still say `biorand\patches.dat` (they now say `patches.dat`, after `patches: patches.dat from <mod>`). Each `patches.dat` was written with `MemoryPatchFile.Write` (the generator's writer), except the overlap, overflow and truncated cases: the writer refuses those, so they were written byte by byte. After start-up the patched bytes were read back with `ReadProcessMemory`.

The test patch replaces the UTF-16 string `Resident Evil 0` at `.rdata 0x00CB49F8` (30 bytes, the start of `Resident Evil 0 / biohazard 0　HD REMASTER`) with `BIORAND PATCH 0`. The window title did **not** change, so the title comes from somewhere else (the same text is in `.rsrc`, in the version info). The ASCII `Resident Evil 0` at `0x00CE7978` is only pushed at `0x0061334B`, and patching it didn't change the title either. Nothing visible depends on either string, so the check is the bytes in memory plus a normal new game.

| Case | `patches.dat` | `enhanced.log` | Memory after start-up |
|------|---------------|---------------|-----------------------|
| No file | none (`biorand\` absent) | `patches: no biorand\patches.dat found` | unchanged; game boots |
| Valid | OEP no-op `0x00C48248` (6 bytes, `E8 54 B8 00 00 E9` → same) + title string `0x00CB49F8` (30 bytes) | `patch[0] 0x00C48248 (6 bytes, .text): applied ([E8 54 B8 00 00 E9] -> [E8 54 B8 00 00 E9])`, `patch[1] 0x00CB49F8 (30 bytes, .rdata): applied (...)`, `patches: applied all 2 patches` | `0x00CB49F8` reads `42 00 49 00 4F 00 ...` (`BIORAND PATCH 0`). `boot-new-game.ps1 -Walk` reached `tr07` and Rebecca walked. |
| Bad original bytes | title string (valid) + `0x00610C60` expecting `FF FF FF FF` | `patches: entry 1 at 0x00610C60 (4 bytes, .text) expected bytes mismatch (expected [FF FF FF FF], actual [83 EC 08 56]); skipping all 2 patches` | title string still `Resident Evil 0` (entry 0 was not written either); `0x00610C60` still `83 EC 08 56` |
| Outside the sections | title string + `0x00400000` (`MZ`, PE header) | `patches: entry 1 at 0x00400000 (2 bytes) outside allowed exe sections (.text/.rdata/.data); skipping all 2 patches` | unchanged |
| Overlap | title string + `0x00CB4A00` (4 bytes, inside entry 0) | `patches: invalid biorand\patches.dat (overlapping patch address ranges, 108 bytes); skipping all patches` | unchanged |
| Out of range | title string + `0xFFFFFFF0` (32 bytes) | `patches: invalid biorand\patches.dat (patch address + size overflows 32-bit address space, 164 bytes); skipping all patches` | unchanged |
| Truncated | one entry cut after 40 bytes | `patches: invalid biorand\patches.dat (truncated patch byte payload, 40 bytes); skipping all patches` | unchanged |

In every case the patch pass ran at `deferred init (game code running)`, about 0.7 s after load.

## `enhanced.log`

Written to the game folder, one file that every run is appended to; a run starts with a dated `======== <date time>  new run (pid N) ========` line. Since 16 Dec 2026 each line starts with `[<local time> <seconds since load> <thread id>]`, for example `[22:48:46.123     6.109 79624] room=tr07`: the local time lines two players' logs up with each other. Scripts that only strip the prefix use `^\[[^\]]*\]\s*`; `LogSec` in `tools/coop-test.ps1` reads the seconds. The example below is from an older loader, without the local time.

```
[     0.000 10884] exe build: MasterRelease Jan 28 2025 16:45:59 (supported)
[     0.000 10884] mods: 1. biorand.zip (zip, read in place, 31 files)
[     0.000 10884] mod file: mod.ini (biorand.zip, deflated, 203 bytes)
[     0.000 10884] mod file: nativePC\arc\arrange\loctbl.arc (biorand.zip, stored, 77039 bytes)
...
[     0.000 10884] mods: 1 mods, 31 files
[     0.000 10884] hook CreateFileA: ok
[     0.188  2996] deferred init (game code running)
[     0.188  2996] zip: zip mods are served in place through MtFile's file system hook (0x00DD4718; patched 0x0067EC2B, 0x0067F653)
[     0.188  2996] mods: biorand.zip: name "BioRand RE0 seed 1234"
[     0.188  2996] patches: patches.dat from biorand.zip
[     0.188  2996] patches: applied all 11 patches
[    28.875  2996] GetFileAttributesA <game>\nativePC\arc\arrange\loctbl.arc -> zip biorand.zip
[    28.875  5568] zip <game>\nativePC\arc\arrange\loctbl.arc <- biorand.zip (stored, 77039 bytes)
[    42.719  2996] room=tr07
```

(Abridged; the numbers vary. A folder mod's file shows as `GetFileAttributesA <path> -> overlay <file>` and `redirect <path> -> <file>` instead.)

Lines you can grep for: `exe build:`, `mods:` (mod list, conflicts, errors), `mod file:` (the first 200 files the mods provide, with stored/deflated for zips), `warning:`, `zip:` (the engine file system hook; `zip: error:`), `zip <path> <- <mod>` (a game file served from a zip), `redirect ` (from a folder mod), `room arc:` (every arc opened under `arc\room\`), `room load: <code>` (a room starts loading; `(variant <code>)` when `bgchange` picked a variant), `room=<code>` (the room is playable; once per room change), `debug:` (debug options, see below), `itembox:` ([Item Box](Item-Box.md)), `spawn:` (debug spawn log), `patches:`, `patch[`, `CreateFileA r|w <path>`, `GetFileAttributesA <path> -> 0x.. | error N`, `DirectInput8Create`. The harness reads it with `Get-Re0Log` / `Wait-Re0Log` / `Wait-Re0Room` (see [Workflow](Workflow.md)).

## Room tracking (always on)

`src/loader/src/enhanced/room.cpp` hooks two places in the game. The hooks go in during the deferred init, after the loader checks the original bytes.

| Hook | Address | What |
|------|---------|------|
| `cRoomPhaseMain::update` | the vtable `0xCE6B90` slot 7, i.e. the pointer at `.rdata 0xCE6BAC` (`0x608AD0`) | `__thiscall(this, int)`, `ret 4`. Runs on the game thread every frame while a room is played. `this+0x08` is the sub-state, and **2** is normal play (`0x608A70` checks it). The hook calls the original first and then does its own work, so it runs at the same point as the room scripts. |
| `sRoomControl::loadRoom` | `0x611480`, called at `0x60F7EE` and `0x610047` (both `call rel32` are rewritten) | `__thiscall(sRoomControl*, int room)`, `ret 4`. Loads a room's arcs and stores the room it actually loaded (after `bgchange`) at `sRoomControl+0x114`. Logs `room load:`. |
| `uGUIOptionTop` list builder, `uOptionManager`'s choice, `uGUIOptionPcSetup` update | the pointers at `.rdata 0xCDF79C` (`0x5C8970`) and `0xCDF450` (`0x5C6390`), the call at `0x5CBAE5` (`0x5C7C00`) and the help-line calls at `0x5C866B` / `0x5C8C04` (`0x5F2070`) | `optionsmenu.cpp`: the Options menu's **Enhanced** entry and page ([Options Menu](Options-Menu.md) § Enhanced settings). |
| `rTexture::load` and its pixel read | the pointer at `.rdata 0xD26648` (`0x895DC0`) and the call at `0x8961AD` (`0x684270`) | `optionstex.cpp`: draws the "Enhanced" picture into `op_wd00` / `op_wd06` as they load ([Options Menu](Options-Menu.md)). |
| `sDoorLoad` update | the vtable `0xCD3120` slot 6, i.e. the pointer at `.rdata 0xCD3138` (`0x552300`), plus the calls at `0x552629` (`0x551C70`, the door's motion is over) and `0x552548` (`0x552720`, `changeRoom`) | `__thiscall(sDoorLoad*)`. The door transition, every frame of room phase 4. `doorskip.cpp`: the door skip and the `door:` timing lines ([Door Skip](Door-Skip.md)). |

`room=<code>` is logged at the first `cRoomPhaseMain` update in sub-state 2 after each `loadRoom`, when no phase change is pending. Room codes come from the game's own tables (stage codes at `0xDB1110`, base indices at `0xDB0B70`, see [Room IDs](Room-IDs.md)).

Other addresses (Jan 28 2025):
* `sRoomControl*` at `0xDCBEB4`. Its phase machine is at `+0xB8`: current phase at `+0xCC`, requested phase at `+0xD0` (`-1` when none). `0x610E00` requests a phase; phase `4` is the door load.
* `sDoorLoad*` at `0xDCBEB8`.
* `sItem*` at `0xDCBF44`.
* `sFlag*` at `0xDCC014`. `sFlag::getFlag` (`0x59B8D0`, `__thiscall(sFlag*, u16 n)`, `ret 4`) returns bit `n & 31` of the dword at `sFlag + 0x20 + (n >> 5) * 4`. Enemy flag `n` is game flag `0x312 + n`, act flag `0x612 + n`, display flag `0x712 + n` (see [Enemy Spawn Format](Enemy-Spawn-Format.md)). For tests, setting the bit from outside the process (`WriteProcessMemory`) and then warping into the room spawns the records gated by that flag; the room only reads them on load. Used for [#60](https://github.com/biorand/re0/issues/60).
* `bgchange.bct2` manager at `0xDCFFFC`: `std::map` RB-tree head at `+0x28` (root node at `+0x04`); `0x61FE90` (`int __cdecl(int room)`) resolves a canonical room to its active variant (testing flags with `sFlag::getFlag` `0x59B8D0`), and `0x61FF70` (`int __cdecl(int room)`) maps a variant back to its canonical room.
* `sPlayer*` at `0xDCBF3C`. The focused player is at `+0x2C`, and its position (`float[3]`) is at player `+0x40`. The position is in world units: an arrange (`.loc2`) record's position plus a per-room offset. In `tr05` that offset is about `x + 2667`, with `z` unchanged. The partner is at `sPlayer+0x3C` (0 when alone). The player's rotation is a quaternion `(x, y, z, w)` at player `+0x50`: heading `yaw = 2·atan2(y, w)`, and **W** moves along `(sin yaw, cos yaw)` in `(x, z)`; **A** raises the heading, **D** lowers it. Verified while testing doors ([#32](https://github.com/biorand/re0/issues/32)).
* Room phase while playing: `*(int*)(sRoomControl+0xCC)` is `1` (Main); it changes to `4` as soon as a door is opened, before `room load:` is logged. Useful to detect that a door started.

## `mod.ini`

Every mod may have a `mod.ini` at its root ([#147](https://github.com/biorand/re0/issues/147)): what the loader needs to know about the mod. A seed's looks like this:

```ini
# BioRand: what the loader needs to know about this mod (see the Loader wiki page)
name=BioRand RE0 seed 5
description=Resident Evil 0 randomizer seed 5, BioRand cc3c1aa
start=sh03:0
partner=0
partner_join=pl21:1
```

* Format: `key=value` lines. Blank lines, lines without `=` and lines starting with `#`, `;` or `[` are skipped; keys are case-insensitive; spaces around keys and values are trimmed; a UTF-8 BOM is skipped; a key given twice keeps its last value. `ParseIni` in `mod_format.h`, unit-tested in `mod_format_test.cpp`. At most 64 KiB is read.
* `name`, `description`: describe that mod only and are logged at startup (`mods: biorand.zip: name "BioRand RE0 seed 5"`, then the description). A mod without `mod.ini`, or without `name`, still loads and is named after its file or folder (`biorand` for `biorand.zip`; logged with `(no mod.ini)`).
* Every other key is a loader setting. Settings are merged over all mods in load order: each key comes from the last mod whose `mod.ini` has it (`ModSettings` in `mod_format.h`).
* Settings that only make sense together come from one mod: `start`, `partner` and `partner_join` all from the last mod that has `start` (`ModSettings::FindInGroup`, `FindModSettingInGroup`). So a Coop seed (only `start`) installed after a Solo seed starts as Coop, instead of picking up the Solo seed's `partner=0` and join room (review of #166).
* A `mod.ini` over 64 KiB is read up to its last full line within 64 KiB, with a `warning:` log line (one over 1 MiB is not read; logged as `mods: error: <mod>: mod.ini: ...`). `mod.ini` files are read during deferred init (a zip mod's may need the game's zlib), before anything uses their settings. A `mod.ini` saved as UTF-16 (a BOM or NUL bytes) is ignored with a `warning: mod.ini is not UTF-8 or ASCII` log line; save it as UTF-8 or ASCII.

| Key | Written by | Read by |
|-----|------------|---------|
| `start=<room>:<entry>` | door randomizer | [Seed start room](#seed-start-room) |
| `partner=0\|1`, `partner_join=<room>:<entry>` | door randomizer, Solo ([#164](https://github.com/biorand/re0/issues/164)) | [Solo](#solo-partner0-partner_join) |

The generator always writes `name` and `description` (`Re0Randomizer.CreateModIni`), and the other keys only when the seed uses them.

## Seed start room

The door randomizer ([Graph Design](Graph-Design.md) § Door randomization) writes `start=<room>:<entry>` to the mod's [`mod.ini`](#modini). It is part of a seed, not a debug option. The loader reads it from the mods (logged as `start: start, partner, partner_join from the mod.ini of <mod>`) at startup, whether or not `enhanced-debug.ini` exists (`LoadStartConfig` in `room.cpp`). On a new game, it does the following:
1. When the player can play in `tr07` (the New Game room) for 1 s, it warps to `pl0f:0`. The entry event there (the plant rejoin) brings Billy into the party.
2. When the player can play in `pl0f` for 1 s, it warps to the start room.

### Solo (`partner=0`, `partner_join`)

A Solo seed ([Graph Design](Graph-Design.md) § Door randomization, `doors/mode`, [#164](https://github.com/biorand/re0/issues/164)) adds two lines to `mod.ini`:

```
partner=0
partner_join=<room>:<entry>
```

* `partner=0`: step 1 is skipped. The player can play in `tr07` for 1 s and the loader warps straight to the start room, so Rebecca plays alone (`start: new game, solo, warping to <room>:<entry>`).
* `partner_join`: the entrance of the end piece (`pl21:1` in every layout so far), whose rooms need both characters. The first time the player can play there for 1 s without a partner, the loader warps to `pl0f:0` (the plant rejoin brings Billy into the party, as in step 1) and, once `pl0f` is playable for 1 s, back to `<room>:<entry>` (`start: solo, <room> reached without a partner, ...`).
* "Without a partner": the partner unit pointer is null. `sPlayer*` is at `0xDCBF3C` (Jan 28 2025 build); `+0x2C` is the controlled unit, `+0x3C` the partner (`HasPartner` in `room.cpp`). It is null from the New Game until Billy joins, and set from then on, also after loading a save, so the join happens once.
* The rejoin event in `pl0f` plays before the player is back: about 50 s from `pl21` to `pl21` (seed 5, `doors/rooms-percent` 50, F9 debug warp to `pl21:1`; checked in game on Windows, Billy and Rebecca together at `pl21:1` afterwards).
* `partner=1` (the default) keeps the Co-op behaviour. `partner_join` is ignored unless `partner=0`.

Both warps use the same mechanism as the debug warp (see "How the warp works"). Without a `start` setting, nothing changes. Log lines start with `start:`.

Step 1 runs every time `tr07` becomes playable, including after a debug or bot warp into `tr07`, so with a door-randomized seed installed a door sweep of `tr07` arrives in `pl0f:0` instead of the door's target (`OnStartRoom`, `room.cpp:363`; seen on Windows with seed 12401, [#124](https://github.com/biorand/re0/pull/124#issuecomment-7602222691)).

## Full screen and Alt (16–17 Dec 2026)

Branch `t3/enhanced-c1-fullscreen`. Source: `src/loader/src/enhanced/display.cpp` and `display_logic.h` (tested by `test/display_logic_test.cpp`); game classes `mt::sRender`, `mt::sApp` (window, device requests), `mt::sKeyboard`. Addresses on [Executable#window-device-and-full-screen-jan-28-2025-static-17-dec-2026](Executable.md#window-device-and-full-screen-jan-28-2025-static-17-dec-2026).

* **Full screen mode: Borderless / Exclusive**, a row of [Options Menu#enhanced-settings-the-loader](Options-Menu.md#enhanced-settings-the-loader) (`[ENHANCED] Fullscreen=BORDERLESS` or `EXCLUSIVE`, Borderless by default). It says what the game's own Display → Full screen (`config.ini [DISPLAY] FullScreen`) does. **Exclusive** is the game's full screen as it always was (Direct3D 9 exclusive mode: the display mode changes). **Borderless**: the window becomes a `WS_POPUP` covering the monitor it is on, at the monitor's own resolution, and the display mode never changes. A change takes effect at once, also while full screen (the device is reset in the new mode); no restart.
* **What borderless draws.** The game still renders at its Resolution (the back buffer stays `mWidth × mHeight`), and `Present` scales the picture to the monitor with its aspect kept: black bars when the aspects differ (1024×768 on a 3840×2160 monitor: the picture at 480,0 2880×2160). Rendering at the monitor's resolution instead would mean changing the game's Resolution, the size of every render target, which config.ini keeps and the Video page offers only from its own list; scaling is what the game's windowed mode already does with a resized window, and Direct3D 9's windowed `Present` does it in the same blit (it takes a destination rect). The device stays in windowed mode (`Windowed = TRUE`, no refresh rate), so Alt+Tab is a plain window switch.
* **How.** The game keeps thinking it is full screen: `sRender::mFullScreen` (`+0x22`) stays on, so the Options and config.ini show FullScreen=ON. Four places follow it: every `CreateDevice` and `Reset` is made by `sApp::doRequest` on the main thread (its three call sites are redirected; in borderless mode the call gets a windowed copy of the present parameters, and the window is placed); the exe's `SetWindowPos` import (only the frame loop's display change calls it) moves the window to the monitor instead of `(0, 0, SM_CXSCREEN, SM_CYSCREEN)`; `IDirect3DDevice9::Present` (its vtable slot, set right after `CreateDevice`, under the debug menu's own hook) gets the picture's rect; and the exe's `ScreenToClient` import (only `sMouse::move` calls it) maps the cursor into the back buffer, because with `mFullScreen` set the game takes the client area as the back buffer. `SWP_NOACTIVATE` is added to the game's own `SetWindowPos` calls except in exclusive mode (where Direct3D's focus window must stay in front): the window is active already whenever a player changes the mode, and a test instance must never take the focus.
* **Alt+Enter** switches between windowed and full screen, in the mode above. The game's window procedure (`0x7547D0`) is subclassed after `CreateDevice`; `WM_SYSKEYDOWN VK_RETURN` with Alt (not its repeats) asks the game thread to call `sRender::setFullScreen(!mFullScreen)` (`0x724560`), the FullScreen item's own setter, as the Video page does (it must not run on the main thread: it waits for it). Once the frame loop has applied the change, config.ini is written ([Options Menu#configini-written-when-the-options-close-loader-16-dec-2026](Options-Menu.md#configini-written-when-the-options-close-loader-16-dec-2026)), so the next start uses it even if the game is killed. Its `WM_SYSCHAR` is eaten (no beep). **The Enter never reaches the game**: the call of `sKeyboard::move` in `sGameKeyboard::move` (`0x5F5CF9`) is redirected, and from a frame where Enter goes down with Alt held until Enter is let go, `VK_RETURN` is taken out of the game's keyboard (on, trigger, release, change, repeat), so it is neither Confirm nor a key binding.
* **Alt opens nothing.** Two things answered Alt: (1) **the game's own pause key**: `sGamePause::updateGamePause` opens the pause menu (now with Options, [Pause Menu](Pause-Menu.md)) on the keyboard's Alt (`sKeyboard` trigger bit `0x40000`, `0x601807`), and Alt+Tab and Alt+Enter press Alt too; this was the "options menu". The loader hid Alt's press from that one check; since `t3/enhanced-c1-esc` Alt doesn't reach the game at all ([below](#alt-only-for-altenter-esc-does-what-alt-did-17-dec-2026)). (2) **The window's menu mode**: the window procedure sends every `WM_SYSKEYUP` and `WM_SYSCOMMAND` to `DefWindowProcW`, so Alt alone (or F10) made `SC_KEYMENU` and the window entered menu mode for its system menu (nothing shows without a menu bar, but the next key, Enter or Down, opened the system menu). `SC_KEYMENU` is now eaten. Esc still opens the pause menu, the pad's Start too, and Alt+F4 (`WM_SYSKEYDOWN VK_F4` → `SC_CLOSE`) still closes.
* **Tested** (17 Dec 2026, pair p6, instance A with `config_ini=` a copy of the player's file, window unfocused, no screenshots, no real keys: window messages posted to the game window and the bot's DirectInput keys; values read from inside the game, which is per-monitor DPI aware; monitor 3840×2160, Resolution 2560×1440). The player's config.ini was unchanged after every cycle.

| Test | Result |
|---|---|
| Start windowed | device windowed, window `0x14CA0000` 0,0 2584×1504, client 2560×1440 |
| Alt alone (`WM_SYSKEYDOWN`/`UP VK_MENU` posted), `SC_KEYMENU` posted | no menu mode (`GetGUIThreadInfo`: no `GUI_INMENUMODE`) |
| Bot keys Alt+Enter held / Enter held | `sKeyboard +0x120` = `0x40000` (Alt, no Enter) / `0x2000` (Enter) |
| Alt+Enter (posted) | Reset borderless in 0.4 s; window `0x94000000` (popup) 0,0 3840×2160 = the monitor; picture the whole client; config.ini `FullScreen=ON` written (22 ms) |
| Alt+Enter again | windowed, the same rect as before; `FullScreen=OFF` written; 1.1–1.3 s in full screen |
| In game (tr07), bot Alt | pause menu stays closed (`sGamePause` state 0); Esc opens it, Esc closes it |
| Alt+F4 (posted) while borderless | the game closed in 1.4 s; its exit write kept `FullScreen=ON` |
| Start with `FullScreen=ON`, Resolution 1024×768 | `CreateDevice` borderless; window = the monitor; picture 480,0 2880×2160 (pillarbox) |
| The game's `ScreenToClient` (hooked) at 1920,1080 / 3839,2159 / 0,0 | 1280,720 / 2559,1439 / 0,0 in the 2560×1440 back buffer |
| Full screen mode changed while borderless → Exclusive | device reset in exclusive mode, 2560×1440 (the display mode changed) |
| …then back to Borderless | **not applied**: the unfocused test window in exclusive mode was minimized by Direct3D (device lost), and the frame loop waits for `TestCooperativeLevel` until the window is restored, as the game always did with an exclusive window that loses the focus. Not retested (it changes the display mode); a player's window has the focus |

Cycle times: 23 s of game time for the windowed / Alt / in-game cycle (start 2.6 s, new game 12.5 s), 2 s for the borderless start; most of the wall time was waiting for the shared game slot.

### Alt only for Alt+Enter; Esc does what Alt did (17 Dec 2026)

Branch `t3/enhanced-c1-esc`. Ted: "Esc should do everything Alt used to do. And Alt now is only for the Alt+Enter chord." Source: `display_logic.h` `FilterGameKeyboard` (tested in `display_logic_test.cpp`), called from `display.cpp`'s redirected `sKeyboard::move`; `pausemenu.cpp` lost its Alt code.

* **What the game's Alt was bound to.** Not a key binding: no default `KC_` binding uses Alt (the key config could name `KB_MENU`, `KB_LMENU`, `KB_RMENU`). The game reads the keyboard's `VK_MENU` bit directly, in five places ([Executable#pause-menu-keyboard-and-game-over-jan-28-2025-16-dec-2026](Executable.md#pause-menu-keyboard-and-game-over-jan-28-2025-16-dec-2026)): (1) the pause menu's open key (`0x601807`); (2) the open pause menu's Cancel (`0x5CCC8F`); (3) the movie and cutscene skips (Esc, Alt or Shift: the event demos, `evCmd_wait_movie`, the movie player); (4) "is the keyboard in use" (any bound key, Esc, Alt, Shift, Enter, the arrows, the mouse); (5) the game's own Alt+Enter in the frame loop (`0x755DB2`, `VK_LMENU`/`VK_RMENU` held and Enter pressed; the loader's Enter filter already kept it from firing). Menus, the inventory, the map, the files and the title take Cancel from `uGameGUI::getPadTrigger`, which maps Esc (and the right mouse button), never Alt.
* **The change: one place, the key level.** Every frame, right after `sKeyboard::move`, `VK_MENU`, `VK_LMENU` and `VK_RMENU` are taken out of all six of the game's keyboard arrays (on, old, trigger, release, change, repeat), so no reader sees Alt pressed, held or released. Alt+Enter is the window message (`WM_SYSKEYDOWN VK_RETURN`), which the loader handles before the game; Alt+F4 is `SC_CLOSE`; Alt+Tab is Windows'. The pad's buttons are untouched.
* **What Esc does now.** Each of Alt's jobs already took Esc: (2), (3) and (4) test Esc in the same mask, and (1) is the loader's Esc, which opens the pause menu in plain play ([Pause Menu](Pause-Menu.md)). So Esc opens and closes the pause menu, skips movies and cutscenes, and backs out of every menu as before. **Not taken over on purpose:** Alt opened the pause menu over the map and an in-game message too; there Esc is already the map's Cancel and the message's advance, and doing both in one press is what Ted asked to avoid. So over the map Esc closes the map, and a second Esc opens the pause menu.
* **Co-op.** In a synced event the loader turns keyboard Esc into the skip vote. The game's own skip also took Alt and Shift, which skipped locally without a vote; Alt no longer does. **Shift still does** (it is also the default aim key, `KC_kamae=KB_SHIFT`); not changed here.
* **A player who bound a key to Alt** in the key config loses that binding (Alt never shows). None of the default bindings use it.
* **Tested** (17 Dec 2026, pair p6, instance A, its own `config_ini=` copy; the bot's DirectInput keys and posted window messages, state read from the game; no focus, no screenshots). Two cycles, all passed; the player's config.ini unchanged.

| Test | Result |
|---|---|
| Bot Alt held: the game's keyboard (`[0xE2E148]+0x120` bit `0x40000`, `+0x134` bits `0x30`) | 0 / 0 (before this change `0x40000`) |
| Bot Esc held; Alt+Esc held | Esc `0x08000000` set; with Alt: Esc set, no Alt |
| Bot Alt+Enter held (DirectInput, not the window message) | no Alt, no Enter; the window stays windowed (the game's own Alt+Enter at `0x755DB2` doesn't fire) |
| Alt+Enter posted, twice | borderless full screen (Reset in 0.4 s), then windowed; 1.1 s in full screen |
| New game's opening (phase 12): Alt held 1 s | no skip (still phase 12); Esc skipped it at the first press |
| In play (tr07): Alt | no pause menu (`sGamePause` state 0), before and after the menus below |
| Pause menu (opened by Esc): Alt / Esc | stays open / closes |
| Inventory: Alt / Esc / Esc | stays open (GUI state 2) / the cursor to the top row (state 3, the game's own Cancel) / closed; the pause menu never opened |
| Map: Alt / Esc | stays open (phase 11) / closed (phase 1); the pause menu didn't open |

Cycle 1: 51.5 s (start 3.9 s, keyboard 3.8 s, Alt+Enter 1.1 s, title 5.6 s, opening and skip 16.2 s, menus 19.7 s); cycle 2: 52.8 s (dropped Alt+Enter and the title, 6.7 s; added a second inventory case and a second Esc where one isn't enough). The title's "press any key" (state 7) takes Enter, as before: neither Esc nor Alt advances it, and it is not one of Alt's readers. Harness: `KbWords`, `KbHeld`, `AltEsc-Case`, `AltPlay-Case`, `AltEsc-Skip` in `tools/coop-test.ps1`; `Open-Pause` now presses Esc.
## Debug options (`enhanced-debug.ini`)

These are for automated in-game tests only. They are **off** unless `<game>\enhanced-debug.ini` exists, or the environment variable `RE0_ENHANCED_DEBUG_INI` names an ini file. The environment variable only helps when you start `re0hd.exe` directly, because Steam does not pass the environment on. The file is **never read from a mod**, so no seed or other mod can turn these options (or the [Bot Channel](Bot-Channel.md)) on. Seed zips never contain it anyway: `ModBuilder.AddFile` refuses any file named `enhanced-debug.ini`. The harness writes and deletes the file (`Set-Re0Debug`, `Clear-Re0Debug`, `boot-new-game.ps1 -Warp`, see [Workflow](Workflow.md)).

The file has `key=value` lines. `#` and `;` comments and `[sections]` headers are ignored, except `[coop]`: the lines after it (up to the next section) are co-op's developer and test switches (`net_delay=`, `lobby=local`, `sync=`, ...; [Co-op Network#settings](Co-op-Network.md#settings)), read from `DllMain` and skipped here. Any `[coop]` section also lets several games run on one PC. A room is a code from [Room IDs](Room-IDs.md) (`tr05`, `ch0d`) or an index (`5`, `0x70`).

| Key | Value | Effect |
|-----|-------|--------|
| `warp` | `<room>[:<entry>]` | Once a new game's first room has been playable for `warp_delay_ms`, change to that room and `mEntry` (default entry 0). Happens once per launch. |
| `warp_list` | `<room>:<entry>,...` | Each press of the warp key warps to the next room in the list, looping. Only while a room is being played and the game window has focus. |
| `warp_key` | virtual-key code | Default `0x78` (F9). |
| `warp_delay_ms` | ms | Default 1500. |
| `give` | `<item id>[:<count>]`, repeatable | In the first room, puts the item in Rebecca's bag (`sItem+0x20`, see [Item IDs](Item-IDs.md)) with the game's bag add (`0x4DB4C0`), so two-slot items work too. |
| `box_items` | `<item id>[:<count>],...` | In the first room, fills the [Item Box](Item-Box.md) (fillers are added after two-slot items). Ignored when there is no box. |
| `item_box` | `none`, `typewriter` or `box` | Forces the [Item Box](Item-Box.md) mode, over Options → Enhanced → Item box (`Set-Re0Debug -ItemBox`). |
| `submenu_port` | `0` or `1` | Default `1`. `0` keeps the inventory screen's original state machine instead of its C++ port ([Inventory Size#the-port](Inventory-Size.md#the-port)): the bags stay at 6 and the item box patches the original (`Set-Re0Debug -OriginalSubmenu`). |
| `spawn_log` | `0` or `1` | Default `1`: log each room's records and spawned units ([Spawn log](#spawn-log-debug-only)). |
| `spawn_log_delay_ms` | ms | Default 1000: how long a room must have been playable before its spawn log. |
| `menu` | `0` or `1` | Default `1`: the in-game debug menu ([Debug Menu](Debug-Menu.md)). |
| `menu_key` | virtual-key code | Default `0x74` (F5). |
| `bot` | `0` or `1` | Default `0`: enables the `\\.\pipe\re0-enhanced-bot` channel (`bot.cpp`), transition entry hook (`0x610C99`), unfocused input injection, and test-setup debug queue ([Bot Channel](Bot-Channel.md)). |
| `door_skip` | `off`, `always` or `press` | Overrides the door skip ([Door Skip](Door-Skip.md)): the press that cuts a door short and the Enhanced menu's Door skip setting. |
| `config_ini` | a file path | The game's `config.ini` reads and writes, and the loader's `[ENHANCED]`, go to this file instead of `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini`, which every instance on a PC shares with the player's game ([Options Menu#configini-written-when-the-options-close-loader-16-dec-2026](Options-Menu.md#configini-written-when-the-options-close-loader-16-dec-2026)). Log: `debug: config_ini=...`. |
| `bot_speed` | `0`, `1`, or float (`0.25`–`8.0`) | Default `0` (`1.0x`): enables `sMain+0x74` (`mGlobalSpeed`) speed scaling and `SetSpeedMultiplier` requests (`bot=1` required). |

The log shows each step, e.g. `debug: warp=tr05:0 (room 5) ...`, `debug: gave item 43 x1 (Rebecca's bag slot 2)`, `debug: warp to tr05:0`, then `room load: tr05` and `room=tr05`.

### How the warp works

The warp does what a room script's `door` opcode (`0x579010`) does. If `sRoomControl` exists, it calls **`sDoorLoad::request`** (`0x552AE0`, `__thiscall(sDoorLoad*, int room, int entry, int doorModel, int doorDir)`, `ret 0x10`) on `*(sDoorLoad**)0xDCBEB8`, with door model 0 and direction 0. That gives a fade with no door animation, as for vents. `request` stores the target in `sDoorLoad` (room at `+0x20`, entry at `+0x24`) and asks `sRoomControl` for phase 4 (door load).

The door load then calls `sRoomControl::changeRoom` (`0x610C60`, `__thiscall(sRoomControl*, room, entry, flags = 0x20001)`, `ret 0xC`; its only caller is `0x552737`). `changeRoom` resolves `bgchange` variants and loads the room's arcs and scripts. So the room loads exactly as it does through a door, with its scripts, enemies and pickups. The loader requests the warp from the `cRoomPhaseMain::update` hook, only in sub-state 2 and only when no other phase change is pending.

**Verified in game** (Normal, new game):
* `warp=tr05:0` lands at the `tr05` door. The vanilla Handgun Ammo (`tr05/4`, "Take the Handgun Ammo?") and the Passenger's Diary are there.
* `warp=ch0d:0` (Church & Lab stage) loads the Library, and Rebecca can walk.
* With seed 51051 installed, `tr05/4` is a Gas Tank, and `tr05/5` gives "Take the Acid Grenades?" and puts Acid Grenades ×9 in the bag. Both match the spoiler log.
* `tr05/5` sits on the upper-bunk edge behind the ladder. From about world `(2820, 0, 195)`, just left of the ladder, face the far wall and press F.
* `warp_list` with F9 went `tr04` → `tr02` → `tr05`.
* `give=43:1` and `give=44:2` put a Green Herb and a Blue Herb in the bag.

**Variant ids** ([#83](https://github.com/biorand/re0/issues/83)): a warp to a `bgchange` variant id (`tr1f:4`) is sent to its base room (`0x61FF70`, logged as `debug: tr1f is a bgchange variant of tr07; warping to tr07:4`), the way doors target rooms. Passing the variant id to `sDoorLoad::request` crashed in `0x401F50` when that variant was already loaded. A warp into the room being played is refused when a flag change since it loaded selects another variant (`skipped (tr07 is loaded as tr07; warp to another room first)`). Details: [Debug Menu § Variant ids](Debug-Menu.md#variant-ids-83).

**Entry check** ([#71](https://github.com/biorand/re0/issues/71), [#75](https://github.com/biorand/re0/issues/75)): an entry index the room doesn't have used to crash the game. `pl11:1` hit the fatal-error routine `0x401F50` ("array index out of range"; `APPCRASH` at `re0hd.exe+0x1F78`), because `0x61ED50` only checks `entry < 16`. Warps (`warp`, `warp_list`, the debug menu's room jump) now check the entry in two places:
* **Before `sDoorLoad::request`.** `RequestRoomWarp` first resolves the active `bgchange.bct2` variant via `0x61FE90` (`int __cdecl(int room)`) under SEH, gated on `*0xDCFFFC` (`+0x28` RB-tree head → `+0x04` root) and `*0xDCC014` (`sFlag*`). It checks `WarpRoomProblem` (rejecting missing scene archives such as stub `tr03` → `tr14`) and `SceneEntryCount` (`nativePC\scene\<resolved>.bscn` from the mods, else from the game folder, `src/loader/src/enhanced/scene_format.h`) against that resolved variant, then still passes the canonical `room` to `sDoorLoad::request` (`0x552AE0`). This allows valid entries in expanded variants (`tr07:3..4` via `tr1f`, `sh07:4..5` via `sh20`) and catches out-of-range entries in shrunk variants (`bt02` → `bt06`) even on `0x61E2C0`'s same-room fast path. When `resolved != room`, logs include `(variant <code>)` (for example `debug: warp to tr07:3 (variant tr1f)` or `debug: entry 3 out of range for bt02 (variant bt06, 2 entries in scene\bt06.bscn); using entry 0`).
* **In the room transition.** After the target scene is loaded, the entry is checked against the loaded scene's count. That count is at `scene+0x9F24` and also catches `bgchange` variants or mod `.bscn` mismatches on cross-room transitions.

Where the entry list lives, and how the second check hooks the transition: [Debug Menu § Entry points](Debug-Menu.md#entry-points-71). Verified: `warp=pl11:1` now loads `pl11:0` and the game keeps running.

**Caveats** (found while verifying seeds, [#28](https://github.com/biorand/re0/issues/28)):
* A warp skips the story, so a room loads with a new game's flags. Some rooms then start an entry event (`bt00` plays `dc12`; Esc skips it) or stay black: `tr0c:0` is playable but black (`tr0c:1` renders), and `pl11:0` is black because the base room has only one HD background (the story shows the variant `pl1d`). After an F9 warp from `pl10`, `pl11` stayed on the loading spinner. Warping to it as the first room of a launch works.

## Debug menu (always on)

F5 opens a menu over the game in every seed, with or without `enhanced-debug.ini`: room jump, save anywhere, invincibility and an inventory editor. See [Debug Menu](Debug-Menu.md). Source: `src/loader/src/enhanced/debugmenu.cpp` and `debugdraw.cpp`. For it, the loader always installs:

* the `sGameTool::move` slot (`0xCB4CB4 + 0x24`), for the menu logic;
* `IDirect3DDevice9::Present` and `Reset`, for drawing;
* the DirectInput device's `GetDeviceState` and `GetDeviceData`, and `XInputGetState` (imported by ordinal 2), which hold input back from the game while the menu is open;
* the HP writers `0x526880` and `0x529310`, for invincibility;
* the entry check in the room transition (call at `0x61E576`).

The log shows `debug menu: on (key 0x74) ...` and one line per hook, then one `debug menu: ...` line per action.

## Spawn log (debug only)

With `enhanced-debug.ini`, the loader logs what the game placed in each room: once per room load, after the room has been playable for `spawn_log_delay_ms` (default 1000; time in events doesn't count), so that enemies a room script turns on at entry are included. `spawn_log=0` turns it off. Source: `src/loader/src/enhanced/spawn.cpp`, called from the `cRoomPhaseMain::update` hook on the game thread. Without `enhanced-debug.ini` nothing of this runs.

```
spawn: begin tr05 records=7 units=5 table_units=4 other_units=0
spawn: rec tr05/3 table=loc kind=item slot=21 type=0x71 sub=155 amount=1 state=0xFF flag=0 act=0 disp=0 pos=104,52,60 unit=1 unit_item=155 unit_amount=1
spawn: rec tr05/0 table=loc kind=item slot=18 type=0x71 sub=22 amount=5 state=0xFF flag=160 act=0 disp=0 pos=231,42,28 unit=0
spawn: rec tr06/1 table=loc kind=enemy slot=25 type=0x16 sub=0 amount=3 state=0x80 flag=4 act=0 disp=0 pos=279,-0,189 unit=1 unit_state=0x80
spawn: rec sh00/0 table=fix kind=object slot=1011 type=0x70 sub=43 ...
spawn: end tr05
```

* One `rec` line per record in the room's `sArrange` list, plus the lists of any other room a live unit came from (the player's record moves with the player). `<room>/<index>` is the record's room and its index in that room's block of the table, the same address the mod builder and `generate --spoiler-json` use. `table=loc` is `arrange\loctbl0X00`, `table=fix` is `arrange\locfix00` (slots 1000 and up).
* The fields are the runtime record (`rArrangeEntry`, see [Enemy Spawn Format](Enemy-Spawn-Format.md)): `type`, `sub` (item id), `amount` (item amount, or the enemy's HP tier), `state`, `flag` (spawn flag), `act`, `disp`, `pos` (room-local). `kind` is `empty` for type 0 (a taken or emptied pickup), `item`, `object`, `marker` (`0x78`), `enemy` or `other` (players).
* `unit=1` means a live unit was spawned from the record. For a pickup it adds what the pickup gives (`unit_item`, `unit_amount`, read from its `sItemPut` slot); for an enemy its current `state`.
* `unit=0` with `flag` ≠ 0: the record waits for a story flag.

How it is read (Jan 28 2025):

| What | Where |
|------|-------|
| Room list | `sArrange` (`*0xDCC010`): `roomHeads[175]` at `+0x24CE8`, nodes of `0x5C` bytes at `+0x28` (`next` at `+0`, room index at `+4`, `rArrangeEntry` at `+8`). Lists are sorted by slot (`0x4129A0`). The room spawn loop is `0x61B240` (first slot `0x40FE10`, next `0x40FDD0`, spawn `0x4109D0` → `sArrange::spawnUnit` `0x410BB0`). |
| Record index | The table is copied to slots in file order, so the index is the number of earlier slots with the same `.loc2` room id (counted from 0 for `loctbl`, from 1000 for `locfix`). |
| Live units | `sGameChara` (`*0xDCC0D0`): 90 entries of `0x10` bytes at `+0x2C`, unit pointer first. A unit's `sArrange` slot is at `unit+0xFF0` (`0x526510`; `-1` for units not from the table). `spawnUnit` uses the same scan (`0x51FED0`) to skip records already spawned. |
| Pickup contents | `uItem` (vtable `0xCC7CE0`) `+0x67A0` points 4 bytes into its `sItemPut` slot (`*0xDCE0A8`, 28 slots of `0x24` at `+0x20`); from there `+4` is the item id and `+8` the amount (`0x4E0180`). The loader follows the pointer only if it lands exactly there. |
| Enemy state | `uEnemy+0x67C8` (`0x4CC1E0`), read only for record types `0x10`–`0x6F` (not `0x3B`). |

All reads are bounds-checked and done under SEH; a fault logs `spawn: error: read fault ...` instead of crashing the game.

## How the engine opens files (observed)

* All game data goes through **`CreateFileA` with absolute paths** (`<game>\nativePC\...`). `CreateFileW` and `FindFirstFileA` were not called during boot or a new game.
* For each resource the **main thread** first calls `GetFileAttributesA`, then a **loader thread** opens the file with `CreateFileA`. The mod redirection therefore has to answer `GetFileAttributesA` too, and it does.
* The engine probes some optional files that don't exist, e.g. `sa\DX9\Startup.arc`, `sa\DX9\Title.arc`, `sa\DX9\Game.arc`, `sa\DX9\StageTr.arc`, `sound\se\system\snd_dummy.srqr`. These are harmless.
* Settings live in `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini` (display, key bindings). The game checks that folder at startup.

See [Game Data Layout](Game-Data-Layout.md) for which files a new game loads and the answer on loose files.
