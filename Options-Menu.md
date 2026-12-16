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
* Loose files don't override arc entries ([[Game Data Layout]]), so new label art means a whole-arc replacement, or a texture of our own (a path in no arc, like the item box's sheet) swapped into the GUI with `0x885D40(rGUI, id, rTexture)` ([[Item Box Screen]]).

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

The one page with text labels, but its 8 rows are fixed in code: cursor `+0x26C` wraps at 8 (`0x5C6693`, `0x5C66C8`), left and right each switch on the row with an 8-entry jump table (left at `0x5C6C5C`), and the per-row arrays of 8 (values `+0x270`…`+0x28C`, row instances `+0x2A8`, value texts `+0x308`, mouse hit areas `+0x330`) sit back to back in the object. `option_pc.gui` has exactly 8 row instances (`i_menu_00_pc`…`07`, `i_choice_00_pc`…`07`). Update `0x5C6390` (state `+0x264`: 1 open, 2 fade in, 3 input `0x5C6540`, 4 apply on close, 5 closed); values are applied through `[0xE2D40C]` (`0x602D90`, `0x602D10`, `0x602DB0`); the PC settings live in `%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini` ([[Loader]]). A ninth row would need all of those patched and the GUI file extended.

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
| Door skip | `DoorSkip` | [[Door Skip]] |
| Skip intro video | `SkipIntro` | [[Title Screen]] |
| Disable demos | `DisableDemos` | [[Title Screen]] |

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
```

The game builds that path with `SHGetFolderPathA(CSIDL_LOCAL_APPDATA)` (kept at `0xDC1FA4`) and reads and writes the file one key at a time (`GetPrivateProfileStringA` / `WritePrivateProfileStringA`), so it keeps a section it doesn't know: checked by changing Shadow Quality on the Video page and leaving the game, after which `[ENHANCED]` was still there. The loader reads the section at startup and writes it when the Enhanced page closes.

### Where the game keeps its options (Dec 2026, issue: options not kept / "failed to save")

Two places, written at different times:

* **`config.ini`** (`[GRAPHICS]`, `[DISPLAY]` with the resolution, `[JOYPAD]` with the key bindings `KC_*`, `[Window]`): the `sApp` items (section table `0xD1DEE8`: GAME, GRAPHICS, DISPLAY, ETC, DEVELOP, SOUNDS, CPU, JOYPAD), through the `MtRegistry` at `0xDC1FA0` (path at `+4` = `0xDC1FA4`; `getString` `0x681F40`, read with a fallback `0x681D00`, `setString` `0x6821B0` / `0x682210`, which skip the keys of two override lists at `+0x10C` / `+0x110`). The whole set is written by `0x756A40` **twice only: when the game thread starts** (`0x755D40`, after `sApp::loadItem` `0x756850`, call at `0x755D76`) **and when the game closes** (`sApp::run` `0x7559E0`, after its message loop sees `WM_QUIT`, call at `0x755A6C`, before `SteamAPI_Shutdown` at `0x755B05`). A Video page or Controls page change is applied in memory; it only reaches the file at a clean exit (window closed, or Quit Game: `sMain::exit` `0x759460` sends `WM_DESTROY`). A crash or a killed process loses it.
* **`data0.bin`** (the profile's options with the 20 save slots, through `ISteamRemoteStorage`): leaving the Options list with changed options runs `uGUIOptionTop::move` state 4 (`0x5C7E00`): a "Saving" box (`0x5A77F0(0x11, 5, …)`), then **`sSaveManager::save(0x15, 0)`** (`0x613CB0` at `0x5C7E42`; op 3 on slot `0x15`, which writes the whole file). State 5 (`0x5C7E56`) waits for it, then shows message **`0x11/0x0E`** after a success or **`0x11/0x11` ("Failed to save")** after a failure (`0x613C10` result ≠ 0), and goes on. Nothing is rolled back on a failure: the options stay in memory until the game closes and are gone at the next start. A failed `FileWrite` (`0x8B3AA1`) gives result 9 when `IsCloudEnabledForApp` (`ISteamRemoteStorage012` `+0x4C`), else 2.

Checked with the loader (`staging`, 15 Dec 2026) from the title: Video → resolution 1280×720 → 1280×768, confirm, close: `config.ini` had `Resolution=1280x768` after closing the window. Audio page change, close: op 3 on slot `0x15` ran and message `0x11/0x0E` showed (saved). The loader's `[ENHANCED]` writes (`WritePrivateProfileStringW`, only the `[ENHANCED]` keys) and its file hooks (reads only; writes are never redirected, and `ISteamRemoteStorage` doesn't go through them) don't touch either.

**The cause found: the co-op guest.** On the co-op branch the guest refused every write of the save file, the options save too ([[Co-op]], save guard), so the guest got "Failed to save" (`0x11/0x11`) and lost its `data0.bin` options at every restart. Reproduced with a guest instance (`--join 127.0.0.1`): `coop: sync: save op 3 (slot 21) refused`. Fixed on `t3/enhanced-options-audio-coop`: the options save (op 3, slot `0x15`) goes through on the guest (`--join <this PC's LAN address>`: `coop: sync: the options are saved on the guest`, message `0x11/0x0E`, `data0.bin` written), except when both instances share one `data0.bin` (UDP to the loopback) or a join load borrows a slot. Resolution and key bindings (`config.ini`) were not affected by the guard; they need a clean exit, as without the loader.

### From the pause menu (16 Dec 2026)

The loader adds an **Options** row to the in-game pause menu, between Back and Quit Game. It opens the status screen's own manager (`sSubMenu +0x68`, the in-game list: Enhanced, Display, Audio, Controls, Brightness, Video, Quit Game, Back), with the two things the status screen does for it: the manager's cUnit flags `0x400 | 0x800` (the inventory turns them on at `0x5D8315`), and move line 22, which the pause (mode 6) stops, let run while it is open. Closing it comes back to the pause menu; the options save to `data0.bin` as from the status screen ("Saving", "Saved"), and its Quit Game goes to the title. Details: [[Pause Menu#options-in-the-pause-menu-loader]].

### Checked in game (Windows, December 2026)

From the title and in game: the entry, its help line, the page with its title, Door skip changed with left/right and kept by Confirm or Cancel, the setting read back after a restart, and the real Video page (labels, values, help, title) unchanged afterwards.

15 Dec 2026: a fourth row, Follow default audio device, was tested and then removed on 16 Dec 2026 (the sound always follows the default device, see [[Audio]]).
