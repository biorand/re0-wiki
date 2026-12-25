**Prototype.** Bags of 8 slots per character instead of 6, from Options → Enhanced → **Inventory size** (6 / 8, `InventorySize=` in `[ENHANCED]` of `config.ini`, applied when the game starts). Code: `src/loader/src/enhanced/inventory.cpp`, `inventory_logic.h` (tested in `src/loader/test/inventory_test.cpp`). Addresses are for the Jan 28 2025 build.

The bag is really bigger: picking up, adding, stacking, reloading, finding an item, organizing and the save all see every slot, for Rebecca and Billy. Both bag windows (the controlled character's and the partner's) show **four rows**, the fourth where the Equipped box was (now hidden; an "E" marks the equipped slot), and the cursors, combine, exchange and the amount division reach all of them. The size belongs to the game: the setting is for new games, a save keeps its own (6 for a save without our block), and the debug menu can switch it. The screen runs as a C++ port of its main function ([The inventory screen](#the-inventory-screen)). A 10-slot version (five rows at 0.8 scale, slots 12 and 13 too) was tried and dropped (17 Dec 2026): 8 fit without shrinking anything.

| Rebecca's 8 slots | Billy in control, Rebecca's bag in the partner's window | Combined across rows (slots 9 and 2) |
|---|---|---|
| ![](images/inventory-size/grid-8.jpg) | ![](images/inventory-size/both-8.jpg) | ![](images/inventory-size/combine-rows.jpg) |

## The bag in memory

`sItem` (`*0xDCBF44`, allocated with 0xA4 bytes at `0x59D842` `push 0xA4`, constructor `0x4DC600`) holds both bags back to back: Rebecca's at `+0x20`, Billy's at `+0x60`, 0x40 bytes each ([Item IDs](Item-IDs.md) § Inventory layout), then two flags at `+0xA0`/`+0xA1`. They can't grow where they are.

The game's bag code addresses a slot by index, `bag + 4 + index * 8`, through `tsl::array` accessors whose bounds checks are asserts that crash (`cmp x,6; jb` before `push 0xCB57AC; push 0x32; push 0xCB57D0 "...\tsl/array.h"; call 0x401F50`, which writes to address 0). Several indices mean something else:

| Index | Meaning |
|---|---|
| 0–5 | the six slots |
| 6 | the personal item (Lighter, Mixing Set). It really is `items[6]`, at `+0x34`: set slot `0x4DAF30`, clear slot `0x4DB270`, find item `0x4DB130` and remove item `0x4DB910` all treat 6 that way |
| 7 | a file or map (never stored; the functions above return early) |
| 10 | returned by "can add" `0x4DAFB0` and add item `0x4DB4C0`: the item went onto stacks already in the bag (`0x4DBC70`, `0x4DC070`) |
| 11 | returned by "can add" when asked to (4th argument): a recovery item to use at once |

So the extra slots get indices that clash with none of these and keep a two-slot pair on an even index: **8 and 9** (the 10-slot version also used 12 and 13). In memory they follow the vanilla bag, so a bag is the vanilla 0x40 bytes, then `items[7].count` (unused), then `items[8..9]`:

```c
struct BigBag {         // 0x54 bytes
    i32  charId;        // +0x00  1 Rebecca, 5 Billy
    Item items[6];      // +0x04  slots 0-5
    Item personal;      // +0x34  "slot 6"
    i32  equipped;      // +0x3C  slot index or -1 (= items[7].id)
    i32  unused;        // +0x40
    Item extra[2];      // +0x44  slots 8, 9
};
```

The prototype makes `sItem` bigger (0xA4 + 2 × 0x54) and puts the two big bags at `+0xA4` (Rebecca) and `+0xF8` (Billy). The bag getters return them:

| Getter | Patched at | Vanilla code there |
|---|---|---|
| `0x4DC8B0` bag by character id | `0x4DC8D2` (Billy), `0x4DC8D8` (Rebecca) | `lea eax,[ecx+0x60]; ret 4` |
| `0x4DC8E0` the controlled character's bag | `0x4DC937`, `0x4DC93F` | `lea eax,[esi+0x60]; pop esi; add esp,8; ret` |
| `0x4DCA00` the partner's bag | `0x4DCA54`, `0x4DCA5C` | the same (the item box's hook on this function's entry still runs first) |

The vanilla bags stay where they are and are only used where the game copies whole bags in and out of `sItem`: the new game setup `0x4DDA30` (also called by the constructor; it writes the starting items straight into `+0x24`…`+0x9C`), the slot load `0x4DDCE0` and the slot save `0x4DDDD0` (both go through `0x4DC300` / `0x4DC370`, which copy 0x3C bytes of one bag). After the setup and the load they are copied into the big bags; before the save, the big bags are copied into them. `0x4DD6A0` (an `sItem` method: the total count of an item in a character's bag, 0 if that character is dead) reads `+0x20`/`+0x60` itself and is replaced.

### Code that loops over the slots

Code that works on one slot needs only its bounds checks raised: the loader raises every check against 6 in `0x4DA800`–`0x4DE0C0` (96 of them) to 14. The range ends after `sItem::trade` (`0x4DDFC0`–`0x4DE0B8`, the exchange's swap of a main and a partner slot): with the end at `0x4DE000`, three of its four checks stayed at 6 and an exchange between slot 8 or 9 and the item box asserted at `0x4DE04F` (found 17 Dec 2026). These loop over the slots (with `cmp x,6` loop bounds, and some with six-entry arrays on the stack) and are replaced; for a vanilla-sized bag (the vanilla bags, the item box's view) the game's own code still runs, through a trampoline.

| Function | Convention | What it does |
|---|---|---|
| `0x4DA9D0` organize | `__thiscall(bag, int remap[6])`, `ret 4`, returns `remap` | Clears empty stacks (`id ≥ 25` with count 0, a weapon/ammo with count 0 whose `0x4DC880` max is 1, id 14 with count 0, `id 0` with a count) and stray fillers (180); then two-slot items first (each followed by `{180, 1}`), then the rest in order. `remap[old] = new or -1`. The equipped index follows its item if the character can equip it (`0x4DD580`), else it stays (a quirk kept as is) |
| `0x4DB680` | `__thiscall(int* remap, index)`, `ret 4` | `remap[index]`. Add item reads the remap of the slot it filled; the caller's table has six entries, so for an extra slot the loader answers from the last organize |
| `0x4DB1D0` | `__thiscall(bag)` | Is there ammo for the equipped weapon (ammo id = `*(0xCC6918 + weapon * 4) + 0x1F`) |
| `0x4DB440` / `0x4DB480` | `__thiscall(bag)` | First empty slot / number of empty slots |
| `0x4DB6B0` reload | `__thiscall(bag)` | Fills the equipped weapon from the smallest stacks of its ammo first, organizes if a stack emptied |
| `0x4DBC70` | `__thiscall(bag, id, count)`, `ret 8` | Do `count` more fit on the stacks of `id` |
| `0x4DBD60` | `__thiscall(bag, id)`, `ret 4` | First slot with `id` |
| `0x4DC070` | `__thiscall(bag, id, count)`, `ret 8` | Adds to stacks in slot order; capacity `*(0xCC69E0 + (type * 15 + class) * 4)` with `type = 0x4DD470(id)`, `class = 0x4DD3D0(slot's id)` (empty slots take stacks too) |
| `0x5AF2C0` | `__stdcall(charId, u16 id)`, `ret 8` | Total count of `id` (as `0x4DD6A0`) |

Add item `0x4DB4C0` refuses a slot ≥ 6 from "can add" (`cmp esi,6; jae` at `0x4DB5D9`); it is raised to 10. Set slot (`cBaggage::ChangeItem` `0x4DAF30`) and clear slot (`DelItem` `0x4DB270`) take 7 (a file) and 6 (the personal item) first, and then skip the array assert with a `jb` on the flags of `cmp index,6` (`0x4DAF55`, `0x4DB29B`), so any index past 6 asserted: the `jb` becomes a `jmp`. The screen's own bounds checks on slots it reads by a cursor are raised too: the combines (`__combine_am`, `_bottle`, `_item`, `_we`, `executeCombine`) and the item check (`moveItemCheck`), the `cmp r32,6` at `0x5D9B64`, `0x5D9C41`, `0x5D9EC4`, `0x5D9F26`, `0x5DA06C`, `0x5DA3D3`, `0x5DA442`, `0x5DA885`, `0x5DA8FF`, `0x5DA978`, `0x5DA9C0`, `0x5DC4C4`, `0x5DDA12`; not `__combine_bottle`'s on its own stack copy of a bag (`0x5DA212`). Not changed (they loop over six slots and miss the extra ones): `0x57F5A0` (gives the partner a handgun if the bag has item 3 or 4) and `__combine_bottle`'s loop over that copy.

## Save data

`data0.bin`'s slot struct keeps the vanilla 2 × 0x3C bytes of bags (`slot + 0x1C78C`; the slot load and save are `0x6127D0` / `0x6136D0`, `call 0x4DDCE0` at `0x612861`, `call 0x4DDDD0` at `0x6138D6`). It gets slots 0–5, the personal item and the equipped index, with -1 when the weapon is in an extra slot, so a save still loads without the loader (the extra slots are then gone). The extra slots go in a block at the very end of the file, after re0box's `IBOX` block ([Item Box](Item-Box.md) § Save data) or whatever else is there:

```
"IBAG" u32 version (3) u32 slots (20)
20 x { u8 used; u8 bag size (6 or 8); 2 bags (Rebecca, Billy) x { i32 equipped; 2 x { i32 id; i32 count } } }   (slots 8, 9)
u32 block size (860, all of it) "IBAG"
```

The size and magic at the end let the reader find the block from the end, whatever comes before it. A block of another version (1: the 10-slot version's 4 extra slots per bag, 1480 bytes; 2: no size, 840 bytes) is taken off the file and not read. `itembox.cpp`'s `data0.bin` hooks take it off before they read the `IBOX` block and put it back after it when writing.

The bag size is the game's: a new game (`0x4DDA30`, hooked) takes Options → Enhanced → Inventory size, a slot load takes the size saved with that slot (6 when the slot has no entry in the block), and the debug menu (F5, Inventory, "Bag slots") switches it now. Shrinking packs each bag (organize over the 8); what doesn't fit stays in slots 8 and 9, out of sight, until the size is 8 again.

## The inventory screen

The inventory screen (`ui\20_sub\sub`, `game::gui::uGUISubMenu`, its update `moveSubMenuMain` `0x5E1D10`) is built for six slots:

* **GUI instances.** Each bag window has 7 small slot instances (`i_item_s_R01`–`07`, the 7th is the Equipped box), 4 for two-slot items (`i_item_b_R01`–`04`, the 4th the Equipped box's) and 8 counts (`iNum_item_R01`–`08`), and the same with `_L` for the partner's window. `_onLoadEnd_Item` (`0x5DBD70`) finds them by their index in the file (`uGameGUI::getInstAnimationFromIndex` `0x5EF150`: the unit's `+0xF8` array) and keeps them in a struct per window (`uGUISubMenu::BagWindow`), at `menu + 0x45C` (the controlled character's, `mMainBag`) and `+0x4F4` (the partner's, `mSubBag`):

  | Offset | What |
  |---|---|
  | `+0x00` | two-slot icons `[3]` (file instances 34–36) |
  | `+0x0C` | icons `[6]` (38–43) |
  | `+0x24` | counts `[6]` (45–50) |
  | `+0x3C`, `+0x40`, `+0x44`, `+0x48` | the Equipped box: two-slot icon (37), icon (44), their counts (57, 51) |
  | `+0x4C`, `+0x50` | the cursors `iF_item_cursor_R01` (the cursor) and `R02` (the combine target; in `mSubBag`, the partner's bag cursor) |
  | `+0x54` | the counts' number objects `[6]` (`cGUIObjMultiNumTexture`, set by `_setupItemBag_setItemNum` `0x5DC090`) |
  | `+0x74`, `+0x80` | the two-slot icons' and the icons' mouse areas (their object 2) |
* **Textures.** Each slot icon is a texture id in the `rGUI`'s texture table, swapped in with `rGUI::replaceTexture` (`0x885D40`, `rGUI` at `menu + 0xF0`) by `0x5E6D40` (draws one bag window, called twice by `setupItemBag` `0x5E7240`) from the tables at `0xCE21CC` (small, R; the Switch build's `msaMainSmallItemTexId`), `0xCE21BC` (big, R), `0xCE21F8`, `0xCE21E8` (L). The file has 31 textures and all of them are in use (14 slot icons, 8 two-slot icons, 2 personal items `0xF`/`0x10`, 7 for the screen itself), so there is none to spare for another slot.
* **The cursor.** `menu + 0x2B4` (the controlled character's window), `+0x2B8` (the second item when combining), `+0x2BC` (the partner's window), `+0x2C4` (on the second half of a two-slot item), `+0x2C8` (on the personal item). In the original, the same value is the slot index (`bag + 4 + cursor * 8`) **and** the index into the instance arrays and texture tables, and the handlers move it by ±1 and ±2 with bounds 0 and 6. The cursor graphics are put on the selected icon's place every frame (e.g. `0x5E556C`: `setPosition(&icons[cursor]->position)`), so they follow the icons wherever they are.
* **Item get.** Picking something up runs in the same room phase (5) and menu, with `sSubMenu` (`*0xDCEBD0`) `+0x30` = 1 (0 for the inventory proper, `+0x2C` its mode: 6 the inventory).

### The port

`moveSubMenuMain` (`0x5E1D10`–`0x5E5778`, jump tables to `0x5E5854`) runs as a C++ port (`game/gui/sub/uGUISubMenu.cpp`, loader `enhanced/submenu.cpp`: a jmp at its entry after an FNV-1a check of the whole function and its tables), checked against the asm and the Switch build's decompile (same source, symbols: `uGUISubMenu::moveSubMenuMain` at Switch `0x288E30`). At 6 slots it gives pixel-identical screens to the original in scripted key sequences (cursor, commands, combine, examine, leave, use, tabs). It runs whenever its hash check passes; the [Item Box](Item-Box.md) goes through it (`uGUISubMenu::ItemBox`, [Item Box#the-box-screen](Item-Box.md#the-box-screen)) instead of patching it. `enhanced-debug.ini` `submenu_port=0` keeps the original (the bags then stay at 6, and the item box patches the original).

Its cursors hold a slot's real index (0..5, then 8 and 9). Every move goes by position (`slotCount`, `slotAt`, `positionOf`: position *p* is slot *p* for the game's six, then 8 and 9), and every cell past the window's six comes from `uGUISubMenu::SlotCells`, an extension the loader implements (`enhanced/inventory.cpp`): the slot count of a bag (6 for a bag the game made, such as the item box's view), the index of a position, and the fourth row's icons, two-slot icon, counts and mouse areas. `setupItemBagOnDivide` (`0x5E7370`, the amount division's preview) is ported too: the original asserts on a cursor past 5 and indexes the window arrays by it.

### The fourth row

After the game draws each bag window (the calls at `0x5E727E` and `0x5E72BB` in `setupItemBag` are hooked), with 8 slots the loader draws its fourth row (slots 8 and 9):

* Copies of the first row's instances: `uGUI::duplicateInstance` (`0x8836C0`, as `uGUIDialLock` does), added to the same parent (`cGUIInstance::addChild` `0x8758D0`: children are a list, `+0x60` first child, `+0x64` next, `+0x68` parent; the parent gets flag `0x40000`), turned on (`setExecute` `0x875030`) and placed a row pitch (80) below the third row. They are filled as `0x5E6D40` fills a row: `uGameGUI::setInstActiveEx` (`0x5F0030`), `cBaggage::getItemNumForUI` (`0x4DC290`), the count's colour (`sItem::GetPrintColor` `0x4DC9C0`, `uGameGUI::getColor` `0x5EF0F0`, the number object's vtable slot 22), `sSubMenu::getItemTexture` (`0x5D79B0`).
* A copied icon can't use the original's texture id, which would show the original's item. A texture entry is `0x40` bytes (`+0` id, `+4` flags, `0x4` = size changed, `+0x28` the `rTexture*`); an `rGUI` keeps them at `[rGUI+0x68]+0xE8`, `[rGUI+0x68]+0x70` of them, and `rGUI::getTextureFromId` (`0x885C10`) finds one. A `cGUIObjTexture` caches its id and entry at `+0xE0`/`+0xE4` (`setTextureId` `0x894C00`). Each copied icon gets an entry of the loader's (a copy of the original's with its own id), set in those two fields; its texture is set as `replaceTexture` does (add a reference to the new one, release the old one).
* The Equipped box is hidden, and the background is cut into pieces. The background is `i_item_window_R` / `_L` (file instances 32 and 9), whose object 1 draws a 309×384 part (R: rect 312,152–621,536; L: 3,152–312,536; `cGUIObjTexture` `+0xEC`, size `+0xC0`) of `text00_<lang>`: a top border and the first row's tiles (93 high), two more rows of tiles (80 each), then the Equipped box with its "Equipped" label, then the bottom border. The object itself shows the top and first row; copies of the instance show a row of tiles each for the further rows, and the bottom (`setTextureRect` `0x894C60`, the size through vtable slot 25, their other objects hidden with `cGUIObject::setVisible` `0x895190`). The copies are linked in right after the original, not appended: children draw in list order, and appended they would draw over the icons (`Null_item_R`, a later child). With 6 slots the whole background comes back and the copies hide.
* An "E" is drawn on each window's equipped slot with Direct3D (the debug menu's `Present` hook, `debugdraw.cpp`) while `sSubMenu+0x2C` is 6 and `+0x30` is 0; the partner's only while its bag is out (`menu + 0x2CA`, `mPartnerShown`) or in an exchange (states 7, 8), since the partner's commands cover it otherwise. Its place is computed each frame from the window's live place (instances `+0xA0`/`+0xA4`, relative to the parent), so it follows the window as it slides.

| Exchange: Billy's slot 8 | The amount division into it | Exchanged (Billy's bag organized) |
|---|---|---|
| ![](images/inventory-size/exchange-row4.jpg) | ![](images/inventory-size/divide-row4.jpg) | ![](images/inventory-size/exchanged.jpg) |

| Billy in control, the cursor in his fourth row | Debug menu, Inventory | Switched to 6: the game's window |
|---|---|---|
| ![](images/inventory-size/billy-8.jpg) | ![](images/inventory-size/debug-menu.jpg) | ![](images/inventory-size/debug-6.jpg) |

## Tested in game

Jan 28 2025 exe with gbe_fork, 17 Dec 2026, the current code:

* A new 8-slot game with Billy in the party (a mod's `start=`): both windows show four rows; the cursors reach the fourth row in the bag, the partner's bag and the combine target; a picked-up herb goes into slot 9.
* Combine across rows: the Green Herb in slot 9 with the one in slot 2 makes the Herbal Mix, and the bag is organized.
* Exchange from Rebecca's slot 8 into Billy's (empty) slot 8: the amount division's preview shows the item in his slot, and the exchange goes through.
* Character change in the screen (V): Billy's bag in the main window, four rows, the cursor in his fourth row.
* Debug menu: 8 → 6 (the game's window, the Equipped box back) → 8.
* Save to slot 2 with an item in slot 9, restart, Load Game: 8 slots, the item back. A save with an older block loads with 6.
* A new 6-slot game (everything installed): the same scripted key sequence as against the original game gives pixel-identical screens.

| Slots 0–5 full (scrolling version) | The herb, in slot 8 |
|---|---|
| ![](images/inventory-size/pickup-1-full.jpg) | ![](images/inventory-size/pickup-4-in-slot-8.jpg) |

Later the same day:

* **Reload:** aiming (Shift) and R with the ammo in slot 8 took it from there (30 → 16) into the Handgun.
* **The mouse on the fourth row:** filled and empty cells can be selected (the copies stay active and an empty cell hides its texture instead).
* **Languages:** the bag window background (`text00`) has the same tile layout and label position in all eight languages (compared on the textures; only the text differs).
* **16:10** (1280×800): the GUI is scaled by the width and top-aligned, not letterboxed; the "E" markers sit on the slots. 4:3 windowed was put back to 1280×720 by the game (not tested).
* **Wesker mode** (the flag `sGameInfo+0x60` set): Rebecca and Wesker have 8 slots; exchange and division from Rebecca's slot 8 into Wesker's slot 8.
* **The item box** (Options → Enhanced → Item box: typewriters, and boxes in the save rooms), 6 and 8 slots, with and without the list: [Item Box#with-the-port-8-slots-and-the-enhanced-option-17-dec-2026](Item-Box.md#with-the-port-8-slots-and-the-enhanced-option-17-dec-2026), [Item Box#the-loader-alone-three-options-17-dec-2026](Item-Box.md#the-loader-alone-three-options-17-dec-2026).
* **The bot snapshot** carries the bags' extra slots ([Bot Channel](Bot-Channel.md), `bagExtras` at 3584): an 8-slot game reported `SlotCount=8` and Rebecca's slots 8 and 9.

Not tested: Leech Hunter (locked in the test profile).

## Limits

* With the original screen (`submenu_port=0`, or an ASI that changed it) the bags stay at 6.
* A save made with 8 slots and loaded without the loader loses the items in slots 8 and 9.
* `0x57F5A0` (gives the partner a handgun if the bag has item 3 or 4) and `__combine_bottle`'s loop over its copy of a bag still look at six slots.
* The bot channel's snapshot still reports six slots.
