# Debug menu research

Static analysis of the unpacked `re0hd.exe` (Jan 28 2025 build, image base `0x400000`, no ASLR). Not yet verified in game. Tracking issue: debug menu overlay.

## Is there a built-in debug menu?

**No.** Nothing is left that can be re-enabled.

| Lead | What it is |
|------|------------|
| `sGameTool` (DTI `0xDCBDF8`, size 0x20, vtable `0xCB4CB4`) | Live. sGameMain init creates it (`0x67B1B7` / `0x401FE0`) and stores it in `sGameMain+0x2823C` (`mpTool`); the instance is also at `*(0xE2D87C)`. **Every virtual is a shared empty stub** (`0x9E2AC0 ret`, `0x727270 ret 4`, `0x415550 ret 8`, `0xAEF2D0 ret 0xC`). The menu body was stripped. |
| `sTool`, `sToolBase`, `sSkeletonTool` | Same empty shells. |
| `DEVELOP` (`0xCB4A4C`) | Memory-allocator category name (list filled at `0x67D300`). |
| `Item::GROUP_DEVELOP` (`0xD1E054`) | No references. |
| `mDebugFlags` / `mDebugView` / `mDebugZview` / `mDebug` / `mDevelopDraw*` | Reflection property names, not menu entries. |
| `MapSelect` / `<BTN MapSelect>` | Map-screen button guide (floor selection, table `0xCE1780`). |
| `cDebugMoviePlayer` | Movie-player helper. |

### The engine still calls `sGameTool` every frame (usable hook points)

| Slot | Args | Call site | Thread / context |
|------|------|-----------|------------------|
| +0x24 `move()` | none (thiscall) | `sGameMain::frame` `0x67CD00` at `0x67CD37` | game thread; calling game functions is safe |
| +0x28 `draw(cDraw*)` | 1 stack, `ret 4` | `sRender::draw` `0x7227E0` at `0x722A34` | inside the `"SysMenu"` draw layer, between sPrimitive begin (`0x86B310`, vtable +0x2C) and end (`0x86B710`, +0x30); sPrimitive at `*(0xE2E6D0)`. Records into the `cDraw` at `sRender+0x138`; the render thread executes it later |
| +0x18 | none | `0x67CEE8` (late frame) | |
| +0x14 | none | `0x67D0E3` | |
| +0x1C | 1 | `0x67BFCD` | |
| +0x20 | 2 | `0x67BDDB` | |

Install by writing function pointers into vtable `0xCB4CB4` (+0x24 / +0x28) after `VirtualProtect`. This only affects `sGameTool`, not the shared stubs.

## Drawing

* **Game UI:** `rGUI` / `uGUI*`, `cGUIObjText` / `cGUIInstText`, font `ui\00_font\font_eng` (`.gfd`), text from `.gmd`. Arbitrary text needs a custom `.gui` layout.
* **Stock messages:** `0x5D5060(this=*(0xE2DAA4), msgId, 0)`. Yes/no prompt: `0x5D4FE0(0x1D, 0x1E|0x22, 0)`.
* **Debug font:** `system\texture\sysfont_AM_NOMIP` is still loaded by sScene (`sScene+0x2E0`, `0x7FF4A0`). No print routine using it was found.
* **Primitives:** `sPrimitive` / `cPrim` (`0x86B910`, 182 uses). The vertex API is not reversed yet.
* **D3D9 fallback:**
  * Device: `*(IDirect3DDevice9**)(*(uintptr_t*)0xE2D40C + 0x98)`, where `0xE2D40C` is the `sRender*`.
  * Present: called from `sRender::flip` `0x7201B0` at `0x720301` on the main thread, after waiting on `sRender+0xD4`, so the render thread is idle. A second Present is at `0x722D78`.
  * The render thread (`0x723060`) runs Begin/EndScene in `0x7205C0`. Don't hook EndScene.
  * Hook the device vtable's Present (index 17) and Reset (16). Draw an XYZRHW+DIFFUSE quad and `ID3DXFont` text; `d3dx9_43.dll` is already loaded, so `GetProcAddress` gives `D3DXCreateFontA`.

## Actions

* **Room warp:** `sDoorLoad::request` `0x552AE0`, `__thiscall(*(void**)0xDCBEB8, room, entry, doorModelId, doorDir)`, `ret 0x10`. Model 0 means a plain fade. Avoid calling `changeRoom` `0x610C60` directly: its only caller is the door load. Already used by the loader warp (see [[Loader]]).
* **Room phases** (`sRoomControl` at `*(0xDCBEB4)`; current `+0xCC`, pending `+0xD0`; push `0x610E00`, pop `0x610DF0`; ids from the table at `0xDAEEE0`): 0 Init, 1 Main, 2 Message, 3 MessageImm, 4 DoorLoad, 5 SubScreen, 6 Save, 7 UpCut, 8 Option, 9 Change, 10 EventDemo, 11 Map, 12 Movie, 13 Event, 14 Dead, …
* **Save anywhere:** set `*(uint8_t*)(*(char**)0xDCC018 + 0x28) = saveLocId` (sSaveManager), then `0x610E00(*(void**)0xDCBEB4, 6)`. Compare the typewriter opcode `save_point` (`0x51`, `0x57A9D0`), which also checks for an ink ribbon (item `0x37`, `0x4DB130`).
* **Invincibility:** set `unit+0x68C4 |= 0x4000` (lock at `unit+0x67A0`), via `0x512E90(unit, 0x4000)`; clear with `0x512050`. Units: `sPlayer` `*(0xDCBF3C)`, `+0x2C` controlled, `+0x3C` partner. Re-apply every frame. Opcodes `PlayerMutekiSet` `0x117` / `PlayerMutekiReset` `0x118`.
* **Inventory:** `sItem` `*(0xDCBF44)`. `0x4DC8B0 __thiscall(sItem*, charId)` returns the bag. `0x4DB4C0 int __thiscall(bag*, itemId, count)` adds an item and returns the slot or −1; it handles two-slot items. Character id: `0x522AF0` (fastcall on unit).
