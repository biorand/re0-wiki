# Options Menu

How the game's Options menu is built, and what it takes to add a setting to it (asked for the door skip, [#138](https://github.com/biorand/re0/issues/138)). Jan 28 2025 `re0hd.exe` (image base `0x400000`, no ASLR). Static analysis plus one in-game test (below). December 2026.

## Files

* GUI layouts: `ui\11_option\option_<page>` (`rGUI`), in `nativePC\arc\ui\option.arc` and `option_sub_<lang>.arc`, loaded as `arc\ui\option` and `arc\ui\option_sub_%s` (`0x5CC496`, `0x5CC4A9`).

| Page | Class (DTI name) | GUI | Labels |
|---|---|---|---|
| Top list | `uGUIOptionTop` | `option_op` | texture `op_wd00_<lang>_ID` |
| Display | `uGUIOptionDisplay` | `option_ds` | texture `op_wd01` |
| Audio | `uGUIOptionAudio` | `option_as` | texture `op_wd02` |
| Controls | `uGUIOptionKeyConfigPC` | `option_kc_win` | texture `op_wd03`, messages |
| Brightness | `uGUIOptionMonitorTuning` | `option_mt` | texture `op_wd04`, messages |
| Language | `uGUIOptionLanguage` | `option_ls` | |
| Video | `uGUIOptionPcSetup` | `option_pc` | **messages** (`message_option` 86–119) |
| Bonus | `uGUIOptionSpecialSetup` | `option_ss` | texture `op_wd06` |
| (all) | `uGUIOptionBG_Frame` | `option_bg` | |

* **Most labels are pictures.** `op_wd00`…`op_wd06` (`<lang>` = jpn, eng, fre, spa, ger, ita, chT, chS) are 512-wide DXT5 textures with the words drawn in the menu's engraved serif. `op_wd00` holds, in 44-pixel bands, Display, Audio, Controls, Brightness, Language, Video, Auto Upload, Bonus, Quit Game, Back, Options. `op_wd06` holds Video, Auto Upload, Bonus, Auto Upload, Infinite Ammo, On, Off. Only the PC-only Video page draws its labels and values as text, with the font.
* Help lines and the Video page's text are messages in `message\message_option_<lang>` (`rGUIMessage`, in `arc\message\msg_<lang>.arc`; message file 5 for `0x5F2070` / `0x5F2CF0`). 141 messages: 9–18 the top list's help lines, 86–119 the Video rows and values (91 On, 92 Off), 120 "Turn infinite ammo on/off.".
* Loose files don't override arc entries ([Game Data Layout](Game-Data-Layout.md)), so new label art means a whole-arc replacement, or a texture of our own (a path in no arc, like the item box's sheet) swapped into the GUI with `0x885D40(rGUI, id, rTexture)` ([Item Box Screen](Item-Box-Screen.md)).

## Top list (`uGUIOptionTop`, vtable `0xCDF788`)

The list is data: an array of word ids, each drawn as band `id` of `op_wd00`.

| Offset | What |
|---|---|
| `+0x26C` | `i32 ids[10]` |
| `+0x294` | count |
| `+0x298` | scroll offset (6 rows are visible; `option_op` has 8 row instances `i_menu_op_00`…`07`) |
| `+0x29C` | cursor (visible row) |
| `+0x2E0` | help line (message object `iMes_op`) |
| `+0x264` | decided (1: cancel / back) |
| `+0x268` | state (7: fading out after a choice) |

