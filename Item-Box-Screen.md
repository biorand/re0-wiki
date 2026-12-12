RE1HD's item box list in RE0 ([#133](https://github.com/biorand/re0/issues/133)). RE0 loads and draws RE1HD's own list GUI, `other_box`, after two changes to the file. The loader shows it with a GUI unit of its own, over the inventory's box window while the item box is open ([[Item Box]]). Addresses are for the Jan 28 2025 build.

Code: `src/BioRand.RE0/Mod/ItemBoxList.cs` (the file conversion), `src/loader/src/itemboxscreen.cpp` (the unit), `src/loader/src/itembox.cpp` (rows, keys).

## What the player sees

* An RE1HD paper panel with 8 rows of icon, name and count covers the box window (the left window), with a `PAGE n / m` label and page arrows. The player's bag, the item commands and the message bar stay in view.
* The list holds the box's items in slot order, a page at a time. The name under the box window's cursor is yellow. Items in the box window (the 6 slots the game shows) are white, the rest grey. With the cursor on an empty slot after the last item, a `- - -` row shows where a deposit goes.
* In the box window, Up and Down move one item, and Left and Right turn a page (8 items).
* Deposits, withdrawals and swaps stay the game's exchange. The list redraws after each one. Each frame, the list's unit also reads the box window's six slots. A change the game made there without an organize pass shows once it has held for two frames, because the main thread writes the window while the unit moves.
* The highlight shows only while the cursor is in the box window: the inventory menu's state (`+0x294`) is 7. The page follows the box window's cursor in every state, so it stays put while the player's bag or a command list has the focus (the game moves that cursor in state 7 only; the loader also does, in a two-slot exchange). While the list is up, clicks in the box window do nothing (see Keys and mouse).
* Counts are shown as in the bag (see Counts). Down stops at the empty row after the last item. A hole left by `MakeRoomForTwoSlot` has no highlight.
* The list's files, built from RE1HD's `map.arc`, are committed and embedded in the randomizer (`src/BioRand.RE0/data/itembox/`, biorand/re0#158). Every seed with either item box gets them unless `itembox/list` is off ([#161](https://github.com/biorand/re0/issues/161)), the cloud agent's too; RE1HD isn't needed to make a seed. `tools/itembox-data/build.cs` rebuilds them (see `tools/README.md`).

## GUI files

Both games keep their menu layouts in MT Framework `.gui` files (type hash `22948394`, magic `GUI\0`).

| Game | Version (`+0x04`) | Example |
|---|---|---|
| RE1HD | `0x00021F13` | `id\e_rom\common\gui\sub\other_box` |
| RE0 (Jan 28 2025 build) | `0x00022013` | `ui\20_sub\sub` |

The rGUI loader rejects other versions (`cmp [ecx+4],0x22013` at `0x885CAE`). Apart from the version, RE1HD's file loads as it is, and every object class it uses exists in RE0.

### Header

| Offset | Content |
|---|---|
| `+0x00` | `GUI\0` |
| `+0x04` | version |
| `+0x08` | file size |
| `+0x10` | hash, given when binding the file to a unit (other_box: `0x5407BA04`) |
| `+0x18`…`+0xA0` | counts; see below |
| `+0xA4`…`+0x120` | 32 section offsets (from the start of the file) |

Counts and sections found so far:

| Count at | Section | Entry size | Content |
|---|---|---|---|
| `+0x18` | 0 | `0x18` | animations |
| `+0x24` | 2 | `0x24` | objects (id, ?, next, child, name, type hash, …) |
| `+0x38` | 4 | `0x10` | params: type, 0, name, value |
| `+0x44` | 6 | `0x24` | instances (`+0x10` param count, `+0x14` name, `+0x1C` first param) |
| `+0x48` | 7 | `0x14` | sequences |
| `+0x70` | 17 | `0x40` | textures (path) |
| `+0x74` | 18 | `0xC` | **fonts**: id, rFont* (set when loaded), path |
| | 24 | — | string table (names and paths are offsets into it) |
| | 27 | — | 32-bit value pool |
| | 28 | — | float rect / vector pool |

A param's value is often an offset into a pool, not the value itself. Type 2 (`PosX`), type 4 (`FontSize`, `Color`, `mTextureRect`) and type 8 (`Font`) point into section 27 or 28. For example, other_box's messages have `Font` = 4, and section 27 holds 0 at offset 4, so their font is font 0. Object classes are hashed by name (crc32-based) in the object entries.

### The two changes (ItemBoxList.ConvertGui)

1. Version `0x21F13` → `0x22013`.
2. A font table. bhd.exe gives its messages their fonts, so RE1HD's file has none (count `+0x74` = 0), and in RE0 its messages draw nothing. The generator appends `ui\00_font\font_eng` (the only font in RE0's `ui\20_sub\sub`) to the end of the file. Then, 16-byte aligned, it appends a one-entry table `{0, 0, path offset}`, with the path offset relative to the string section. The header gets the table's offset (section 18), a count of 1 and the new size. The loader (`0x886AE8`) loads the font (rFont DTI `0xE2EB5C`) into the entry's `+4`.

