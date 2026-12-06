# Loader (`dinput8.dll`)

Source: `src/loader` (C++, CMake, 32-bit). Build: `src/loader/build.ps1`, or `cmake -S src/loader -B build/loader -A Win32` then `cmake --build build/loader --config Release`. CI uploads the DLL as the `dinput8` artifact.

All addresses are for the **Jan 28 2025** build (image base `0x400000`, no ASLR).

## How it hooks into a SteamStub exe

* `re0hd.exe` imports `dinput8.dll`, so Windows loads our proxy before the SteamStub stub runs. The exports (`DirectInput8Create`, `DllCanUnloadNow`, `DllGetClassObject`, `DllRegisterServer`, `DllUnregisterServer`, `GetdfDIJoystick`) forward to `<system dir>\dinput8.dll`, which is loaded on first use.
* SteamStub encrypts only `.text`. The **import table is intact**, so import (IAT) hooks can go in from `DllMain`. All hooks are IAT hooks on the exe (`src/loader/src/hook.cpp`).
* Code that needs decrypted game code runs at the game's **first call to `GetSystemTimeAsFileTime`**. The CRT makes that call in `__security_init_cookie` at the original entry point. At that moment `0xC48248` (original entry point) reads `E8 54 B8 00 00 E9 …` (`call __security_init_cookie; jmp __scrt_common_main`), which means `.text` is decrypted. `DirectInput8Create` is the fallback trigger.
* Build check: the loader scans the exe's non-executable sections for `MasterRelease `. The Jan 28 2025 exe contains `MasterRelease Jan 28 2025 16:45:59`. If the build differs, the loader shows a message box once the game runs, still forwards DirectInput, and does nothing else.
* `*.asi` files in the game folder are loaded during the deferred init.

## Overlay

When the game reads `<game>\nativePC\<path>` and `<game>\biorand\<path>` exists, the overlay file is used. Writes are never redirected. Hooked: `CreateFileA`, `CreateFileW`, `GetFileAttributesA`, `FindFirstFileA` (exact names only, no wildcards). Delete `biorand\` and `dinput8.dll` to get vanilla back.

Verified in game: a copy of `arc\room\tr\tr07.arc` with every entry recompressed by our ARC writer, placed at `biorand\arc\room\tr\tr07.arc`. The redirect is logged and the first room renders and plays normally.

## `biorand.log`

Written to the game folder and truncated at each start. Each line has the seconds since load and the thread id.

```
[     0.000  1417136] exe build: MasterRelease Jan 28 2025 16:45:59 (supported)
[     0.000  1417136] overlay folder: <game>\biorand\ (present)
[     0.000  1417136] overlay file: arc\room\tr\tr07.arc (1162082 bytes)
[     0.000  1417136] hook CreateFileA: ok
[     0.578  1421812] deferred init (game code running)
[    39.718  1426708] GetFileAttributesA <game>\nativePC\arc\room\tr\tr07.arc -> overlay <game>\biorand\arc\room\tr\tr07.arc
[    39.718  1430248] redirect <game>\nativePC\arc\room\tr\tr07.arc -> <game>\biorand\arc\room\tr\tr07.arc
[    39.718  1430248] room arc: tr\tr07.arc
```

Lines you can grep for: `exe build:`, `overlay file:`, `redirect `, `room arc:` (every arc opened under `arc\room\`), `CreateFileA r|w <path>`, `GetFileAttributesA <path> -> 0x.. | error N`, `DirectInput8Create`. The harness reads it with `Get-Re0Log` / `Wait-Re0Log` (see [[Workflow]]).

## How the engine opens files (observed)

* All game data goes through **`CreateFileA` with absolute paths** (`<game>\nativePC\...`). `CreateFileW` and `FindFirstFileA` were not called during boot or a new game.
* For each resource the **main thread** first calls `GetFileAttributesA`, then a **loader thread** opens the file with `CreateFileA`. The overlay therefore has to answer `GetFileAttributesA` too, and it does.
* The engine probes some optional files that don't exist, e.g. `sa\DX9\Startup.arc`, `sa\DX9\Title.arc`, `sa\DX9\Game.arc`, `sa\DX9\StageTr.arc`, `sound\se\system\snd_dummy.srqr`. These are harmless.
* Settings live in `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini` (display, key bindings). The game checks that folder at startup.

See [[Game Data Layout]] for which files a new game loads and the answer on loose files.