* **Builder** `0x5C8980` (called from `0x5C8970`): 0 Display, 1 Audio, 2 Controls, 3 Brightness, 4 Language (only from the title: manager `+0x4B` == 0), 5 Video, 7 Bonus (in game, when `0xA885B0()+0xC` isn't 1 and a clear bit `0x10`, `0x40` or `0x80` is set, `0x59CEC0`/`0x59CED0`), 8 Quit Game (in game), 9 Back. **6 Auto Upload is never added on PC.** At most 8 of the 10 slots are used, so up to two more entries fit.
* **Layout** `0x5C8C10`: `mTextureRect` = (8, 44·id, 332, 44·id + 44) on both of a row's texture objects. It runs when the list scrolls (callers `0x5C7CB0`, `0x5C8133`, `0x5C84E4`).
* **Help line**: `0x5F2070(help, 5, helpIds[id], 0)`, `helpIds` at `0xCDF8B8` = 9, 10, 11, 12, 13, 14, −1, 16, 17, 18 (Auto Upload has none).
* **Choosing**: Quit Game asks `0x5A78F0(0, 0x8E, 1, 0, 1)`; Back closes; any other id fades the list out (`0x5AA410`, 0.5; `+0x268 = 7`) and the manager reads the id with `0x5C7C00` (9 when cancelled).

## Manager (`uOptionManager`)

State at `+0x54`, dispatch `0x5CBA3A` (table `0x5CC08C`, 22 states). In state 3 it waits for the list (`0x5C1A10`), then switches on the chosen id at **`0x5CBAE5`** (table `0x5CC0E4`): 0 → 4 (Display), 1 → 6 (Audio), 2 → 8 (Controls), 3 → 10 (Brightness), 4 → 12 (Language), 5 → 14 (Video), 7 → 16 (Bonus), 8 → Quit (`+0x4C = 1`, state `0x15`), 9 → close (`0x15`). Each page has a pair of states: open it, then wait until it is done (`0x5BF710`) and go back to state 2 (the list). Id 6 has no case, which leaves the menu black (below). Pages: `+0x15C` the list, `+0x160`, `+0x164`, … `+0x178` Bonus (state 16 `0x5C7990`, 17 `0x5BF710`).

## Video page (`uGUIOptionPcSetup`)

The one page with text labels, but its 8 rows are fixed in code: cursor `+0x26C` wraps at 8 (`0x5C6693`, `0x5C66C8`), left and right each switch on the row with an 8-entry jump table (left at `0x5C6C5C`), and the per-row arrays of 8 (values `+0x270`…`+0x28C`, row instances `+0x2A8`, value texts `+0x308`, mouse hit areas `+0x330`) sit back to back in the object. `option_pc.gui` has exactly 8 row instances (`i_menu_00_pc`…`07`, `i_choice_00_pc`…`07`). Update `0x5C6390` (state `+0x264`: 1 open, 2 fade in, 3 input `0x5C6540`, 4 apply on close, 5 closed); values are applied through `[0xE2D40C]` (`0x602D90`, `0x602D10`, `0x602DB0`); the PC settings live in `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini` ([Loader](Loader.md)). A ninth row would need all of those patched and the GUI file extended.

## Bonus page (`uGUIOptionSpecialSetup`)

One On/Off row: title, `i_menu_00_ss` (the "Infinite Ammo" band of `op_wd06`), `i_choice_00_ss` (On/Off), help `iMes_ss` (message 120). Open `0x5C7990` copies `[0xDCC06C]+0x5C` (the options block, saved with the profile in `data0.bin`) to `+0x268`; input `0x5C74D0` toggles `+0x268` (left/right or a click) and sets the On/Off pictures from the rects at `0xDA0B08` (16 bytes each). A template for a one-setting page.

## In-game test: an extra top-list entry

Title → Options, with the list object found in memory (vtable `0xCDF788`) and `ids` changed from 0, 1, 2, 3, 4, 5, 9 to 0, 1, 2, 3, 4, 5, **6**, 9 (count 8) from outside the game (`WriteProcessMemory`):

* After the next scroll, "Auto Upload" showed above Back with its own band, and the list scrolled through 8 entries. Its help line was empty (help id −1).
* Choosing it faded the menu out and left a black screen; Esc did nothing. The manager has no case for id 6.

## Enhanced settings (the loader)

The loader's own settings ([#138](https://github.com/biorand/re0/issues/138), [#177](https://github.com/biorand/re0/pull/177)) are an **Enhanced** entry, first in the top list above Display, from the title and in game (status screen → Options). It opens a page built on the Video page, with text rows:

| Row | `config.ini` key | Page |
|---|---|---|
| Door skip | `DoorSkip` | [Door Skip](Door-Skip.md) |
| Skip intro video | `SkipIntro` | [Title Screen](Title-Screen.md) |
| Disable demos | `DisableDemos` | [Title Screen](Title-Screen.md) |
| Inventory size | `InventorySize` (`6`, `8`; new games, a save keeps its own) | [Inventory Size](Inventory-Size.md) |
| Item box | `ItemBox` (`NONE`, `TYPEWRITER`, `BOX`; when the game starts) | [Item Box](Item-Box.md) § Settings |
| Item box UI | `ItemBoxUI` (`ON` default, `OFF`; when the game starts) | [Item Box](Item-Box.md) § Settings, [Item Box Screen](Item-Box-Screen.md) |
| Place items on floor | `PlaceItems` (`ON` default, `OFF`; when the game starts) | [Item Box](Item-Box.md) § Settings |
| Full screen mode (Borderless / Exclusive) | `Fullscreen` (`BORDERLESS` default, `EXCLUSIVE`) | [Loader#full-screen-and-alt-1617-dec-2026](Loader.md#full-screen-and-alt-1617-dec-2026): what Display → Full screen does; takes effect at once, also while full screen |

Each setting has an `available` check (its hooks are in); the page shows only those, in this order, and the entry is only added when there is at least one.

### The entry (`optionsmenu.cpp`)

* The builder's vtable slot (`0xCDF79C`, `0x5C8970`) is hooked: after the game's list, id 6 is put first (at most 8 of the 10 slots are used, so it always fits).
* Its help line: id 6's help id is −1, so the hooks on the two help calls (`0x5C866B`, `0x5C8C04`, `0x5F2070`) write "Enhanced settings." through the help object's vtable `+0x5C` (text, length, −1); messages can carry tags such as `<CNTR>`. `0x5F2070` skips a message it set last (file `+0x184`, id `+0x188`), so after writing text the loader sets `+0x188` to −2; otherwise the game's next help line with that id would leave ours on screen.
* Choosing it: the hook on `0x5C7C00` at `0x5CBAE5` turns id 6 into 5 (Video) and marks the Video page as ours until it closes.
* All the menu's hooks are checked before any is written (and put back if a write fails), and the entry is only added when some setting's hooks are in.

### The page (the Video page in our mode)

* `uGUIOptionPcSetup`'s update (`0xCDF450`, `0x5C6390`) is hooked. In our mode the loader runs state 3 itself (the unit's own `0x5EFB50`, then our input: buttons from `0x5EF420` / `0x5EF340` filtered by the manager's `0x5CC570`; Confirm / Cancel masks `sPad+0xB6C` / `+0xB70`; sounds `0x5EECC0` 0x800 / 0x801 / 0x802; fade `0x5AA410`, then state 4), and clears `+0x268` before state 4, so the display settings are never applied.
* The page's own fields, set when its GUI is bound (`0x5C6CD0`): `+0x294` the title instance, `+0x298` the cursor bar, `+0x29C`/`+0x2A0` the arrows, `+0x2A4` the help line, `+0x2A8`/`+0x2C8 + 4n` the row and value instances, `+0x2E8 + 4n` the row labels (child 1 of a row; set to messages 86–106 there), `+0x308 + 4n` the values (child 1 of a value instance), `+0x328`/`+0x32C`/`+0x330 + 4n` the mouse areas of the arrows and rows (children 2).
* Rows: labels and values are value message objects (vtable `0xCE3668`). Text goes in with `0x5F2E40(obj, const char*)`, which keeps the pointer (the strings are static). Unused rows are hidden (`0x5F0030` on `+0x2A8 + 4n` and `+0x2C8 + 4n`). The cursor, highlight and help line use the page's own `0x5C7020`, then our help text.
* Title: `title_pc` is child 1 of the title instance (`+0x294`; a `cGUIObjTexture`, vtable `0xD26138`, texture `op_word06`, rect (0, 0, 400, 54) = "Video"); in our mode its `mTextureRect` (`+0xEC`, setter `0x894C60`) points at (0, 420, 400, 474), where the loader draws "Enhanced", but only when the label was drawn into `op_wd06`.
* Input as the page's own (`0x5C6540`): an arrow's flash (sequence 5) is set back to 1 when it ends (`0x5EF650`), and a click (`0x5EF9F0`, position `0x5EF170`) on an arrow or a row is found with `0x5EF730(unit, instance, area, pos, 1)`. Clicks were not checked in game.
* The state (title object, saved labels) belongs to one page object: the manager can release the page (`0x5CB4FA`) and make another, so it starts again for a different page.
* When the page closes, the labels get their messages back (`0x5F2CF0` with the saved file and id, forced), the rows are shown and the title rect is put back, so the real Video page is as before.

### The label (`optionstex.cpp`)

The labels are pictures, so "Enhanced" is drawn into the textures as they load, in memory. Nothing is written to disk.

* The picture: glyphs of the game's own labels (E from "English", n c h e from "French", a from "Language" in `op_wd05`; d from "Video" in `op_wd00`), each kept to its own connected shape (the "r" of "French" touches the "e"), composed on the baseline, and encoded as DXT5 blocks: `tools/enhanced-label/make_label.py` writes `src/loader/src/enhanced/enhanced_label.h`. The title copy is scaled 36/33 to the title's font. The same picture is used in every language.
* Where: band 6 of `op_wd00_<lang>_ID` (rows 264–307, the "Auto Upload" band no PC player sees) and rows 420–475 of `op_wd06_<lang>_ID` (empty in every language). The game reads them from `arc\ui\option.arc` (all languages; `option_sub_<lang>.arc` was not opened).
* How: `rTexture::load` (`0x895DC0`, `__thiscall(rTexture*, MtStream*)`, `ret 4`; rTexture vtable `0xD26620`, slot 10 at `0xD26648`) reads a 2D texture's pixel data into one buffer with the reader's read (`0x684270`, `ret 8`) at `0x8961AD`, then makes the Direct3D texture (`0x81F360`). The loader hooks the load to note the texture (thread-local: textures load on loader threads) and the read to copy its blocks into the buffer when the resource's path (`cResource::mPath`, a char array at `+0x08`) is one of those textures and its size (`+0xE0` / `+0xE4`) is 512×512.
* A mod that ships `nativePC\arc\ui\option.arc` keeps its pictures (logged); the entry then shows whatever that mod has in band 6.

### Saving

The settings are in an `[ENHANCED]` section of the game's own `config.ini` (`%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini`), in the file's style:

```ini
[ENHANCED]
DoorSkip=ON
SkipIntro=ON
DisableDemos=OFF
Fullscreen=BORDERLESS
```

The game builds that path with `SHGetFolderPathA(CSIDL_LOCAL_APPDATA)` (kept at `0xDC1FA4`) and reads and writes the file one key at a time (`GetPrivateProfileStringA` / `WritePrivateProfileStringA`), so it keeps a section it doesn't know: checked by changing Shadow Quality on the Video page and leaving the game, after which `[ENHANCED]` was still there. The loader reads the section at startup and writes it when the Enhanced page closes.

### Where the game keeps its options (Dec 2026, issue: options not kept / "failed to save")

Two places, written at different times:

* **`config.ini`** (`[GRAPHICS]`, `[DISPLAY]` with the resolution, `[JOYPAD]` with the key bindings `KC_*`, `[Window]`): the `sApp` items (section table `0xD1DEE8`: GAME, GRAPHICS, DISPLAY, ETC, DEVELOP, SOUNDS, CPU, JOYPAD), through the `MtRegistry` at `0xDC1FA0` (path at `+4` = `0xDC1FA4`; `getString` `0x681F40`, read with a fallback `0x681D00`, `setString` `0x6821B0` / `0x682210`, which skip the keys of two override lists at `+0x10C` / `+0x110`). The whole set is written by `0x756A40` **twice only: when the game thread starts** (`0x755D40`, after `sApp::loadItem` `0x756850`, call at `0x755D76`) **and when the game closes** (`sApp::run` `0x7559E0`, after its message loop sees `WM_QUIT`, call at `0x755A6C`, before `SteamAPI_Shutdown` at `0x755B05`). A Video page or Controls page change is applied in memory; it only reaches the file at a clean exit (window closed, or Quit Game: `sMain::exit` `0x759460` sends `WM_DESTROY`). A crash or a killed process loses it.
* **`data0.bin`** (the profile's options with the 20 save slots, through `ISteamRemoteStorage`): leaving the Options list with changed options runs `uGUIOptionTop::move` state 4 (`0x5C7E00`): a "Saving" box (`0x5A77F0(0x11, 5, …)`), then **`sSaveManager::save(0x15, 0)`** (`0x613CB0` at `0x5C7E42`; op 3 on slot `0x15`, which writes the whole file). State 5 (`0x5C7E56`) waits for it, then shows message **`0x11/0x0E`** after a success or **`0x11/0x11` ("Failed to save")** after a failure (`0x613C10` result ≠ 0), and goes on. Nothing is rolled back on a failure: the options stay in memory until the game closes and are gone at the next start. A failed `FileWrite` (`0x8B3AA1`) gives result 9 when `IsCloudEnabledForApp` (`ISteamRemoteStorage012` `+0x4C`), else 2.

Checked with the loader (`staging`, 15 Dec 2026) from the title: Video → resolution 1280×720 → 1280×768, confirm, close: `config.ini` had `Resolution=1280x768` after closing the window. Audio page change, close: op 3 on slot `0x15` ran and message `0x11/0x0E` showed (saved). The loader's `[ENHANCED]` writes (`WritePrivateProfileStringW`, only the `[ENHANCED]` keys) and its file hooks (reads only; writes are never redirected, and `ISteamRemoteStorage` doesn't go through them) don't touch either.

**The cause found: the co-op guest.** On the co-op branch the guest refused every write of the save file, the options save too ([Co-op](Co-op.md), save guard), so the guest got "Failed to save" (`0x11/0x11`) and lost its `data0.bin` options at every restart. Reproduced with a guest instance (`--join 127.0.0.1`): `coop: sync: save op 3 (slot 21) refused`. Fixed on `t3/enhanced-options-audio-coop`: the options save (op 3, slot `0x15`) goes through on the guest (`--join <this PC's LAN address>`: `coop: sync: the options are saved on the guest`, message `0x11/0x0E`, `data0.bin` written), except when both instances share one `data0.bin` (UDP to the loopback) or a join load borrows a slot. Resolution and key bindings (`config.ini`) were not affected by the guard; they need a clean exit, as without the loader. Since `t3/enhanced-config-save` the loader writes them when the Options close ([below](#configini-written-when-the-options-close-loader-16-dec-2026)).

### config.ini written when the Options close (loader, 16 Dec 2026)

Ted's report "options like resolution and input don't seem to save" came from the second-PC co-op tests, where the game was often killed or crashed: Video (resolution, ...) and Controls (key and pad bindings) are `sApp` items, which the game writes to `config.ini` only at a clean exit (above), with or without the loader. The `data0.bin` options were kept because they are saved when the Options close. Branch `t3/enhanced-config-save`, `src/loader/src/enhanced/configsave.cpp` (rules in `configsave_logic.h`, tested by `configsave_test`). No setting: it just works.

**What it does.** When an Options menu closes (from the title, the status screen or the pause menu), the loader compares the `sApp` items with what `config.ini` holds, and if any changed it writes them with the game's own writer, `sApp::saveItem` (our name, `0x756A40`), so the file's format and its other sections (`[Window]`, `[ENHANCED]`) stay as they are. Log: `config: Options closed, 1 config.ini setting(s) changed: written (22.5 ms)` or `config: Options closed, config.ini settings unchanged`. A write takes 22–36 ms (62 keys, one `WritePrivateProfileStringA` each).

**The items** (`sApp *0xE2D82C`: `mpItem[256]` at `+0x144`, `mItemNum` `+0x544`; 62 items in this build). An item (`sApp::Item`, vtable `0xD1E198`): `+0x04` u16 sections (GAME 0x1, GRAPHICS 0x2, SOUNDS 0x4, DISPLAY 0x8, ETC 0x10, DEVELOP 0x20, CPU 0x40, JOYPAD 0x80), `+0x06` u8 type, `+0x08` its `MtProperty` (name `+0x00`, owner `+0x08`, getter `+0x0C`, setter `+0x14`, an index `+0x1C` for the per-button ones), `+0x40` the names of an enum or flags item (`{char* name, u32 value}`, up to a null name). `saveItem` writes each by type:

| Type | Written as | Getter (our names) |
|---|---|---|
| 1 enum | the name of the value (`Resolution=1280x720`, `KC_action=KB_F`) | `MtProperty::getS32` `0x6FD420` |
| 2 flags | the names of the bits set, joined with ` \| ` | `getS32` |
| 3 real | `%f` | `getF64` `0x6FD2C0` (x87) |
| 4 int | `%d` | `getS32` |
| 5 bool | `ON` / `OFF` | `getBool` `0x6FBD60` |

The properties are getter/setter pairs on the owning object, e.g. `Resolution`: getter `0x721870` formats the renderer's (`*0xE2D40C`) width and height (`+0x433E50` / `+0x433E54`) as `%dx%d` and looks it up in the item's names (`3840x2160` 0, `640x480` 1, … `1280x720` 6, … `1440x900` 11); setter `0x724FB0`. The keyboard bindings `KC_front` … `KC_status` (21) are `sPad` (`*0xE2D7C8`) `+0xBD0 + 4*i` (getter `0x6005C0(i)`, setter `0x600C30`), `KeyboardType` is `sPad +0xBB8`; the pad buttons `A` … `RSTICK_HORZ` go through `0x753380` / `0x7541F0`.

**How.**

* `uOptionManager::move` (`0x5CB5A0`, vtable `0xCDFDA8` slot `+0x20` = `0xCDFDC8`) is hooked: after the game's move, the manager's `mState` (`+0x54`) shows the close: state `0x15` (release the pages, `0x5CBD60`) going to 0 (`mEnded` `+0x49` = 1), or to `0x16` after Quit Game. **The manager's move runs on an MT job thread** (move line 22; seen in the log as another thread than `sGamePause::move`'s), so the hook only reports the close.
* The game thread does the rest. `sGameMain::move` (`0x67CD00`, vtable `0xCF8278 + 0x18`, called each frame by the game thread `0x755D40` at `0x755E07`) starts with a call of `sMain::move` (`0x759C70`) at **`0x67CD09`**; the loader redirects it, and after the frame's moves: the first frame snapshots the items (the baseline: what the game wrote just before its frame loop), and the frame after a close snapshots them again and writes if they differ. The baseline is then what was written, so changes made outside the Options (for example a full-screen toggle) are written at the next close too.
* **The exit write.** `sApp::run` writes `config.ini` (`call 0x756A40` at **`0x755A6C`**) on the main thread right after `WM_QUIT`, **without waiting for the game thread**, and then deletes the items (`0x755A87`). The loader redirects that call: it takes the same lock as its own write and sets "exiting" before calling the writer, so a write of ours is never under way while the exit write runs or the items are deleted, and none starts afterwards.
* `saveItem` takes nothing else: it walks the 8 sections (`0xD1DEE8`) and calls `MtRegistry::setString` (`0x682210`) on `0xDC1FA0`, which skips the keys of its override list (`+0x10C`, compared by `0x681FD0`) and calls `WritePrivateProfileStringA`. The profile functions are thread-safe; the game thread's write at startup (`0x755D76`) runs before the frame loop.

**The `data0.bin` options save is separate.** `uOptionManager::isChangedSaveData` (`0x5CB240`) compares, against the copies `start()` made: `sPad +0xBB8` (`KeyboardType`), the 21 keyboard bindings (`0x6005C0(i)`), the Video page's 8 values (`0x5C6E90` on the page `+0x174`, against `+0x130`), and `sGameConfig`'s save data (`0x5451A0`, against `+0x58`). So a Video or Controls change also saves `data0.bin` when the list closes ("Saving", "Saved"), as before; `config.ini` now follows at the next frame.

**Debug: `config_ini=<path>`** in `enhanced-debug.ini` ([Loader#debug-options-enhanced-debugini](Loader.md#debug-options-enhanced-debugini)) hooks the exe's `GetPrivateProfileStringA` and `WritePrivateProfileStringA` imports and sends every call whose file is the game's path (the string at `0xDC1FA4`) to that file instead; the loader's `[ENHANCED]` settings follow it (`enhanced::GameConfigPath`). It is read in the deferred init, before the game builds its path and reads the file. **The test instances share the player's `config.ini`**: `%LOCALAPPDATA%` is the same for every instance, and each launch rewrites it at startup (`0x755D76`), so a test that changes a setting without this option changes the player's.

**Tested** (16 Dec 2026, Windows, instance `F:\re0-coop\p3\A`, `config_ini=` a copy of the player's file with `VSYNC=OFF`; bot keys and memory reads only, no screenshots). A setting was changed in memory (the field the getter reads: `sPad +0xBD0 + 4*10` for `KC_action`, the renderer's width and height for `Resolution`) **before** the Options opened, so the game's own `data0.bin` save didn't run (it compares against the values at `start()`); then the Options were opened and closed with Esc.

| Case | Result |
|---|---|
| Title → Options → Esc ×2, nothing changed | `config.ini settings unchanged`, no write |
| `KC_action` F → G, title Options closed, **killed** (taskkill /F), restarted | the file had `KC_action=KB_G` right after the close (only that line changed); after the restart `KB_G` (71) in `sPad` |
| `Resolution` 1280x720 → 1024x768, the same | `Resolution=1024x768` in the file; after the restart the renderer at 1024×768 |
| Both at once (`KC_action` → H, `Resolution` → 1280x720), killed, restarted | `2 config.ini setting(s) changed: written (30.6 ms)`; both kept |
| In game (slot 16 loaded from the title), Esc → pause → Options → Esc ×2 | written (22.5 ms) on the game thread (start address `0x755D40`); the top list went 2, 3, 7 (no state 5: no `data0.bin` save); killed and restarted: kept |
| Clean exit (`WM_CLOSE`) | the file rewritten by the game, byte-identical (856 bytes) |
| `WM_CLOSE` posted in the manager's one-frame state `0x15` | clean exit, no write of ours (the exit came first), the file has the new value (the game's exit write) |
| Negative control: unmodified `staging` (6d2fa9b), `KC_action` changed, Options closed, killed | the change was not in the file |

Build 0 warnings, `ctest` 12/12. Times: launch → title menu 17–19 s; title Options open 0.6 s, close 1.75 s; a full cycle (launch, change, Options, kill, restart, check) 36 s; load slot 16 from the title → playable 16 s; pause → Options → back 4.3 s; clean exit 0.7 s.

One mistake on the way: in a first in-game run the binding was changed while the list was open, so `isChangedSaveData` was true and the game saved its options to `data0.bin` (`sSaveManager::save(0x15)`, the real Steam file). It was put back the same way at once (the binding set back to `KB_F`, the options saved again). Change settings before `start()` when testing, or use a guest profile.

### From the pause menu (16 Dec 2026)

The loader adds an **Options** row to the in-game pause menu, between Back and Quit Game. It opens the status screen's own manager (`sSubMenu +0x68`, the in-game list: Enhanced, Display, Audio, Controls, Brightness, Video, Quit Game, Back), with the two things the status screen does for it: the manager's cUnit flags `0x400 | 0x800` (the inventory turns them on at `0x5D8315`), and move line 22, which the pause (mode 6) stops, let run while it is open. Closing it comes back to the pause menu; the options save to `data0.bin` as from the status screen ("Saving", "Saved"), and its Quit Game goes to the title. Details: [Pause Menu#options-in-the-pause-menu-loader](Pause-Menu.md#options-in-the-pause-menu-loader).

### The Controls page and the players' controls (17 Dec 2026)

Found for the co-op guest's crash and its lost controller type ([Co-op#the-guests-crash-in-the-controls-page-the-guests-options-at-every-start-the-guests-quit-game-branch-t3coop-b1-settings-quit](Co-op.md#the-guests-crash-in-the-controls-page-the-guests-options-at-every-start-the-guests-quit-game-branch-t3coop-b1-settings-quit)). Read from a memory dump of the running game.

* **The page** `uGUIOptionKeyConfigPC` (vtable `0xCDEE18`, the manager's `+0x168`): state `+0x268` (3 the gamepad view, `moveMain` `0x5C2900`; 4 the keyboard view, `0x5C1F90`; `+0x270` picks which one it goes back to, 1 when the last input was the keyboard), row `+0x26C` (0 control type, 1 the next setting, 2 vibration), values `+0x274` (control type 0..4), `+0x278`, `+0x27C`, `+0x280` (keyboard type), `+0x288` the type it opened with. Left/Right on row 0 call `sGameConfig::setControlType` at once (`0x5C2CA8`, `0x5C2E28`); Confirm runs `applyParam` (`0x5C18D0`: the control type, `sGameConfig +0x38`, vibration, the keyboard type through `0x600C50`) and closes; Cancel sets the opening type back (`0x5C2F45`) and closes.
* **Where it is kept**: the control type is `sGameConfig +0x34` (`*0xDCC06C`), part of `sGameConfig::SaveData` (16 dwords, `outputSaveData` `0x545360`, `inputSaveData` `0x544FC0`), the start of `data0.bin`'s system data, saved with the options when the list closes; not in `config.ini`. The keyboard bindings and `KeyboardType` are `config.ini` items (above).
* **`sGameConfig::setControlType`** (`0x5453F0`) stores `+0x34` and calls **`sGamePad::setControlType(ch, type)`** (`0x600AB0`) for players 1 and 2: `sGamePad +0xBA0 + 4*ch` = type, a new gamepad half (`0x5FD0E0` / `0x5FD140`, 0x40 bytes) replaces `+0xBA8` / `+0xBB0`, and new players' controls (`0x5FE3E0`, 0xC bytes: a gamepad half and a keyboard half) replace `+0xC24` / `+0xC2C`. **The old objects are deleted** (vtable `[0](1)`). The keyboard type's setter (`0x600C50`, our name `setKeyboardType`) does the same with the keyboard halves (`+0xBBC` / `+0xBC4`, `0x5FE400` / `0x5FE430` from the bindings `+0xBD0` or the defaults `0xCE5468`) and the players' controls. Its other callers: `inputSaveData` (`0x545055`, `0x545063`), the title's press-start (`0x5ED0AB`..`0x5ED0C6`), sGamePad's start-up (`0x5FFD53`, `0x5FFD5E`).
* The page runs on move line 22's job thread, so in single player these deletes happen while the game is paused. The loader (`padsettings.cpp`) sends the calls that can come while the game plays (`0x545401`, `0x54540F`, `0x545055`, `0x545063`, `0x5C1970`) to the game thread after the frame's moves: off the game thread the value is stored at once (`+0xBA0`, `+0xBB8`) and the rebuild follows (`options: player 1's control type 3: the players' controls made on the game thread`).
* **The system data's apply** `cSaveManager::applySystemData` (`0x612910`): copies the file header's system data (`+0x23A720`, 0xA8 bytes) to `mSystem + 8`, then `sGameConfig::inputSaveData`, a text-language fix-up (`setTextLanguage` `0x5455D0`) and `sExtraData`'s unlocks (`0x586FD0`). `execLoad` (`0x612E30`) calls it for types 0x15 (with all 20 slots' `applyGameData`, the title's read) and 0x18; type 0x16 only copies the mirror. The loader watches its calls (`0x612B4F`, `0x612F76`, `0x61302D`, `0x6135DC`) to know whether this process applied the file's options: a co-op guest that joined from "Press any key" hadn't.
* **The owner check** (`0x612600`): the file header's `+0xA0` must be this Steam user (`SteamUser()->GetSteamID()`), or a read or save ends with result 5. The system data save copies the header from `mSystem` before it sets the owner there, so a save from an empty `mSystem` writes owner 0.

### Checked in game (Windows, December 2026)

From the title and in game: the entry, its help line, the page with its title, Door skip changed with left/right and kept by Confirm or Cancel, the setting read back after a restart, and the real Video page (labels, values, help, title) unchanged afterwards.

15 Dec 2026: a fourth row, Follow default audio device, was tested and then removed on 16 Dec 2026 (the sound always follows the default device, see [Audio](Audio.md)).
