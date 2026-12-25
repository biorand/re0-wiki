# Loader code layout

Since [#184](https://github.com/biorand/re0/issues/184), the [Loader](Loader.md)'s sources (`src/loader/src/`) are laid out like a decompilation of `re0hd.exe`. Each function of the exe that the loader calls has a typed wrapper, so a C++ implementation could replace it one day without its callers changing. The layout follows the game's own source tree where the exe still shows it (see [Executable](Executable.md) § Original source tree).

| Folder | Namespace | What goes in it |
|---|---|---|
| `interop/` | `interop` | Calling into the exe: `interop::call`, `interop::vcall`, `interop::ref` (`interop.h`, header only). |
| `game/` | `game` | The game's code. It mirrors the original `prog\game\` tree (`game/door/sDoorLoad.cpp` is `prog\game\door\sDoorLoad.cpp`). It holds classes with their field layouts, globals, and wrappers. The original code uses a `game` namespace too (`game::rPrefetchListPS3`). |
| `mt/` | `mt` | MT Framework (the engine). The exe has no paths for it, so the folders are ours. |
| `enhanced/` | `enhanced` | Everything we add: the proxy, mods, patches, the features (door skip, the title settings, the item box, the Options menu's Enhanced page), the debug menu, the bot, co-op. It was `biorand::` and `src/loader/src/` before #184. |

`enhanced` uses `game` and `mt`; `game` and `mt` never use `enhanced`. Hooks (redirected calls, jumps and vtable slots) belong to the feature that needs them, in `enhanced/`, with the helpers in `enhanced/hook.h` (`BranchGoesTo`, `RedirectBranch`, `SlotHolds`, `RedirectSlot`). Each of them checks what is there before writing.

## Files and names

* One class per file, named after the class (`sDoorLoad.h`, `sDoorLoad.cpp`), in the folder of the original's `__FILE__` path when the exe has one. If it doesn't, the folder is a guess, and the file's first comment says so.
* Class names are the game's `MtDTI` names wherever there is one (`uGUITitle`, `sGamePad`). A name of ours says so in the file's first comment (`mt::cTimer`).
* MT Framework prefixes: `s` system (singleton), `u` unit, `c` class, `r` resource, `a` area, `Mt` engine core. Members are `mName` (as the engine's own property names, such as `mFadeEnable`), and we write pointers as `mpName`. Methods are `camelCase`.
* A singleton's global is a static member: `static inline sDoorLoad*& instance = interop::ref<sDoorLoad*>(0xDCBEB8);`.

## Wrappers

```cpp
// sDoorLoad.h
/// Whether the door's motion has finished. State 5 waits for it.
/// @address 0x551C70
bool motionDone();

// sDoorLoad.cpp
bool sDoorLoad::motionDone() { return interop::call<0x551C70, &sDoorLoad::motionDone>(this); }
```

* `interop::call<Address, &F>(args...)` takes its signature from `F`, the wrapper itself: the return type, the parameter types and the calling convention (a member function is `__thiscall`, a free function `__cdecl`). The types are written once. With MSVC, a wrapper that only passes its arguments on compiles to `mov eax, Address; jmp eax`.
* `interop::vcall<0x44, &F>(self)` calls through the object's vtable (byte offset `+0x44` = slot 17), for virtual functions that subclasses override.
* There is no `__stdcall` support yet. GCC treats the calling convention as an attribute of the function type, and whether a template can match on it there is untested. Add it, and test it with both compilers, when the first wrapper needs it. With MSVC, a `__stdcall` wrapper given to `interop::call` doesn't compile.
* A wrapper's body is one line. The wrappers of a `.cpp` are in address order, so the file reads like the exe.
* A field is a real member at its offset, with padding (`uint8_t _28[0x2C - 0x28];`) for what isn't known, and a `static_assert(offsetof(...))` for each named field.

## Doc comments

Doxygen `///`, with a summary first, then `@param` / `@return`, then the address:

| Tag | For |
|---|---|
| `@address 0x5EDA00` | a function or a global |
| `@address vtable 0xCE2A08` | a class (its vtable) |
| `@address vtable +0x44` | a virtual function called through the vtable |

A field has a `///< +0x27C, ...` comment. The addresses are for the Jan 28 2025 build, as everywhere on this wiki.

## Checked by a test

`test/layout_test.cpp` reads `src/game` and `src/mt` and fails when:

* `interop::call` appears outside a one-line wrapper, or a wrapper calls with another function's signature (`sDoorLoad::update` calling with `&sDoorLoad::changeRoom`);
* a `.cpp`'s wrappers aren't in address order;
* an address given to `interop::call` or `interop::ref` has no `@address` tag in a header;
* an address is tagged twice, or used twice.

`test/interop_test.cpp` (Windows: MSVC, and MinGW under Wine) checks that the calls use `__thiscall` and `__cdecl` as the game expects, and that `vcall` uses the right vtable slot.

## Converted so far

| Feature (`enhanced/`) | Uses |
|---|---|
| `title.cpp` (Skip intro video, Disable demos) | `game::uGUITitle`, `game::sFade`, `game::uGUIFade`, `mt::cTimer` |
| `doorskip.cpp` ([Door Skip](Door-Skip.md)) | `game::sDoorLoad`, `game::sGamePad`, `game::cPlayerPad` |
| `debugmenu.cpp`, Save game only ([Debug Menu#save-game-refusals](Debug-Menu.md#save-game-refusals), 15 Dec 2026) | `game::room::sRoomControl` (`cRoomPhaseManager`), `game::save::sSaveManager` / `cSaveManager`, `game::area::aGame` / `aInGameStart` / `aTitle`, `mt::sArea` (copied unchanged from the co-op branch) |
| `pausemenu.cpp`, `deathreload.cpp` ([Pause Menu](Pause-Menu.md), 16 Dec 2026) | `game::pause::sGamePause`, `game::gui::uGUIPause`, `uGameGUI`, `cGUIObjMessageGame`, `sGameGUI`, `uOptionManager`, `sSubMenu`, `uGUITitle`, `game::unit::sGameUnit`, `game::room::sRoomControl`, `cRoomPhaseExit`, `game::area::aInGameStart`, `aTitle`, `aGame`, `game::save::sSaveManager`, `game::game_info::sGameInfo`, `game::extra::sExtraData`, `game::pad::sGamePad`, `mt::uGUI`, `mt::cGUIInstance`, `mt::sKeyboard`, `mt::sArea`. `sGamePause`, `sGameOver`, `sGameInfo`, `sGameUnit`, `uGameGUI`, `sSubMenu`, `uGUISubMenu`, `sGameGUI`, `rGUIMessage` start from the co-op branch's files |
| `display.cpp` ([Loader#full-screen-and-alt-1617-dec-2026](Loader.md#full-screen-and-alt-1617-dec-2026), 17 Dec 2026) | `mt::sRender` (`setFullScreen`), `mt::sApp` (the window, `doRequest` and its device requests), `mt::sKeyboard` (`move`). Hook glue only in `enhanced/`: the three `doRequest` call sites, the `sKeyboard::move` call site, the exe's `SetWindowPos` / `ScreenToClient` imports, `IDirect3DDevice9::Present`'s slot |
| `audio.cpp` ([Audio](Audio.md)) | no exe addresses: the hooks are the exe's `CoCreateInstance` import and `XAudio2_7.dll`'s vtables (`enhanced/xaudio27.h` declares the 2.7 ABI) |
| `coop/` ([Co-op](Co-op.md), branch `t3/coop-layout`, 15 Dec 2026) | flags: `game::sFlag`, `mt::sSound`; bags and floor items: `game::sItem` (`Bag`), `sItemPut`, `uItem`, `sGameChara`; save and state: `game::cSaveManager`, `sSaveManager`, `uGUISave`, `sGameState`, `sGameUnit`, `sSceneInfo`, `cScene`, `mt::sArea`, `aTitle`, `aInGameStart`, `aGame`; players: `game::sPlayer`, `uPlayerBase`, `cPlayerThink`, `uCharaBase`, `uGameModel`, `sEventCollision`; enemies: `game::uEnemyBase` (`HitInfo`), `uEnemy10` (zombie), `uEnemy43` (Marcus's leech form), `uEnemy47` (Queen Leech), `cCharaResource`, `mt::rModel`; room scripts: `game::sTrigger` (`Thread`, `Record`, `sOps`, `sConditions`), `sGamePad::getPlayerInput`, `cPlayerPad::actionPressed`, `mt::sMain`; rooms: `game::sRoomControl`, `cRoomPhaseManager`, `sArrange`, `sSubMenu`, `mt::sApp`; GUI: `game::sDialog`, `uGUIDialog`, `sGUIMessage`, `uGUIInGameMessage`, `uGUITitle` (`Menu`, `mIdleTimer`), `sGameOver`, `sAccountManager`, `sGamePause`, `playGuiSound`, `mt::rMotionList` |

The other features (`bot.cpp`, `debugmenu.cpp`, the item box, the Options menu) still use raw addresses and are converted later, one at a time.

### Co-op notes

* Co-op has its own `enhanced::coop::game` namespace (the network format of a player's state), so the co-op sources write `::game::` and `::mt::`.
* What stays in `coop/` is hook glue: call sites, vtable slots and the byte patterns checked before a patch (`kSwapPlayerCallSites`, `kDamageSlots`, the five enemy routine thunks, the op and condition table hooks, the `fatalAssert` entry jump), plus each hooked function's address next to its site, so the check can compare the call's target. The hook calls the original through the wrapper (`roomControl->requestPhase(phase)`), which is safe because only the call site or the slot was redirected.
* The portable headers (`room_sync.h`, `sync_format.h`, `flag_sync.h` and the other `*_format.h` / policy headers) keep their byte offsets: they are built and tested natively on Linux and never include `game/`. `room_sync.h`'s `ArrangeView` reads `sArrange`'s nodes as bytes.
* Still raw in `coop/`, for want of a class: the projectile's shooter (chara `0x72`, `+0x67B4`, `getShooter` `0x533900`), and in `enemy_glue.cpp` the Centurion's motion-event call (`0x4861C0`) and the target choices (`0x421B20`, `0x444470`), which the hooks call by the address they replaced. `lobby.cpp` and `steam_link.cpp` keep the Steam ABI.
* A subclass with data (`uPlayerBase`, `uEnemyBase`, `uItem`) isn't standard-layout, so GCC warns about `offsetof` on it (`-Winvalid-offsetof`). Its header turns the warning off around the class with `#pragma GCC diagnostic`. `uCharaBase` derives from the empty `uGameModel` and stays standard-layout.
* A wrapper keeps the original's return width where a caller reads `al` only: `sFlag::setEnemyFlag` and `uCharaBase::alive` return `uint8_t`, not `bool`.
