RE1HD's item box screen in RE0 ([#133](https://github.com/biorand/re0/issues/133), laid out as RE1HD's in [#160](https://github.com/biorand/re0/issues/160), polished in [#172](https://github.com/biorand/re0/issues/172)). RE0 loads RE1HD's own list GUI, `other_box`, after two changes to the file. The loader shows it with a GUI unit of its own and lays its objects out as RE1HD's item box screen, with a sheet texture the generator builds from RE1HD's art and pieces of RE0's sub menu background. It covers the inventory's left side while the item box is open ([[Item Box]]). Addresses are for the Jan 28 2025 build.

Code: `src/BioRand.RE0/Mod/ItemBoxList.cs` (the file conversion), `ItemBoxSheet.cs` and `Dxt5.cs` (the sheet texture), `src/loader/src/enhanced/itemboxscreen.cpp` (the unit and its layout), `src/loader/src/enhanced/itembox.cpp` (rows, keys), `src/loader/src/enhanced/itembox_list.h` (what each line shows).

![RE0 (left) and RE1HD (right)](images/item-box-screen/compare.jpg)

![RE0's item box screen at 1600×900](images/item-box-screen/re0-polish.jpg)

## What the player sees

* RE1HD's item box screen over the inventory's left side (the status window, the box window, the partner's panel and the command list), above the message bar: RE1HD's lined paper with its rail beside it and its roller under it, and five lines of icon, count and name. The "Item box" title sits on the second of the tab bar's plates; the other plates are covered with RE0's frame stone. The player's bag, the portrait and the message bar stay in view.
* While the list is up, the inventory's tabs (Partner, Map, Files, Options, Exit) are hidden and the condition display beside the portrait is faded out; the place it leaves is RE0's frame stone. There is no item preview (the key `preview` turns one on). Closing the box puts the tabs and the condition back (see The inventory under the list).
* As in RE1HD, the cursor is a band of two red rules fixed on the middle line, and the list scrolls under it. The lines show the items around the box window's cursor in slot order. At either end of the list the lines past it are blank, and the empty slot after the last item is a blank line in the band (a deposit goes there). Arrows at the sheet's right show that there are more items above or below.
* In the box window, Up and Down move one item, and Left and Right jump 8 items.
* Deposits, withdrawals and swaps stay the game's exchange. The list redraws after each one. Each frame, the list's unit also reads the box window's six slots. A change the game made there without an organize pass shows once it has held for two frames, because the main thread writes the window while the unit moves.
* The band shows only while the cursor is in the box window: the inventory menu's state (`+0x294`) is 7. The list follows the box window's cursor in every state, so it stays put while the player's bag or a command list has the focus (the game moves that cursor in state 7 only; the loader also does, in a two-slot exchange). After an exchange the game gives the focus back to the bag: the band goes and the list stays centred on the exchanged item. While the list is up, clicks in the box window do nothing (see Keys and mouse).
* Counts are shown as in the bag (see Counts), at the icon's bottom left. Down stops at the empty line after the last item. A hole left by `MakeRoomForTwoSlot` is a blank line in the band.

Before #172 (the frame has changed since; the list works the same):

| In the box window | Scrolled | The end of the list |
|---|---|---|
| ![](images/item-box-screen/re0-window.jpg) | ![](images/item-box-screen/re0-scrolled.jpg) | ![](images/item-box-screen/re0-end.jpg) |
* The list's files, built from RE1HD's `map.arc`, `subscr_eng.arc` and `subscr.arc`, are committed and embedded in the randomizer (`src/BioRand.RE0/data/itembox/`, biorand/re0#158). Every seed with either item box gets them unless `itembox/list` is off ([#161](https://github.com/biorand/re0/issues/161)), the cloud agent's too; RE1HD isn't needed to make a seed. `tools/itembox-data/build.cs` rebuilds them (see `tools/README.md`).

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

The list is in `nativePC\arc\id\e_rom\subscr\map.arc`, the sheet's art in two other archives of the same folder:

| Archive | Resource | Type | Size |
|---|---|---|---|
| `map.arc` | `id\e_rom\common\gui\sub\other_box` | `22948394` | 27248 |
| `map.arc` | `id\e_rom\common\tex\jpn\sub\map\map_00_ID_HQ` | `241F5DEB` | 2097172 (its header is kept; the sheet replaces it) |
| `map.arc` | `id\e_rom\common\tex\common\dummy\dummy_00_ID` | `241F5DEB` | 532 (placeholder for icons) |
| `subscr_eng.arc` | `id\e_rom\common\tex\eng\sub\sub_status_00_ID_HQ` | `241F5DEB` | 4194324 (2048×2048: the sheet and the title) |
| `subscr.arc` | `id\e_rom\common\tex\common\sub\sub_item_00_ID_HQ` | `241F5DEB` | 16404 (128×128: rules and arrows) |

`.tex` version `0x9D` is the same in both games. The mod ships the GUI file, the sheet (at the map texture's path) and the placeholder as loose files under `nativePC\` (the loader's mod overlay serves them), and the loader turns the list on when the mod has `nativePC\id\e_rom\common\gui\sub\other_box.gui`.

### The sheet texture (ItemBoxSheet)

`.tex` header: `+0x00` `TEX\0`, `+0x04` version, `+0x08` mip count (bits 0–5), width (bits 6–18), height (bits 19–31), `+0x0C` byte 1 the format, `+0x10` the offset of the top image (`0x14`).

RE1HD's sub screen art is format `0x2B`, YCoCg in DXT5: luminance in alpha, Co in green, Cg in red, and a scale in blue (`scale = blue·255/8 + 1`; `R = Y + Co − Cg`, `G = Y + Cg`, `B = Y − Co − Cg`, with Co and Cg `(x − 0.5)/scale`). RE0's GUI shader draws `0x2B` textures with their luminance as alpha, so RE1HD's dark sheet came out nearly transparent. The generator decodes the art and encodes one **2048×2048** texture in plain DXT5, format `0x18` (as RE0's item icons; 4 MiB). It is RE1HD's whole sub screen atlas `sub_status_00_ID_HQ`, opaque, at its own coordinates, so any part of it can be drawn by its RE1HD rect. Over it:

| Where (left, top, width, height) | What | From | Alpha |
|---|---|---|---|
| (1920, 1920, 128, 128) | `sub_item`: a white patch at (1924, 1924), the rule, the arrows | `sub_item` | brightness |
| (1636, 1296, 160, 32) | the "Item box" title, brightened: its 95th percentile stretched to 230 | `sub_status` | brightness |
| (860, 1404, 520, 472) | a black gradient, for shadows | `sub_status` | brightness |
| (1400, 1512, 600, 32) | RE0's frame strip (the top edge of the tab bar), resampled | RE0 `sub_bg00_ID` (215, 31, 835×16) | opaque |
| (1540, 1350, 132, 112) | RE0's portrait bezel (not used by the default layout) | RE0 `sub_bg00_ID` (918, 86) | opaque |
| (1400, 1560, 100, 100) | RE0's frame stone, a patch that tiles | RE0 `sub_bg00_ID` rows 34–42 | opaque |

RE1HD's pieces used by the default layout: the item box paper (144, 1344)–(862, 1853), the roller (28, 928)–(800, 1008), the rail (50, 1452), the arrows (871, 313) and (871, 363), and the metal edge (52, 1460)–(72, 1930).

**The stone patch.** RE0's background has no plain stone wider than a few pixels, so the patch is built from rows 34–42 (the evenly lit band under the tab plates): 9-row bands taken from columns 300, 359, 418, … (59 apart), every other band flipped, so its edges meet when it tiles. Stretching one strip made streaks.

Black texels draw transparent, so the backdrop is the white patch tinted black. The GUI file's texture table (section 17, entries of `0x40`: id, …, `+0x0C` `(height << 16) | width`, `+0x20`/`+0x24` 1/width, 1/height) gives texture 1, the map texture, the new size: `mTextureRect` is in pixels and mapped with those reciprocals. The encoder takes each block's bounding box corners along the direction its colours run.

### other_box

* Instances, in table order (the index `GetInstance` takes): 0 `i_black`, 1 `i_panel01`, 2 `i_cursor_l`, 3 `i_panel02`, 4 `i_panel03`, 5 `i_cursor_r`, 6 `i_panel04`, 7 `Null`. `i_panel01` is the panel at (640, 360) on the 1280×720 screen. `i_panel02`–`04` are the panels the page-turn sequences slide in, dimmed (their `ColorScale` is below 1). `i_cursor_l` (235, 310) and `i_cursor_r` (900, 310) are the page arrows. `i_black` holds the pillarbox polygons (208×720 at x 0 and 1072).
* An instance draws over the ones after it in the table (`i_panel01` over `i_panel02`); `Priority` orders the objects within one instance.
* Objects of the `a_panel` animation (the index `GetChild` takes): 0 `a_panel`, 1 `bg`, 2 `txt_page`, 3–10 `txt_item_name01`–`08` (cGUIObjMessage), then `icon_itemNN` (cGUIObjTexture) and `txt_item_numNN` (cGUIObjMessage) in turn, 11–26, then 27 `bg_shadow`. `bg` is the parent of the names and icons, and each count is the child of its icon: a child's position is from its parent's. Hiding `bg` hides them all.
* Sequences: 1 `Start`, 2 `End`, 3 `START`, 4 `LOOP`, 5 `Switch0`, 6 `LEFT_ROLL`, 7 `RIGHT_ROLL`, 8 `END`.
* The icons draw texture ids 7, 6, 5, 4, 3, 12, 11, 10 (`icon01`–`08`), with `mTextureRect` (0, 0, 128, 104) of RE1HD's 128×128 icons.

### RE0

The whole sub menu is one file, `ui\20_sub\sub` (168160 bytes), in `nativePC\arc\ui\sub_menu_<lang>.arc`. Its item windows are two mirrored inventories, `L` and `R` (`i_item_window_L`/`R`, `i_item_b_*`, `i_item_s_*`, `iNum_item_*`, `iF_item_cursor_*`), with the sequences `DEFAULT`, `CHANGE1`–`4`, `FADE_IN`, `FADE_OUT`, `SELECT`, `DISABLE` and the variable `vS_SWITCH`. Item icons are `ui\12_item\tex\<xx><id>_ID` in `nativePC\arc\ui\item_tex.arc`: 100×80 DXT5 (200×80 for two-slot items).

The sub menu's background is `ui\20_sub\tex\sub_bg00_ID` in `ui\sub_menu_eng.arc`: 1280×720, plain DXT5, so its pixels are GUI units. The tab bar's plates are at y 51–84, x about 214–387, 412–547, 574–705, 731–864 and 892–1026; the strip above them is (215, 31, 835×16) and the portrait's bezel (918, 86, 132×112).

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

Object properties, found through each class's property registrar (cGUIObj `0x88FFC0`, 2D `0x88DB30`, polygon `0x88EBC0`, texture `0x88FDC0`, message `0x88E280`; the instance's next to its setters):

| Property | Where | Setter |
|---|---|---|
| `Visible` | `+0x54` bit 0 | `0x895190(obj, bool)` |
| `Priority` | u16 `+0x60` | `0x894370(obj, int)` |
| `PosX` / `PosY` | `+0x80` / `+0x84` | `0x8942E0` / `0x894310` `(obj, float)` |
| `VertexColor` LT, RT, LB, RB (0xAABBGGRR) | `+0xB0`…`+0xBC` | vtable slot 22 `(obj, const u32*)`; `0x894A10` writes `+0xB8`/`+0xBC` only |
| polygon `Size` | `+0xC0`/`+0xC4` | vtable slot 25 `(obj, const float[2])` |
| `BlendState` | `+0xD8` bits 4–11 | `0x893670(obj, int)` |
| message `Size` (the text box) | `+0xD0`/`+0xD4` | `0x8949B0(obj, const float[2])` |
| message `FontSize` | `+0xC8`/`+0xCC` | `0x893C10(obj, const float[2])`: **setting it breaks the GUI's drawing** (the screen went black or teal, every name vanished); scale the instance instead |
| instance `ColorScale` | float4 `+0x90` | `0x880240(inst, const float[4])` |
| instance `SclX` / `SclY` | | `0x880A20` / `0x880A50` `(inst, float)`: scales the instance's objects, their places and their text |

A count's text is centred in its `Size`. A zero `mTextureRect` draws nothing, which is how an empty line hides its icon. Units are the GUI's 1280×720, origin top left: 1.25 pixels a unit in a 1600×900 window.

### Layout

The sequences animate the objects, so the loader sets the layout again every frame (`Layout`). Instances 2 and 5 are hidden; 1, 3, 4 and 6 are at (0, 0) with `ColorScale` 1; in each, `bg` stays, transparent (`VertexColor` 0), and `bg_shadow` and `txt_page` are hidden. Top to bottom (`i_panel03` draws over `i_panel02`, though it comes after it in the table; `i_panel04` draws over both):

| Instance | Scale | Objects |
|---|---|---|
| `i_panel01` (1) | 1.15 | names 1–5; icons 1 and 2 the band's rules (5 units high, `0xFF4D63B0`); icons 2–7 free for decorations (layer 1) |
| `i_panel04` (6) | 1 | icons 1–7 decorations (layer 2): the frame strip, the stone, their shadows, the rail's edge |
| `i_panel03` (4) | 1 | icons 1–5 (the items, 1.15×) with their counts; icon 6 the title (off: a decoration draws it on the tab plate), 7 and 8 the arrows |
| `i_panel02` (3) | 1 | icon 1 the backdrop, icon 2 the strip; icon 3 the paper (218, 92, 544×416), icon 4 the roller (218, 501, 546×52), icon 5 the rail (762, 90, 40×463); icons 5–7 free for decorations (layer 0) |

The paper fills from x 218, with RE1HD's metal edge at 208–218 and soft shadows inside its edges. The roller has RE1HD's copper caps, drawn as two decorations. Two-slot icons are 81×32, turned 28° (`0x894650`, the rotation in degrees; `0x893890` the control point it turns about) to fit the line, with the count placed through the inverse turn.

`SclX`/`SclY` scales the names (1.45 in #160, 1.15 now); that instance's places and sizes are divided by the scale. A message's `Layout` (byte `+0x100`, `0x893EE0`: 0 left, 1 centre, 2 right) and `LetterSpace` (s16 `+0x106`, `0x893F10`) are set the same way. The rows are 63 units (RE1HD's 66), to fit the roller above RE0's message bar. Counts are unscaled, so they are small as RE1HD's; a count's text is centred in its box, which is placed from the sheet's left edge (a two-slot icon reaches it).

**Icons.** A swapped-in 100×80 item icon maps `mTextureRect` with its own size: (0, 0, 100, 80) is all of it. A 200×80 two-slot icon maps with the file's texture entry (128×128, `dummy_00_ID` 32×32 at scale 4): (0, 0, 200, 80) ran to u 1.56 and v 0.625, repeating the barrel and cutting off the stock and the magazine, and (0, 0, 128, 51.2) is all of it. The swap `0x885D40` compares the entry's `+0x20`/`+0x24` with the texture's `+0xD8`/`+0xE4` and sets bit 2 of the entry's `+0x04` when they differ.

### Changing the layout while the game runs

Every value above is in `Tune` (`itemboxscreen.cpp`). With `enhanced-debug.ini`, the loader checks `<game>\enhanced-itembox-layout.ini` every 10 frames and, when its time changed, starts again from the defaults and applies its `key=v1,v2,...` lines (`backdrop`, `strip`, `sheet`, `roller`, `rail`, `title`, `rule`, `arrow_up`, `arrow_down` and the `*_src` rects, `scale`, `icon_scale`, `name`, `name_text`, `count_text`, `count`, `count2`, `icon`, `icon2`, `icon_rect`, `icon2_rect`, `icon_column`, `icon2_turn`, `preview`, `preview2`, `menu_hide`, `menu_child`, and the `color_*` keys; colours `0xAABBGGRR`).

**Decorations.** `decoN=layer,left,top,right,bottom,x,y,w,h[,priority]` (N 1–16) draws any rect of the sheet texture at (x, y, w×h), tinted by `decoN_color`. Layer 0 is `i_panel02` (3 free icons), 1 `i_panel01` (6), 2 `i_panel04` (7); a decoration past a layer's free icons is dropped. A right below its left (or bottom above its top) flips it.

The defaults are `kDefaultLayout`, the same lines, applied by `DefaultTune()`: a layout tried in the game can be pasted in as it is. It logs `itembox screen: layout from enhanced-itembox-layout.ini (n lines)`. `tools/itembox-layout` keeps one game running with the box open and takes a shot after each change, in about 2 seconds (`tools/README.md`).

## The inventory under the list

RE0's inventory menu (`menu` = the menu state − `0x294`) is itself a GUI unit, for `ui\20_sub\sub`, so the unit functions above work on it: `0x5EF150(menu, i)` its instance, `0x5EF240(menu, inst, i)` an object.

* **The tabs** are objects 2–6 of instance 1, `i_main_window` (`main_partner_off` … `main_exit_off`); instances 62–66 are only their highlights. While the list is up, the loader hides those objects every frame (`Visible`, `0x895190`) and shows them again when the list goes (`menu_child=1,2,3,4,5,6`).
* **The condition display** is instances 2 and 3 (`iS_condition_L`/`R`). Its alpha is set to 0 with `ColorScale` (`0x880240`) and back to 1, so its own visibility is never changed (`menu_hide=2,3,…,1`; the last value 1 means by colour, 0 with `0x5F0030`).

## Code layout

* `itembox_list.h` (unit tested in `test/itembox_test.cpp`): `RowsOf` (the rows of the box's slots with the window laid over them), `RowOfSlot`, `HighlightRow`, `ListOf` (the row on each of the five lines, the cursor's on the middle one, and whether the band shows), `TurnPage` (where Left and Right put the window's top and cursor), `RemapListKeys`, `CountText`.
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

## RE1HD's item box screen

RE1HD's sub screen is a `uBhdPrimUI_SubScr` (bhd.exe, Steam; size `0x6930`, DTI `0xCF4664`, vtable `0xC3C9C4`). Its move (slot 8, `0x54AF00`) calls the update `0x548DF0`, which switches on `+0x60A4`, the phase. `+0x60A0` is what the screen opens as: 1 the inventory, **5 the item box**. `+0x60A8` is the page and `+0x60AC` the sub-mode; the item box's handler is `0x553390`. The screen is code, not a GUI file: `bhd.exe` draws it with `uBhdPrimUI_SubScr`'s primitives from the `subscr` atlases.

Its mouse areas (`mouse\subscr`, XFS, int32 rects on the 1280×720 screen) give the layout: `ITEMBOX_TOP` (186, 64)–(721, 228), `ITEMBOX_CENTER` (186, 229)–(721, 295), the cursor band, and `ITEMBOX_BOTTOM` (186, 296)–(721, 460). The band stays on the middle line and the list scrolls under it; the empty slot after the last item is a blank line; the message bar says "Switch items."; the inventory key is N.

![RE1HD's item box screen](images/item-box-screen/re1hd.jpg)

## Testing

* **RE0:** the debug menu's **Open item box** ([[Debug Menu]]) and the bot's debug action 16 `OpenItemBox` ([[Bot Channel]]) open the item box screen anywhere, as a typewriter does, in a seed with an item box. With the harness: `Set-Re0Debug -Bot -BoxItems '3:15','40:150',…` fills the box, then `Send-Re0DebugAction OpenItemBox`.
* **Layout:** `tools/itembox-layout` (see above).
* **RE1HD:** `tools/re1hd-helper` is a DLL that gbe_fork injects (its `DllsToInjectFolder`), so the game folder is not changed. With `type=5` in `re1hd-helper.ini` next to it, a sub screen that opens (`+0x60A4` 0) gets `+0x60A0` = 5: start a new game and press N to see RE1HD's item box screen in the first room. It logs the sub screen's fields to `%TEMP%\re1hd-helper.log`, and F5–F9 write fields listed in the ini.

## Verified in game

Jan 28 2025 build, gbe_fork, a generated Typewriter seed with the list, room `tr04`, 9 items in the box:

* **Counts:** 0, ∞, 34%, 50% and 1, in the bag's colours; nothing for herbs and keys (see Counts).
* **Keys:** Down stops at the empty row; Left and Right turn a page.
* **Highlight:** only while the cursor is in the box window. The page stays on the cursor's page when the focus moves to the player's bag or a command list.
* **Swap of the same size:** exchanging the player's Handgun Ammo with the 9th item (page 2) shows Handgun Ammo 30 in that row at once, and the list stays on page 2.
* **Leave with `allow_leave=1`:** dropping the player's Handgun Ammo leaves the box and the list as they were. Taking an item out afterwards follows the cursor as before. Right after the drop, the message bar shows "Invalid Message" and the empty slot keeps its count "30" until the cursor moves. The same happens without the list.
* **Clicks:** do nothing under the list (see Keys and mouse).
* **The polish ([#172](https://github.com/biorand/re0/issues/172)),** in a fresh game with no layout file (the defaults): the screen as in the pictures at the top. The tabs and the condition display are gone while the box is open and back after closing it; names sit on their lines from the first frame. The look was tuned with `tools/itembox-layout` and scored by a reviewer each round (6.5 at the start, about 7.0–7.4 at the end).
* **Languages:** Japanese and Simplified Chinese (see RE0).
* **RE1HD's layout ([#160](https://github.com/biorand/re0/issues/160)),** with a seed generated from the branch (no other files): the screen as in the pictures above. Scrolling with Down keeps the band on the middle line, the arrows show and hide at the ends, and the end of the list is a blank line in the band. Exchanging the bag's Handgun Ammo for the box's Ink Ribbon put Handgun Ammo 30 in that line (`[… 32:30 …]` in the log), and it was there after closing and opening the box again. The debug menu's Open item box and debug action 16 open it in `tr04`. Two-slot items (Shotgun, Sub-Machinegun, Hunting Gun) show their whole icons; "Sterilizing Agent", the longest English name of an item that goes in the box, fits with room to spare. Not checked in game: other languages' names at this size (French "Munitions de pistolet mitrailleur" is the longest, 33 characters: at about 13 pixels a character it fits the 484-pixel box, just), and window sizes other than 1600×900.
