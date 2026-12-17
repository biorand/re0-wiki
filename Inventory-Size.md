**Prototype.** Bags of 8 or 10 slots per character instead of 6, from Options → Enhanced → **Inventory size** (6 / 8 / 10, `InventorySize=` in `[ENHANCED]` of `config.ini`, applied when the game starts). Code: `src/loader/src/inventory.cpp`, `inventory_logic.h` (tested in `src/loader/test/inventory_test.cpp`). Addresses are for the Jan 28 2025 build.

The bag is really bigger: picking up, adding, stacking, reloading, finding an item, organizing and the save all see every slot. The inventory screen keeps its six-slot bag window, which **scrolls** by a row, with a scroll bar beside it. Why the screen doesn't show all slots at once, and what that would take, is under [The inventory screen](#the-inventory-screen).

| 10 slots, rows 1–3 | rows 3–5 | 8 slots, rows 2–4 |
|---|---|---|
| ![](images/inventory-size/10-rows-1-3.jpg) | ![](images/inventory-size/10-rows-3-5.jpg) | ![](images/inventory-size/8-rows-2-4.jpg) |

## The bag in memory

`sItem` (`*0xDCBF44`, allocated with 0xA4 bytes at `0x59D842` `push 0xA4`, constructor `0x4DC600`) holds both bags back to back: Rebecca's at `+0x20`, Billy's at `+0x60`, 0x40 bytes each ([[Item IDs]] § Inventory layout), then two flags at `+0xA0`/`+0xA1`. They can't grow where they are.

The game's bag code addresses a slot by index, `bag + 4 + index * 8`, through `tsl::array` accessors whose bounds checks are asserts that crash (`cmp x,6; jb` before `push 0xCB57AC; push 0x32; push 0xCB57D0 "...\tsl/array.h"; call 0x401F50`, which writes to address 0). Several indices mean something else:

| Index | Meaning |
|---|---|
| 0–5 | the six slots |
| 6 | the personal item (Lighter, Mixing Set). It really is `items[6]`, at `+0x34`: set slot `0x4DAF30`, clear slot `0x4DB270`, find item `0x4DB130` and remove item `0x4DB910` all treat 6 that way |
| 7 | a file or map (never stored; the functions above return early) |
| 10 | returned by "can add" `0x4DAFB0` and add item `0x4DB4C0`: the item went onto stacks already in the bag (`0x4DBC70`, `0x4DC070`) |
| 11 | returned by "can add" when asked to (4th argument): a recovery item to use at once |

So the extra slots get indices that clash with none of these and keep two-slot pairs on an even index: **8, 9, 12, 13**. In memory they follow the vanilla bag, so a bag is the vanilla 0x40 bytes, then `items[7].count` (unused), then `items[8..13]`:

```c
struct BigBag {         // 0x74 bytes
    i32  charId;        // +0x00  1 Rebecca, 5 Billy
    Item items[6];      // +0x04  slots 0-5
    Item personal;      // +0x34  "slot 6"
    i32  equipped;      // +0x3C  slot index or -1 (= items[7].id)
    i32  unused;        // +0x40
    Item extra[6];      // +0x44  slots 8, 9 (8 slots), 12, 13 (10 slots); 10 and 11 unused
};
```

The prototype makes `sItem` bigger (0xA4 + 2 × 0x74) and puts the two big bags at `+0xA4` (Rebecca) and `+0x118` (Billy). The bag getters return them:

| Getter | Patched at | Vanilla code there |
|---|---|---|
| `0x4DC8B0` bag by character id | `0x4DC8D2` (Billy), `0x4DC8D8` (Rebecca) | `lea eax,[ecx+0x60]; ret 4` |
| `0x4DC8E0` the controlled character's bag | `0x4DC937`, `0x4DC93F` | `lea eax,[esi+0x60]; pop esi; add esp,8; ret` |
| `0x4DCA00` the partner's bag | `0x4DCA54`, `0x4DCA5C` | the same (the item box's hook on this function's entry still runs first) |

