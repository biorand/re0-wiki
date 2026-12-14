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

## Adding a setting: what it takes

* **Entry**: hook the builder (`0x5C8980`, or the vtable slot that calls `0x5C8970`) to add an id before Back. Id 6 is free on PC and has a band in `op_wd00`.
* **Choosing it**: catch the id at `0x5CBAE5` (the call to `0x5C7C00`) and open a page, or change the value and go back to the list (state 2). Changing it in place, without a page, needs the list's input hooked instead, so that it doesn't fade out.
* **Showing the value**: the help line is text, so it can say "Door skip: On" in any language with `0x893F80`. A page reusing the Bonus page would show the game's own On/Off pictures, but needs its title and row label as pictures too.
* **Label**: a "Door Skip" picture in the menu's style, per language or English for all, in band 6 of `op_wd00` (and on `op_wd06` for a page). Delivered as a replaced `option_sub_<lang>.arc` (about 1.2 MB each; which of `option.arc` / `option_sub_<lang>.arc` the game reads the texture from is not checked) or as our own texture swapped in at run time.
* **Saving**: a file of the loader's own. The game's options block (`[0xDCC06C]`, saved in `data0.bin`) is not checked for spare room.