`font_eng` is the only font in every language's `ui\20_sub\sub`, and it draws the other languages' names too. Checked in game with the list in Japanese (ハンドガン, 調合したハーブ, 列車のカギ) and Simplified Chinese (手枪, 冲锋枪子弹, 绿色药草): names, counts and the message bar draw as in English. The game's text language is Options → Language (English, Français, Español, Deutsch, Italiano, Trad. Chinese, Simp. Chinese, Japanese). It is saved in `data0.bin`, not taken from Steam's language.

A message object's `+0xFC` is a font **id**, not a pointer. At draw time `0x892500` looks it up in the unit's rGUI font table (`0x885B50` compares the entry's `+0`). With no rGUI, it uses the system fonts `[0xE2DAA4]+0x34`. Writing an rFont pointer there breaks the lookup.

### RE1HD's files

The list is in `nativePC\arc\id\e_rom\subscr\map.arc`:

| Resource | Type | Size |
|---|---|---|
| `id\e_rom\common\gui\sub\other_box` | `22948394` | 27248 |
| `id\e_rom\common\tex\jpn\sub\map\map_00_ID_HQ` | `241F5DEB` | 2097172 (the panel) |
| `id\e_rom\common\tex\common\dummy\dummy_00_ID` | `241F5DEB` | 532 (placeholder for icons) |

`.tex` version `0x9D` is the same in both games. The mod ships the three as loose files under `nativePC\` (the loader's mod overlay serves them), and the loader turns the list on when the mod has `nativePC\id\e_rom\common\gui\sub\other_box.gui`.

### other_box

* Instances, in table order (the index `GetInstance` takes): 0 `i_black`, 1 `i_panel01`, 2 `i_cursor_l`, 3 `i_panel02`, 4 `i_panel03`, 5 `i_cursor_r`, 6 `i_panel04`, 7 `Null`. `i_panel01` is the panel at (640, 360) on the 1280×720 screen. `i_panel02`–`04` are the panels the page-turn sequences slide in. `i_cursor_l` (235, 310) and `i_cursor_r` (900, 310) are the page arrows.
* Objects of the `a_panel` animation (the index `GetChild` takes): 0 `a_panel`, 1 `bg`, 2 `txt_page`, 3–10 `txt_item_name01`–`08` (cGUIObjMessage), then `icon_itemNN` (cGUIObjTexture) and `txt_item_numNN` (cGUIObjMessage) in turn, 11–26.
* Sequences: 1 `Start`, 2 `End`, 3 `START`, 4 `LOOP`, 5 `Switch0`, 6 `LEFT_ROLL`, 7 `RIGHT_ROLL`, 8 `END`.
* The icons draw texture ids 7, 6, 5, 4, 3, 12, 11, 10 (`icon01`–`08`), with `mTextureRect` (0, 0, 128, 104) of RE1HD's 128×128 icons.

### RE0

The whole sub menu is one file, `ui\20_sub\sub` (168160 bytes), in `nativePC\arc\ui\sub_menu_<lang>.arc`. Its item windows are two mirrored inventories, `L` and `R` (`i_item_window_L`/`R`, `i_item_b_*`, `i_item_s_*`, `iNum_item_*`, `iF_item_cursor_*`), with the sequences `DEFAULT`, `CHANGE1`–`4`, `FADE_IN`, `FADE_OUT`, `SELECT`, `DISABLE` and the variable `vS_SWITCH`. Item icons are `ui\12_item\tex\<xx><id>_ID` in `nativePC\arc\ui\item_tex.arc`: 100×80 DXT5 (200×80 for two-slot items).

## A GUI unit of our own

The loader makes a `uGUICommonBG_Black`, the smallest GUI unit (the base class and nothing else), with a copy of its vtable.

| What | Address / slot |
|---|---|
| `uGUICommonBG_Black` newInstance (cdecl, returns the unit) | `0x5A0AB0` |
| its vtable (56 slots); the GUI base vtable / ctor | `0xCD97F0`; `0xCE2EA8` / `0x5EEBB0` |
| slot 8: move, every frame while the unit moves (base `0x5A0AA0`: polls the resource requests) | ours: base move, then the rows |
| slot 55: called once the requested resources are loaded | ours: bind the rGUI |
| slot 26: open the bound GUI (`0x884560`, arg `true`) | called after binding, as `0x5A0B43` does |
| slot 41: set sequence (`0x884620`, args sequence*, bool) | sequence 1 when shown |
| request a resource: `0x5EECF0(unit, {dti, path, 0, 0})`; rGUI DTI | `0xE2E8DC` |
| loaded resource `i`: `0x5EF550(unit, i)`; rGUI flags `+0x50` bit 0 = loaded | |
| bind: `0x5F05E0(unit, rGUI, header hash, 0)`; the bound rGUI | unit `+0xF0` |
| find a sequence by id: `0x883880(unit, id)` | |
| priority: `0x5F0570(unit, value)` | the sub menu uses `0x2625A00`; ours `0x2625A10` |
| unit manager; register; add to a move line | `[0xE2D434]`; `0x652AD0(mgr, unit)`; `0x726EC0(mgr, 0x16, unit, 0, 0)` |
| unit flags `+0x0C` | set `0x2000` at creation; `0xC00` = moves and draws |

The unit is created where the inventory manager (`[0xDCEBD0]`, setup `0x5D7C60`) creates its own units, at `0x5D7E61`. Adding a unit to line `0x16` from inside that line's move hangs the game. The move and on-loaded slots run on worker threads, not the main thread. The loader passes the rows to them under a mutex, and never holds it while game code runs under a guard.

### Objects

| What | Address |
|---|---|
| instance `i`: `0x5EF150(unit, i)` (array at unit `+0xF8`) | |
| child `i` of an instance: `0x5EF240(unit, inst, i)` (array at inst `+0xE8`) | |
| show / hide an **instance**: `0x5F0030(unit, inst, bool)` | crashes on child objects |
| instance `PosX` / `PosY` (`+0xA0` / `+0xA4`): setters | `0x880610` / `0x880640` |
| message text: `0x893F80(obj, text, length)` (vtable slot 22 `0x888950` lays it out; glyph data `+0xB0`, size `+0xB8`/`+0xBC`) | |
| message from sGUIMessage: `0x5F0170(unit, obj, file, index)`; file 2 = `message_item_name`, index = item id | |
| message `Color` (`+0xC4`, 0xAABBGGRR): `0x893810(obj, const u32*)` | |
| message `Font` id `+0xFC` (`0x893C50`), `FontFilter0`/`1` `+0x110`/`+0x114` (`0x893B90`/`0x893BD0`), `FontSize` `+0xC8`/`+0xCC` | property list `0x88E456` |
| texture `Texture` id: `0x894C00(obj, id)`; `mTextureRect` (`+0xEC`, 4 floats, pixels): `0x894C60(obj, const float*)` | |
| swap a texture of an rGUI: `0x885D40(rGUI, id, rTexture)` (returns the old one) | |
| an item's icon texture: `0x5D79B0(inventory manager, item id)`; AddRef / Release | `0x71BE40` / `0x71C1E0` |
| class vtables: cGUIObjMessage `0xD26218` (size `0x160`), cGUIObjTexture newInstance `0x893210` (size `0x110`) | |

The sequences animate the panel's position, so the loader sets `PosX`/`PosY` again every frame: 182 left and 16 up from the file's positions. A zero `mTextureRect` draws nothing, which is how an empty row hides its icon.

## Code layout

* `itembox_list.h` (unit tested in `test/itembox_test.cpp`): `RowsOf` (the rows of the box's slots with the window laid over them), `RowOfSlot`, `HighlightRow`, `PageOf` (the page and highlight for the cursor and focus), `TurnPage` (where a page turn puts the window's top and cursor), `RemapListKeys`, `CountText`.
* `itemboxscreen.cpp`: the unit. `Available()` is true once the GUI is bound and nothing failed. Before that, the keys are the game's. A fault while drawing hides the list and turns it off for the session.

## Counts

The bag shows an item's count only when `0x4DC9C0` (`u32 __stdcall(item id)`, `ret 4`) gives it a count colour, `0xRRGGBBAA`:

* IDs up to `0x29` go through a palette index table at `0xCC75C8` into the palette at `0xCC7670`, where entry 0 is 0 (no count).
* `0x37` (ink ribbon) and `0x5A` give `0x89BEC5FF`; `0x5B` gives `0x87BC7AFF`.
* Every other ID gives 0.

The bag's draw (`0x5E6D80`) passes the count to `0x5DC090(numberObj, id, count)`, which draws it as follows:

* `0xFFFF` draws the infinity sprite (rect `{94, 32, 126, 64}` at `0xDA3CF0`).
* IDs 11, 12 and 40 (the sub-machinegun and its ammo) draw a percentage, then a `%` sprite (`0xDA3D00`). The percentage is `count × (float)(1/300)` (`0xCBFB30`) `× 100` (`0xCBA728`), in single precision, then rounded up by `0xC47CB0`, the CRT `ceil` with control word `0x1B3F`. For example, 100 rounds becomes 34%.
* Everything else draws the number.

The list writes the same as text (`∞` is in `font_eng`), in the count colour (message colours are `0xAABBGGRR`).

## Menu state

The inventory menu's state `+0x294` selects its update at `0x5E1E8E` (`jmp [eax*4 + 0x5E5794]`, states 0 to 11). State 7 (`0x5E3B74`) runs the partner's bag's cursor, which is the box window's while the box is open.

## Keys

The partner's bag's cursor handler tests the direction keys in `ebx` at `0x5E3BC5` (`test ebx,0x10010`; edi = the inventory menu, the cursor is at menu `+0x2BC`). The bits are Up `0x10010`, Down `0x40040`, Left `0x80080` and Right `0x20020`. While the list is shown, the loader remaps them first (`RemapListKeys`). Up becomes Left and Down becomes Right, because the game's Left and Right go one slot, scrolling the box at its first and last slots. Left and Right turn a page: the loader moves the box window and cursor to the item 8 rows away, then redraws and plays the cursor sound.

The mouse: after the keys, the same handler calls `0x5EF9F0` at `0x5E3EE5` (`E8 06 BB 00 00`). It returns `[[0xE2E16C]+0x40] & 1`: that byte is a mask of the mouse buttons pressed this frame (other code tests it with `test byte [eax+0x40],3/2/4`; `0x807AB0` builds the same kind of field as `(prev^cur)&cur`), so bit 0 is a left click. On a click, the handler hit-tests the box window's slot objects (`menu+0x4F4`, `+0x500`). A click on another slot moves the cursor there; a click on the cursor's slot jumps to `0x5E3FC0`, the confirm key's target (take or exchange the item). Mouse moves alone do nothing here.

While the list is up, the loader's call there returns 0, so clicks in the box window (under the list) do nothing; the keys still work. Checked in game with `mouse_event` left clicks while exchanging from the player's bag: without the list, a click on the box window's first slot exchanged that item at once; with the list, the same clicks left the cursor and the box as they were. The site is optional: if its bytes differ, the loader logs `itembox: note: unexpected code at 0x005E3EE5 (partner bag: mouse clicked): …` and installs the rest of the item box without it.

## Verified in game

Jan 28 2025 build, gbe_fork, a generated Typewriter seed with the list, room `tr04`, 9 items in the box:

* **Counts:** 0, ∞, 34%, 50% and 1, in the bag's colours; nothing for herbs and keys (see Counts).
* **Keys:** Down stops at the empty row; Left and Right turn a page.
* **Highlight:** only while the cursor is in the box window. The page stays on the cursor's page when the focus moves to the player's bag or a command list.
* **Swap of the same size:** exchanging the player's Handgun Ammo with the 9th item (page 2) shows Handgun Ammo 30 in that row at once, and the list stays on page 2.
* **Leave with `allow_leave=1`:** dropping the player's Handgun Ammo leaves the box and the list as they were. Taking an item out afterwards follows the cursor as before. Right after the drop, the message bar shows "Invalid Message" and the empty slot keeps its count "30" until the cursor moves. The same happens without the list.
* **Clicks:** do nothing under the list (see Keys and mouse).
* **Languages:** Japanese and Simplified Chinese (see RE0).