The vanilla bags stay where they are and are only used where the game copies whole bags in and out of `sItem`: the new game setup `0x4DDA30` (also called by the constructor; it writes the starting items straight into `+0x24`…`+0x9C`), the slot load `0x4DDCE0` and the slot save `0x4DDDD0` (both go through `0x4DC300` / `0x4DC370`, which copy 0x3C bytes of one bag). After the setup and the load they are copied into the big bags; before the save, the big bags are copied into them. `0x4DD6A0` (an `sItem` method: the total count of an item in a character's bag, 0 if that character is dead) reads `+0x20`/`+0x60` itself and is replaced.

### Code that loops over the slots

Code that works on one slot needs only its bounds checks raised: the loader raises every check against 6 in `0x4DA800`–`0x4DE000` (80 of them) to 14. These loop over the slots (with `cmp x,6` loop bounds, and some with six-entry arrays on the stack) and are replaced; for a vanilla-sized bag (the vanilla bags, the item box's view) the game's own code still runs, through a trampoline.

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

Add item `0x4DB4C0` refuses a slot ≥ 6 from "can add" (`cmp esi,6; jae` at `0x4DB5D9`); it is raised to 14. Not changed (they loop over six slots and miss the extra ones): `0x57F5A0` (gives the partner a handgun if the bag has item 3 or 4), `0x5D97B0`, `0x5DA350`, `0x5DA7F0`, `0x5DC3B0` (inventory screen code, which only ever sees a six-slot view, below).

## Save data

`data0.bin`'s slot struct keeps the vanilla 2 × 0x3C bytes of bags (`slot + 0x1C78C`; the slot load and save are `0x6127D0` / `0x6136D0`, `call 0x4DDCE0` at `0x612861`, `call 0x4DDDD0` at `0x6138D6`). It gets slots 0–5, the personal item and the equipped index, with -1 when the weapon is in an extra slot, so a save still loads without the loader (the extra slots are then gone). The extra slots go in a block at the very end of the file, after re0box's `IBOX` block ([[Item Box]] § Save data) or whatever else is there:

```
"IBAG" u32 version (1) u32 slots (20)
20 x { u8 used; 2 bags (Rebecca, Billy) x { i32 equipped; 4 x { i32 id; i32 count } } }   (slots 8, 9, 12, 13)
u32 block size (1480, all of it) "IBAG"
```

The size and magic at the end let the reader find the block from the end, whatever comes before it. `itembox.cpp`'s `data0.bin` hooks take it off before they read the `IBOX` block and put it back after it when writing. With the setting at 6 the loader doesn't touch it, and it stays in the file as trailing bytes.

## The inventory screen

The inventory screen (`ui\20_sub\sub`, unit `uGUISubMenu`, menu object `edi` in its update `0x5E1D10`) is built for six slots:

* **GUI instances.** Each bag window has 7 small slot instances (`i_item_s_R01`–`07`, the 7th is the Equipped box), 4 for two-slot items (`i_item_b_R01`–`04`) and 8 counts (`iNum_item_R01`–`08`), and the same with `_L` for the partner's window. They are children of `Null_item_R` / `Null_item_L` (instance fields: `+0x08` next sibling, `+0x0C` first child). The menu keeps pointers to them in six-entry arrays: the controlled character's window at `menu + 0x45C` (two-slot `+0x45C`, slots `+0x468`, counts `+0x4B0`, …), the partner's at `+0x4F4`.
* **Textures.** Each slot icon is a texture id in the `rGUI`'s texture table, swapped in with `0x885D40(rGUI, id, rTexture*)` by `0x5E6D40` (draws one bag window) from the tables at `0xCE21CC` (small, R), `0xCE21BC` (big, R), `0xCE21F8`, `0xCE21E8` (L). The file has 31 textures and all of them are in use (14 slot icons, 8 two-slot icons, 2 personal items `0xF`/`0x10`, 7 for the screen itself), so there is none to spare for another slot.
* **The cursor.** `menu + 0x2B4` (the controlled character's window), `+0x2B8` (the second item when combining), `+0x2BC` (the partner's window), `+0x2C4` (on the second half of a two-slot item), `+0x2C8` (on the personal item). The same value is the slot index (`bag + 4 + cursor * 8`) **and** the index into the instance arrays and texture tables. The handlers move it by ±1 and ±2 with bounds 0 and 6, e.g. up `0x5E1FF8` (`mov ecx,[edi+0x2B4]; add ecx,-2; js 0x5E207D` = into the tabs) and down `0x5E20D6` (`add eax,2; cmp eax,6; jge 0x5E510E` = no move).
* **Item get.** Picking something up runs in the same room phase (5) and menu, with `sSubMenu` (`*0xDCEBD0`) `+0x30` = 1 (0 for the inventory proper, `+0x2C` its mode: 6 the inventory).

Showing every slot at once would need more slot instances and texture entries in `ui\20_sub\sub` (all eight `sub_menu_<lang>.arc`), bigger instance arrays than the menu object has room for (or every access to them redirected), and the cursor's slot index separated from its icon index at every site in the screen's code (combine, exchange, the exchange preview `0x5E7370`, the cursor graphics, the mouse hit tests).

The prototype keeps the screen as it is and gives it **views** instead: while the inventory proper is up (room phase 5, `sSubMenu+0x30` = 0), the bag getters return a vanilla-sized copy of each big bag, six slots from a row `top`, with the personal item and the equipped index (-1 if the weapon is outside the view). The screen and everything it calls (use, equip, combine, examine, leave, exchange, organize) work on the views as on a vanilla bag.

* Up from the top row (`0x5E1FF8`) and down from the bottom row (`0x5E20E2`) scroll the controlled character's view by a row when there is one, else do what they did (the tabs; nothing).
* A view is written back into its bag when it scrolls and once the screen has closed (the first bag request after the phase changed, or the loader's per-frame tick), and the bag is organized then.
* The Equipped box (`mov edi,ecx; call 0x4DB3F0` at `0x5E7041`) shows the bag's weapon when it is outside the view.
* A scroll bar is drawn beside the bag window with Direct3D (the debug menu's `Present` hook, `debugdraw.cpp`) while `sSubMenu+0x2C` is 6.

| A weapon in slot 12 | Equipped from there, window scrolled back up | Options → Enhanced |
|---|---|---|
| ![](images/inventory-size/10-command.jpg) | ![](images/inventory-size/10-equipped-elsewhere.jpg) | ![](images/inventory-size/options.jpg) |

## Tested in game

Jan 28 2025 exe with gbe_fork, 10 slots unless noted:

* A new game, then 7 items given with `biorand-debug.ini` `give=`: they fill slots 2–5, 8, 9, 12, 13. The screen scrolls down twice and back; the scroll bar follows.
* Equip a handgun in slot 12 (its command list is the usual Equip, Combine, Examine, Leave); after closing, the bag's equipped index is 12. Scrolled back to the top, the Equipped box still shows it.
* `tr04` with slots 0–5 full: the Green Herb is offered ("Take the Green Herb?") and goes into slot 8. Vanilla says "You cannot carry this item now." (also what the prototype did before the item get screen was excluded from the views).
* Save to slot 1 (debug menu), restart, Load Game: slots 8, 9, 12 and the equipped weapon in slot 12 come back. `data0.bin` grew by 1480 bytes (the `IBAG` block).
* 8 slots: the 9th item given is refused ("bag full"); the window scrolls to slots 2–7 and no further.

| Slots 0–5 full | The herb, in slot 8 |
|---|---|
| ![](images/inventory-size/pickup-1-full.jpg) | ![](images/inventory-size/pickup-4-in-slot-8.jpg) |

Not tested: exchanging with Billy (the partner's window shows his first six slots, without scrolling), reloading from ammo in an extra slot, the item box, Wesker and Leech Hunter modes.

## Limits

* Combining works only between items in view together: the combine cursor (`+0x2B8`) doesn't scroll, since the first item's view index would change under it.
* The partner's window shows slots 0–5 of the partner's bag; items in their extra slots can't be exchanged.
* A setting change takes effect at the next start, and a save made with 8 or 10 slots, loaded with fewer, loses the items in the extra slots.
* The bot channel's snapshot still reports six slots.
