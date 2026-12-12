# Item Box

A box shared by Billy and Rebecca, opened from any typewriter ([#129](https://github.com/biorand/re0/issues/129)). It does what descawed's [re0box](https://github.com/descawed/re0box) does, and reads and writes re0box's save layout, but it is our own code in the loader (`src/loader/src/itembox.cpp`, `itembox_logic.h`, `x86emit.h`). re0box has no license file, so none of its code is used: it was only read for the approach and the addresses, and every address below was checked against the Jan 28 2025 `re0hd.exe` (unpacked with Steamless).

Later work: a box placed in rooms ([#132](https://github.com/biorand/re0/issues/132), in progress: [[Item Box Model]]), and key-item logic for the box ([#131](https://github.com/biorand/re0/issues/131), see [Key-item logic](#key-item-logic)).

## Settings

| Config key | Values | Default | What |
|------------|--------|---------|------|
| `itembox/mode` | `None`, `Typewriter`, `Box` | `None` | `None` is the vanilla game. `Typewriter`: every typewriter offers the box, with or without an ink ribbon. `Box`: an item box (RE1HD's model) stands in every typewriter room and opens when examined; typewriters only save, as in vanilla. See [[Item Box Model]] (#132). `ItemBoxMode` in `src/BioRand.RE0/Randomization/ItemBoxOptions.cs`. |
| `itembox/list` | `true`, `false` | `true` | Whether the mod has RE1HD's box list ([[Item Box Screen]], #133). Off ([#161](https://github.com/biorand/re0/issues/161)): the mod leaves out `other_box.gui` and its two textures, the loader finds no `other_box.gui` and the box opens in the game's own partner bag window, six slots at a time (see [The box screen](#the-box-screen)). The `item_box`/`allow_leave` lines of `mod.ini` are the same either way. |
| `itembox/allow-leave` | `true`, `false` | `false` | Whether the inventory's Leave option still drops items on the floor while there is a box. Like re0box's `allowLeave`. |

Shown on the General page, group "Item Box", in this order: Item box, RE1 list view, Allow leaving items. The group has no description (#161).

### Loader settings (`mod.ini`)

The loader reads `item_box` and `allow_leave` from the mods' `mod.ini` files ([[Loader]] § mod.ini, [#147](https://github.com/biorand/re0/issues/147)): each key from the last mod in load order whose `mod.ini` has it, logged as `itembox: item_box from the mod.ini of <mod>`. Seeds made before #147 had them in `seed.ini` (`# BioRand: loader settings of this seed` and the same two lines); the loader still reads it when no `mod.ini` sets either key.

```ini
item_box=typewriter
allow_leave=0
```

`item_box` is `none`, `typewriter` or `box`. Anything else means `none`, with a log line, even after an earlier valid line. `allow_leave` is `0`/`1` (or `false`/`true`, `no`/`yes`, `off`/`on`); anything else means `0`, with a log line. The parsing is `ParseSettings` in `itembox_logic.h`, unit-tested. With `box`, the typewriter messages are not patched, and examining a box opens it ([[Item Box Model]] § Examine). Without these settings the box is off. Only seeds with a box have them in `mod.ini` and carry the patched message archives; a `None` seed has neither.

## How it works

### Typewriter

The typewriter code (`0x57AD03` checks for an ink ribbon, item `0x37`) shows `commonmsg` message 12 with a ribbon and message 13 without one. Then, with a ribbon, a Yes answer asks `sRoomControl` for room phase 6 (save screen). Before any of this, `save_point` runs the typewriter's own checks (game state, controlled character, partner; see [[Item Box Model#before-the-prompt-the-typewriters-own-checks]]); when one fails, the typewriter shows message `0x1C` or `0x1D` and the box is not offered.

| Site | Original | Patch |
|------|----------|-------|
| `0x57AD69` (ribbon) | `C7 47 10 00 00 00 40` `mov [edi+0x10],2.0f` | Remember "had a ribbon", then the original. |
| `0x57ADA4` (no ribbon) | `C7 47 10 00 00 00 00` `mov [edi+0x10],0` | Remember "no ribbon", then the original. Message 13 now ends with a choice (see below), so the typewriter waits for it like for message 12. |
| `0x57ADF7` (choice) | `83 7C 24 60 01` `cmp dword [esp+0x60],1` (then `jne 0x57A9FE`) | Calls our handler with the choice (`[esp+0x60]`: 1 = first, 2 = second, 3 = third, 0 = cancelled). With a ribbon: 1 saves, 3 opens the box. Without: 1 opens the box. Sets ZF so the original `jne` goes on only when something is to be done. Logged: `itembox: typewriter choice 3 (with ink ribbon): open the box`. |
| `0x57AE36` (phase) | `E8 C5 5F 09 00` `call 0x610E00` (request phase 6) | When the box is to be opened: prepare the inventory (`0x5D7550`, `thiscall` on `*(0xDCEBD0)`), open the box, and request phase **5** (inventory) instead of 6. |

### Messages (`commonmsg` in `msg_<lang>.arc`)

The generator patches `nativePC\arc\message\msg_<lang>.arc` for every language (eng, fre, ger, ita, spa, jpn, chS, chT). If any of the eight archives is missing from the game folder, generating fails with a user error that names them: a language left vanilla would show message 13 without a choice while the loader waits for one. It patches entry `message\message_commonmsg_<lang>` (type `0x242BB29A`, `rGUIMessage`), and ships them in the seed (`src/BioRand.RE0/Mod/ItemBoxMessages.cs`). The game has a three-choice selector already: `<SEL Yes_No_Use>` shows Yes, No and message 99 ("Use", "Utiliser", "Verwenden", "Usa", "Usar", "使う", "使用", "使用").

| Message | Vanilla (eng) | Patched (eng) |
|---------|---------------|---------------|
| 12 | `\r\n<CNTR>There is a typewriter.<PAGE>\r\nRecord data?\r\n<SEL Yes_No>` | `…<PAGE>\r\nRecord data? (<RGB 3CFF3C>Use</RGB>: open the item box)\r\n<SEL Yes_No_Use>` |
| 13 | `…There is a typewriter.<PAGE>…If you have an <RGB 3CFF3C>ink ribbon</RGB>,\r\nyou can save your data.` | the same, then `<PAGE>\r\nOpen the item box?\r\n<SEL Yes_No>` |

* A page with a `<SEL …>` shows its text on **one line**: a `\r\n` before the question's text is kept as an empty line, but a `\r\n` between two lines of text is dropped (observed: "Record data?(Use: …" with no break). So the hint goes on the question's line, after a space (none for jpn/chS/chT, whose hint starts with a full-width parenthesis).
* Every character we add is already in that language's own messages, so the font has it (checked by a game-data test).
* The texts: "open the item box" / "Open the item box?" (eng), "ouvrir la malle" / "Ouvrir la malle ?" (fre), "Kiste öffnen" / "Die Kiste öffnen?" (ger), "apri il baule" / "Aprire il baule?" (ita), "abrir el baúl" / "¿Abrir el baúl?" (spa), "アイテムボックスを開く" / "アイテムボックスを開きますか？" (jpn), "打开道具箱" / "打开道具箱？" (chS), "打開道具箱" / "打開道具箱？" (chT).

#### GMD format (v2, as far as we use it)

```
0x00 char magic[4]        "GMD\0"
0x04 u32  version         0x00010302
0x08 u32  language
0x0C u64  (unknown)
0x14 u32  labelCount
0x18 u32  messageCount
0x1C u32  labelTextSize
0x20 u32  messageTextSize  the messages: the last messageTextSize bytes of the file
0x24 u32  nameLength       then the name and its NUL, the label entries and the label text
```

Messages are UTF-8, each ended by a NUL, in index order. Labels point at messages by index, not by offset, so a message can change length as long as `messageTextSize` is updated (`src/BioRand.RE0/Mod/GmdFile.cs`). `commonmsg` has 100+ messages in every language; 12, 13 and 99 are the same messages in all of them.

### The box screen

The box uses the inventory's partner bag view (the exchange screen). While the box is open, "the partner's bag" is a six-slot **view** of the box; scrolling moves the view by one row (two slots).

| Site | Original | What we do |
|------|----------|------------|
| `0x4DCA00` get partner bag | `83 EC 08 56 8B F1` (prologue) | Box open: return the view. Else run the original (trampoline: the 6 bytes, `jmp 0x4DCA06`). |
| `0x4DC775` organize partner bag: partner | `E8 B6 05 49 00` `call 0x96CD30` | Box open: the box is the "partner". |
| `0x4DC785` organize partner bag: bag | `E8 E6 14 03 00` `call 0x50DC70` (get character bag) | Box open: return the view, so the game's organize (`0x4DA9D0`, `ret 4`) tidies the view. |
| `0x4DAF17`, `0x4DAF2A` organize end | `83 C4 3C C2 04 00` | After the game organized the view, copy it back into the box and lay the box out again (only if the view is tidy). The game's organize puts two-slot items first, so within the view they move to the top. |
| `0x5E3BDA` cursor up | `0F 8C 2E 15 00 00` `jl 0x5E510E` | Past the first row: scroll the view up one row, redraw (`0x5E7240`), play `0x802`. At the top: as vanilla (no move, not circular). |
| `0x5E3CA5` cursor down | `0F 8D 63 14 00 00` `jge 0x5E510E` | Past the last row: scroll down one row, until the row of the last item is the view's top row (the rows below it are empty, to put things in). |
| `0x5E3D61` cursor left | `B9 05 00 00 00 0F 48 C1` `mov ecx,5; cmovs eax,ecx` | Left from slot 0: scroll up and go to the right column, or stay at the top. |
| `0x5E3E6D` cursor right | `83 F8 06 0F 4D C1` `cmp eax,6; cmovge eax,ecx` | Right from slot 5: scroll down, or stay at the end. |
| `0x5E3ECA` cursor right (two-slot) | `C7 87 BC 02 00 00 00 00 00 00` `mov [edi+0x2BC],0` | The same for a cursor on a two-slot item. |
| `0x5E1EBF` inventory open animation | `E8 AC A2 FF FF` `call 0x5DC170` (arg 4) | Box open: show the partner bag panel (`[menu+0x2CA]=1`, animation 1). |
| `0x5E1EF6` inventory start | `FF 87 94 02 00 00` `inc [edi+0x294]` | Box open: allow exchanging (`[menu+0x28B]=0`, saved and restored), even when alone. |
| `0x5E2F3A` change character | `80 BF CA 02 00 00 01` `cmp byte [edi+0x2CA],1` | Box open: the partner panel stays the box. |
| `0x5D8D03` inventory close | `8B 46 60 6A 00` | Close the box (log `itembox: closed (n slots) [...]`). The exchange state at `[menu+0x28B]` is not written back: the game sets it again from its story flag (`0x5E7B0D`) the next time the menu opens. |
| `0x5E4204` exchange: partner free slots | `E8 77 72 EF FF` `call 0x4DB480` | Putting a two-slot item on a box slot that has no free aligned pair: make room (insert two empty slots after the cursor's row, scrolling first when the cursor is on the last row). Logged as `itembox: made room for a two-slot item`. |
| `0x5E40E3` exchange: shaft key check | `E8 A8 23 F4 FF` `call 0x526490` | The check that keeps the two Shaft Keys apart reads the partner (`ecx`), which is null when the box is used alone. Box open or no partner: skip it (`jmp 0x5E41AD`). |
| `0x5E39A4` Leave: sound | `00 08 00 00` (imm of `push 0x800`) | Only with `allow_leave=0`: `0x805` (the fail sound). |
| `0x5E39AD` Leave: state | `C7 87 94 02 00 00 09 00 00 00` `mov [edi+0x294],9` | Only with `allow_leave=0`: `EB 08` (skip to `0x5E39B7`), so Leave does nothing. |

Useful functions and fields: `sPlayer` `*(0xDCBF3C)`, partner at `+0x3C`; `sItem` `*(0xDCBF44)`, Rebecca's bag at `+0x20`, Billy's at `+0x60` ([[Item IDs]] § Inventory layout); bag count free `0x4DB480` (`thiscall(bag)`), bag add `0x4DB4C0` (`thiscall(bag, id, count)`, returns the slot or −1); inventory menu (`edi`): `+0x28B` exchange state, `+0x294` state, `+0x2BC` partner cursor, `+0x2CA` partner panel shown.

**Personal items** (Mixing Set, Lighter, chemicals in the personal slot) are not in `items[6]`, and their menu has no Exchange (Use, Combine, Examine, Switch), so they can't go in the box by construction. **Two-slot items** are `5, 6, 7, 8, 9, 11, 12, 23, 104`; the filler `180` follows them in the next slot ([[Item IDs]]).

### Box layout

`ItemBox` (`itembox_logic.h`, tested in `src/loader/test/itembox_test.cpp`) keeps the box as slots. Laying out (after every change and on load):

* Empty slots are dropped; items keep their order.
* A two-slot item always starts on an even slot. If it would start on an odd one, the next one-slot item fills the gap first; if there is none, the last one-slot item before it moves to the end.
* Stray fillers are dropped and every two-slot item gets its filler.

The view is six slots from `top` (even). Scrolling down stops once the last item's row is the view's top row; neither direction wraps. Scrolling and closing first take into the box any change the game made in the view (`SyncFromView`), so they don't depend on the organize pass having run.

### New game

`0x41240C` (`E8 9F EE FF FF` `call 0x4112B0`) runs once when a new game starts: the box is emptied.

## Save data

`data0.bin` (Steam remote storage, `%APPDATA%\GSE Saves\339340\remote\data0.bin` with gbe_fork) is **2,337,008** bytes in the vanilla game. re0box appends its box data after it; we read and write the same layout:

```
"IBOX"                                   4 bytes
20 times (one per save slot):
    u32 count
    count times { i32 id; i32 count; }   the slots of that save's box, fillers (180) included
```

All little-endian. Empty slots may be in the list (re0box writes them); they are dropped on load. A box with no items is `count = 0`. Anything after the IBOX block (a later BioRand chunk, say) is kept as it is and written back after it.

| Site | Original | What we do |
|------|----------|------------|
| `0x8B3755` read (memory stream over the file buffer) | `55 53 8D 4C 24 34 E8 A0 69 E4 FF` `push ebp(size); push ebx(buf); lea ecx,[esp+0x34]; call 0x6FA100` | The game read the whole file into `buf` (`ISteamRemoteStorage::FileRead`, vtable `+4`, size from `GetFileSize`, vtable `+0x30`). The file name is the game's own buffer at `[esp+0x7C]` here (built at `0x8B36A1`, `[esp+0x70]` before the three pushes). Only for `data0.bin`: we parse what follows the vanilla 2,337,008 bytes and give the game only the vanilla size. Another file is left alone (logged). |
| `0x8B3AA1` write | `50 8B 07 8B CB FF D0` `push eax(name); mov eax,[edi]; mov ecx,ebx; call eax` (`FileWrite`, vtable `+0`, returns to `0x8B3AA8`) | When the game writes `data0.bin` with the vanilla size, write the vanilla data plus our block in one `FileWrite`. Any other write is passed on unchanged. `ISteamRemoteStorage` is `[0xCB1458]`. |
| `0x6136D9` save slot | `69 FF 50 C8 01 00` `imul edi,edi,0x1C850` | `edi` = slot (0–19): the live box goes into that slot's box. |
| `0x6127E1` load slot | `69 F6 50 C8 01 00` `imul esi,esi,0x1C850` | `esi` = slot: that slot's box becomes the live box. The game runs this for **every** slot when it reads `data0.bin` (at startup and again before loading), and last for the slot being loaded. |

Rules:

* `item_box=none`: only the two read/write sites are installed. Whatever follows the vanilla data is kept byte for byte and written back on every save (log `itembox: wrote data0.bin: 2337008 + 172 bytes (kept as read)`). A re0box or BioRand box in a save is never lost by playing a `None` seed.
* `item_box=typewriter`: an IBOX block is read; a save without one starts with empty boxes. If the bytes after the vanilla data are not a valid IBOX block, they are kept as they are, **no box data is written** (the log says so with `itembox: error:`), and the game still works.
* A slot's box is kept when the game shows that slot as "No Data"; it is replaced the next time the slot is saved.
* Loading a slot drops items with an id outside 1–180 or a negative count, with a log line, so a damaged or foreign block never reaches the bag code.
* Why the save hooks are installed with `item_box=none` too: without them the game writes only the vanilla 2,337,008 bytes, so one save with a `None` seed would delete every box saved by a box seed (or re0box). The decisions (`ReadSave`, `TailToWrite` in `itembox_logic.h`) are unit-tested for both modes.
* Patching is all or nothing. Every site is checked first; if writing one fails, the patches already written are put back and nothing is installed (a read hook without its write hook would drop the box data on the next save). With `item_box=typewriter` the log then says that the typewriter still offers the box (the seed's messages) but choosing it does nothing.

## re0box

re0box ships `scripts\re0box.asi` and needs an ASI loader as `dinput8.dll`, which our loader replaces. So:

* re0box loaded in the process (`re0box.asi` or `re0box.dll` module): the loader installs **nothing** of the item box or the save hooks, and logs `itembox: re0box is loaded; it provides the item box and its save data, so BioRand doesn't`.
* `scripts\re0box.asi` present but not loaded (the usual case, since our `dinput8.dll` doesn't load `scripts\`): logged, and BioRand provides the box. Saves made with re0box load with their boxes.

## Key-item logic

Not in #129. The seed's key-item logic doesn't use the box: items are placed as without it, so every seed stays beatable whether or not the player uses the box. Using the box for logic needs deposits and withdrawals in time order across the two characters, which the current solver (static per-character item groups) can't express. Follow-up: [#131](https://github.com/biorand/re0/issues/131).

## Debug options

In `biorand-debug.ini` ([[Loader]] § Debug options):

* `box_items=<id>[:<count>],...` fills the box in the first room (before a `warp`), e.g. `box_items=32:15,43,44,45,53,5,38,6,63:1`. Fillers are added after two-slot items. Logged as `itembox: filled from biorand-debug.ini (11 slots) [...]`. Ignored when the seed has no box. The harness writes it with `Set-Re0Debug -BoxItems 32:15,43`.
* `give=<id>[:<count>]` now also takes two-slot items (it uses the game's bag add, `0x4DB4C0`).

## Logging

Every line starts with `itembox:`. At startup: `item_box from the mod.ini of …` (`seed.ini from …` for an old seed), `item_box=… allow_leave=…`, `installed 27 patches (item box and save data)` (or `installed 2 patches (save data pass-through only)`), or `error: unexpected code at 0x… (…)` / `error: could not patch 0x… (…); undoing the N patches written, nothing installed`, then `error: the item box is not available: …` with a box seed. `unknown item_box '…'` and `unknown allow_leave '…'` for bad settings. During play: `read save data; IBOX block with N non-empty boxes, M bytes after it`, `read <file> (N bytes): not the save file, left alone`, `slot N: dropped M items with an unknown id or a negative count`, `loaded from slot N (…) […]`, `new game, box emptied`, `typewriter choice …`, `opened`, `closed`, `saved to slot N`, `wrote data0.bin: 2337008 + N bytes (IBOX)`.

## Verified in game (#129)

Jan 28 2025 build, gbe_fork, seed 129, room `tr04` (Cabin, typewriter zone `(2590..2645, 19..61)` in world X/Z):

* No ink ribbon: "There is a typewriter." → "If you have an ink ribbon, you can save your data." → "Open the item box? Yes / No"; Yes opens the box. With a ribbon: "Record data? (Use: open the item box) Yes / No / Use"; Yes saves as before, Use opens the box.
* The box shows in the partner panel. With 11 slots in the box, down scrolls row by row past slot 6 and stops after the last row; up scrolls back to the top and stops. Two-slot items (Hunting Gun, Shotgun) show over two slots.
* Exchange: Handgun into the box; Hunting Gun out of the box (two slots in the bag); Hunting Gun onto the Green Herb in the box (room made, the herb comes out).
* The Mixing Set's menu has no Exchange.
* `allow_leave=0`: Leave does nothing (fail sound). `allow_leave=1`: "Leave the Handgun? Yes" drops it. Right after, the message bar shows "Invalid Message" and the emptied slot keeps its count until the cursor moves (the game's; cosmetic).
* Saved slots 5 and 6 with different boxes; IBOX in `data0.bin` has both. After quitting and restarting, loading slot 5 shows slot 5's box. A `data0.bin` with an IBOX block written by a separate script from the layout above (re0box's format, with empty slots and a stray filler) loads, and slot 6 shows that box (Hookshot, Magnum, Magnum Ammo, Gold Ring, Jewelry Box).
* `None` seed: the typewriter asks "Record data? Yes / No" as vanilla; saving writes the 172 bytes after the vanilla data back unchanged.
* `scripts\re0box.asi` present (not loaded): logged, the box works.
* **With Billy as partner** (new game warped to `pl0f:0`, whose entry event brings Billy into the party, then warped to `tr04`):
  * Before the box: the inventory shows Billy's command panel and, with Q, his own bag, as in the vanilla game.
  * Box opened as Rebecca: the panel shows the box instead of Billy's bag; Q switches between Billy's command panel and the box. Rebecca's Handgun went into the box; Billy's bag was untouched.
  * In the box screen, Partner → Change switches control to Billy; Q then shows the box (not Rebecca's bag), and Billy's Knife went into the box for the Green Herb. Rebecca's bag was untouched.
  * After closing the box, the inventory shows Rebecca's own bag again, and a normal Billy ↔ Rebecca exchange works.
  * Box opened at the typewriter as Billy: the box, with Billy's bag and his personal item (Lighter).
  * Cosmetic: the box screen keeps the partner's portrait and health at the top.

The debug bot's `LoadSlot` action is not a reliable way to test loading: once it started a new game instead. Loading from the title screen's Load Game was used.

Forcing the train partner join out of order (setting flag 85 and warping into `tr0f` to run its join events) makes the game stop itself in its fatal-error routine `0x401F50` (it formats a message, then writes to address 0; WER reports `re0hd.exe+0x1F78`), with the item box on or off. Use the `pl0f:0` warp to get a partner instead.

### After the review fixes (#140)

Same build, gbe_fork, seed 129 (`Typewriter`), new game warped to `tr04`:

* The first build of the fix gave the read hook an empty file name: the emitter's `lea ecx,[esp+disp8]` sign-extends, so `0x84` became `−0x7C`. With that bug the hook would have left `data0.bin` alone and read no boxes. `LeaEcxEsp` and `PushEspDisp` now use a 32-bit displacement above `0x7F` (unit-tested).
* With the fix: `read save data (2337008 bytes, no box data)` at startup. The typewriter without a ribbon opens the box (`typewriter choice 1 (without ink ribbon): open the box`, `opened`, `closed`). With a ribbon, Yes saves to slot 0: `saved to slot 0`, then `wrote data0.bin: 2337008 + 84 bytes (IBOX)`.
* `data0.bin` was restored from its backup afterwards (hash checked).
