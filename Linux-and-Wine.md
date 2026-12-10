# Linux and Wine

Resident Evil 0 HD (Steam app 339340, `re0hd.exe` MasterRelease Jan 28 2025) runs on Linux under **plain Wine, without the Steam client**, with the loader (`dinput8.dll`) and a seed installed. Issue: [#5](https://github.com/biorand/re0/issues/5). Script: `tools/re0-wine.sh` ([#112](https://github.com/biorand/re0/pull/112)).

The exe is **not modified**. A Steam emulator gets it past SteamStub, so the loader sees the same SteamStub start-up as on Windows (see [[Loader]] § How it hooks into a SteamStub exe).

## Quick start

```sh
export RE0_GAME_DIR=<Resident Evil 0 install folder>    # re0hd.exe, steam_api.dll, nativePC/
tools/re0-wine.sh                                        # on your desktop, in a 1280x720 Wine virtual desktop
tools/re0-wine.sh --headless                             # private Xvfb display; prints DISPLAY=:N
tools/re0-wine.sh --headless --seed out/biorand-re0-27003.zip   # install a seed (and its loader), then start
import -display :N -window root shot.png                # screenshot (ImageMagick)
tools/re0-wine.sh --kill                                 # stop the game
```

`tools/re0-wine.sh --help` lists every option. The first run creates everything in the work folder, `~/.local/share/biorand-re0-wine` (or `RE0_WINE_DIR`):

| Path | What |
|---|---|
| `prefix/` | Wine prefix (64-bit, WoW64) |
| `prefix/drive_c/biorand-steam/` | gbe_fork steamclient, `ColdClientLoader.ini`, `steam_settings/` |
| `game/` | Where the game runs: copies of `re0hd.exe` and `steam_api.dll`, `nativePC` symlinked to the game folder, the loader, the installed seed, `biorand.log` |
| `downloads/` | gbe_fork archive, and on Arch the GStreamer packages |
| `gst/` | GStreamer plugins unpacked from those packages (Arch, only if they are not installed) |

The game folder is only read. `nativePC` is symlinked: nothing writes to it (the loader reads seeds from `mods\` or `biorand\`, which are real folders in `game/`). A `dinput8.dll`, `mods`, `biorand`, `biorand.log` or `biorand-debug.ini` in the game folder is left out.

Game data in the prefix:
* Settings: `prefix/drive_c/users/<user>/AppData/Local/CAPCOM/RESIDENT EVIL 0 HD REMASTER/config.ini`
* Save data (Steam Cloud, emulated by gbe_fork): `prefix/drive_c/users/<user>/AppData/Roaming/GSE Saves/339340/remote/data0.bin`

## Tested setup

| | |
|---|---|
| Machine | Hyper-V VM, 8 vCPU (Ryzen 9 7950X host), 8 GB RAM, **no GPU** (Microsoft `hyperv_drm`) |
| OS | Arch (Omarchy), kernel 7.2.15 |
| Wine | `wine 11.20-1` (Arch package, pure WoW64: no 32-bit Unix libraries needed) |
| Graphics | wined3d → OpenGL → Mesa 26.2.5 **llvmpipe** (software) |
| Display | Xvfb (`--headless`), and a Wine virtual desktop |
| Audio | PipeWire 1.6.9 (pulse), the VM's only sink is `auto_null` |
| GStreamer | 1.28.8 (base installed; good/ugly/libav plugins unpacked by the script) |
| Steam emulator | [gbe_fork](https://github.com/Detanup01/gbe_fork) `release-2026_09_27`, `emu-win-release-vs22.7z`, sha256 `300186c34f49a9ea75b33ce2af299267cc1dad0225cf45e81a229578d4e11c85` |
| Loader | `loader` release, sha256 `2ad887f9…` (and `735e3d9e…` earlier the same day) |
| Game | `re0hd.exe` sha256 `67418c3a307b49e9bde8123df4cad1fa910f3a29adc3e4c0ba64eb96524bc14b`, `steam_api.dll` sha256 `4c83d75fcaa6166be46f0bf3c0acdf6b5ffeadff673ab64a7cdeac8ff3f21ac1` |

## Results

| Check | Result |
|---|---|
| Boots without Steam, to the title screen | ✅ ~20–30 s after launch |
| Save data (first start creates it, later starts load it) | ✅ |
| New Game → Normal → Game Setup → opening → control of Rebecca in `tr07` (Dining Car 1F) | ✅ W walks, A turns |
| WMV movies (logos, attract reel, opening FMV with subtitles) | ✅ with the GStreamer plugins below; **without them the game hangs** |
| Audio | ✅ The game opens a PulseAudio stream. Recording the sink monitor during the opening FMV gave real signal (peak 5484, RMS 772 of 32767). Not listened to (no speakers on the VM). |
| Loader with `WINEDLLOVERRIDES="dinput8=n,b"` (#20) | ✅ Loads as native, `exe build: MasterRelease Jan 28 2025 16:45:59 (supported)`, deferred init after decryption (`entry point at 0x00C48248: E8 54 B8 00 00 E9 00 00`), all hooks `ok`, `room=tr07` |
| Loader F5 debug menu | ✅ Opens over the game, `debug menu: open` / `close` in the log |
| Seed (27003, `biorand/` layout) | ✅ `redirect …\nativePC\arc\arrange\loctbl.arc -> …\biorand\arc\arrange\loctbl.arc`, then `room=tr07` |
| Quit from the title menu | ✅ Game, virtual desktop and script exit by themselves |
| Frame rate (llvmpipe) | ⚠️ about **9 fps in game**, 30 fps in FMVs, 37–50 fps on the title. 960x540 gives the same 9 fps, so it is not fill-rate bound. A real GPU was not tested. |

![Title screen](https://raw.githubusercontent.com/wiki/biorand/re0/images/linux-wine/01-title.jpg)
![Opening FMV](https://raw.githubusercontent.com/wiki/biorand/re0/images/linux-wine/02-opening-fmv.jpg)
![Rebecca in tr07 after walking](https://raw.githubusercontent.com/wiki/biorand/re0/images/linux-wine/04-first-area-moved.jpg)
![Loader debug menu under Wine](https://raw.githubusercontent.com/wiki/biorand/re0/images/linux-wine/05-loader-debug-menu.jpg)

## How it works (manual setup)

What the script does, for other distros or for doing it by hand:

1. **Prefix.** `WINEPREFIX=<work>/prefix WINEDLLOVERRIDES="mscoree,mshtml=" wineboot -i`, **with `DISPLAY` and `WAYLAND_DISPLAY` unset**, then `wineserver -w`. The game needs neither Mono nor Gecko. No winetricks, no `wmp11`, no native DLLs: Wine's builtin `d3d9`, `d3dx9_43`, `xinput1_3`, `xaudio2_7` and `wmvcore` are enough.
2. **Steam emulator.** From gbe_fork's `release/steamclient_experimental/`, copy `steamclient.dll`, `steamclient64.dll`, `GameOverlayRenderer.dll`, `GameOverlayRenderer64.dll`, `steamclient_loader_x86.exe` and `extra_dlls/steamclient_extra_x86.dll` to `C:\biorand-steam\` (keep `extra_dlls\`). Add `steam_settings/steam_appid.txt` (`339340`), `steam_settings/configs.user.ini` (`[user::general]`, `account_name=BioRand`, `language=english`) and `steam_settings/configs.main.ini` (`[main::connectivity]`, `disable_networking=1`).
3. **`ColdClientLoader.ini`** next to the loader: `Exe=Z:\…\game\re0hd.exe`, `AppId=339340`, `SteamClientDll=steamclient.dll`, `SteamClient64Dll=steamclient64.dll`, `DllsToInjectFolder=extra_dlls`, `Mode=0`. The game's own `steam_api.dll` stays: in steamclient mode the emulator replaces Steam's `steamclient.dll`, not `steam_api.dll`.
4. **Game folder.** Copy `re0hd.exe` and `steam_api.dll`, symlink `nativePC`, add `dinput8.dll` (or extract a seed zip there).
5. **GStreamer.** Wine decodes the WMV movies with the host's 64-bit GStreamer. It needs `asfdemux` (gst-plugins-ugly), `avdec_wmv3` and `avdec_wmav2` (gst-libav), `deinterlace` and `videoflip` (gst-plugins-good). On Debian/Ubuntu: `gstreamer1.0-plugins-good gstreamer1.0-plugins-ugly gstreamer1.0-libav`. Without root on Arch, unpack `libgstasf.so`, `libgstlibav.so`, `libgstdeinterlace.so` and `libgstvideofilter.so` from the packages of the installed version into a folder and put it in `GST_PLUGIN_PATH` (the script does this). Check with `gst-inspect-1.0 --exists asfdemux`. A Wine build that is not WoW64 (separate 32-bit Unix side) needs the 32-bit plugins instead.
6. **Display.** Run inside a Wine virtual desktop, and set `[DISPLAY] Resolution=<desktop size>`, `FullScreen=ON` in the game's `config.ini` so it fills the desktop.
7. **Start.** From `C:\biorand-steam`: `WINEDLLOVERRIDES="dinput8=n,b" wine explorer /desktop=RE0,1280x720 'C:\biorand-steam\steamclient_loader_x86.exe'`, then `wineserver -w` waits until the game quits.

## What does not work, and pitfalls

* **Stock exe, no emulator:** exits right away with code 53. SteamStub finds no `HKCU\Software\Valve\Steam\ActiveProcess` and runs `steam://run/339340//`.
* **ColdClientLoader without `steamclient_extra_x86.dll`:** SteamStub shows `Application load error 3:0000065432`. The `extra_dlls` patch DLL is what gets past the DRM check. It is injected at start and unloads itself.
* **Without the WMV GStreamer elements the game does not skip the movies. It hangs:** black screen on the first logo movie, ~475% CPU, Enter and Esc do nothing. The Wine log shows `Missing decoder: Advanced Streaming Format (ASF)` (no `asfdemux`) or `failed to create videoflip` / `no such element factory "deinterlace"` (gst-plugins-good). `wmp11` is not needed.
* **No virtual desktop on Xvfb:** without a window manager the game window never gets keyboard focus, so keys are ignored. In windowed mode inside a 1280x720 virtual desktop the title bar pushes the 1280x720 client area off screen. Fullscreen inside the virtual desktop fixes both.
* **A Wine session started on another display is reused.** If any Wine process (`winepath`, `wineboot`) runs with your desktop's `DISPLAY` and `wineserver` is still up when the game starts, the game joins that session. It then sees that display's monitors (here a 1920x1080 `\\.\DISPLAY2`), goes fullscreen on the wrong monitor (1024x768 window in a 1280x1440 desktop), and keyboard input stops working. The script runs nothing with a display before the launch and runs `wineserver -k` / `-w` first.
* **Input from scripts:** the attract reel that plays when the title screen is left alone ignores Enter. Wait for the title screen. At 9 fps an 80 ms key tap can fall between two frames, and the loader's F5 menu polls `GetAsyncKeyState` once a frame, so hold keys for about 300 ms. XTEST (`xdotool key --delay`, or python-xlib `xtest.fake_input`) works.
* The PowerShell harness (`tools/Re0Harness.psm1`, `boot-new-game.ps1`, `verify-seed.ps1`) is Windows-only. On Linux, use `import` for screenshots, XTEST for keys, and `<work>/game/biorand.log`. On Windows without the Steam client, the harness uses the same gbe_fork setup through `RE0_LAUNCHER`: see [Workflow § Without the Steam client](Workflow#without-the-steam-client-windows).
* Once, in an early run with an incomplete plugin set, the game died with `err:virtual:virtual_setup_exception stack overflow` while the movie parser failed. It did not happen again with the full plugin set.

## Other options looked at

* **Steamless** ([[Executable]] § Unpacking) removes SteamStub from a copy of the exe. It is not needed to run the game, and the gbe_fork route keeps the exe byte-identical to what players run, including the loader's SteamStub timing.
* **Proton / Steam client:** not tried. The goal was no Steam client. [ProtonDB 339340](https://www.protondb.com/app/339340) rates it Gold.
