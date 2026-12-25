# Item IDs

Resident Evil 0 HD Remaster item IDs (`0`–`179`, plus internal slot-2 filler `180`), asset codes, inventory slot sizes, character restrictions, lift allowlists, combination recipes, and `.rdata` tables.

All executable addresses assume the **Jan 28 2025** Steam build (`MasterRelease Jan 28 2025 16:45:59`, image base `0x400000`, no ASLR; `.rdata` at `0x00CB1000`, raw offset `0x008AFE00`).

## Verification

* **Static game-data extraction only** (live in-game item replacement / overlay testing not yet performed per [Workflow](Workflow.md)):
  * `nativePC/arc/message/msg_eng.arc` (`message\message_item_name_eng`, `message\message_item_text_eng`, `message\message_status_msg_eng`, `message\message_blend_eng`, `message\message_omake_eng`, `message\win\message_file_text_eng`) and `msg_jpn.arc`.
  * `nativePC/arc/ui/item_tex.arc` (116 icon textures: `100×80` single-slot vs `200×80` two-slot).
  * `nativePC/arc/game/{we,cu,am,re,sa,ke,mp,fa}/` model/pickup archives (`b` examine, `s` pickup, `h` held).
  * `nativePC/arc/game_systems/ingame.arc` (`item\itemAngleData`), `arrange/loctbl.arc`, and all 218 `.bes2` scripts in `nativePC/arc/scene/*.arc`.
  * `re0hd.exe` `.rdata` item tables (`0x00CC6E40`–`0x00CC7B9F`, `0x00CE209C`–`0x00CE269B`).
* Cross-checked against [References](References.md): `RE_InventoryMod`, `RE0-Autosplitter`, and `SRTPluginProviderRE0`.

## Category layout and asset naming

`re0hd.exe` maps an item ID to a 2-character category prefix (`0x00CC7B40`) and upper-bound cutoff (`0x00CC7B88`). Asset names use `<prefix><id - base:02x>` (lowercase hex); inventory icons load `ui\12_item\tex\%2s%02x_ID` (`0x00CE20AC`), maps use `mpitem%02x_ID` (`0x00CE20E8`), and the HD Remaster Suitcase uses `ke56_ID` (`0x00CE2108`).

| Category | Prefix | Base ID | Cutoff (`0x00CC7B88`) | Item ID range | `arc/game/<prefix>/` suffixes |
|----------|--------|--------:|----------------------:|---------------|-------------------------------|
| Weapons | `we` | 0 | 25 | `0`–`24` | `b` (examine), `s` (pickup), `h` (held) |
| Custom parts | `cu` | 25 | 31 | `25`–`30` | `b`, `s` |
| Ammunition / throwable | `am` | 31 | 42 | `31`–`41` | `b`, `s` |
| Recovery (herbs / spray) | `re` | 42 | 54 | `42`–`53` | `b`, `s` |
| Save (ink ribbon) | `sa` | 54 | 56 | `54`–`55` | `b`, `s` |
| Key items | `ke` | 56 | 142 | `56`–`141` | `b`, `s` |
| Maps | `mp` | 142 | 149 | `142`–`148` | `s` |
| Files / documents | `fa` | 149 | `-1` | `149`–`179` | `s` |

## Inventory layout, two-slot items, and restrictions

Each character holds a 64-byte `Bag` inside `sItem` (`0x00DCBF44`; Rebecca at `+0x20`, Billy / Wesker at `+0x60`), verified in `RE_InventoryMod`:

```c
struct Item {           // 0x08 bytes
    i32 id;             // +0x00  item ID (0 = empty, 180 = 2nd-slot filler)
    i32 count;          // +0x04  ammo / quantity (0 for filler or key items)
};

struct Bag {            // 0x40 (64) bytes
    i32  unknown00;     // +0x00
    Item items[6];      // +0x04  3 rows of 2 main inventory slots
    Item personal_item; // +0x34  105/106 Lighter (Billy) or 123 Mixing Set (Rebecca)
    i32  equipped_idx;  // +0x3C  index into items[0..5], or -1 if unequipped
};
```

### Two-slot items and ID `180` (`0xB4`)

* **Two-slot items** (`0x00CE20C8`, matching the eight `200×80` textures in `ui/item_tex.arc`): `5` (Hunting Gun), `6` (Shotgun), `7` / `8` / `9` (Grenade Launcher), `11` (Sub-Machinegun), `23` (Rocket Launcher), `104` (Hookshot). Unused ID `12` is also flagged as two-slot in `RE_InventoryMod` (`TWO_SLOT_ITEMS`).
* A two-slot item always starts at an even index (`0`, `2`, `4`) in `Bag.items[]`, and the game places internal filler ID **`180` (`0xB4`)** (`count = 0`) in the following odd slot (`i + 1`).
* **`180` vs HD Remaster Suitcase**: Inside `Bag.items[]`, `180` is strictly the two-slot filler. Separately, `message_item_name_eng[180]` (`item_name_180`) stores `"Suitcase"` for the HD Remaster personal-slot costume switcher (`status_msg_58` "Change personal item", hardcoded icon `ui\12_item\tex\ke56_ID` at `0x00CE2108`), which replaced the GameCube version's `141` (`Closet Key`).

### Character restrictions and special behaviors

* **Billy** (and Wesker in Wesker Mode):
  * **Lighter (`105` empty / `106` fueled)**: occupies Billy's `personal_item` slot (`+0x34`); cannot be dropped, exchanged, or placed in lifts (`status_msg_51`/`52`).
  * **Blue Leech Charm (`90`)**: Leech Hunter mode only; Billy only (`status_msg_53`: `It's a Blue Leech Charm. / Rebecca can't take it.`); cannot be dropped or exchanged; up to 10 stack in one slot (`omake_0`).
* **Rebecca**:
  * **Mixing Set (`123`)**: occupies Rebecca's `personal_item` slot (`+0x34`); cannot be dropped or exchanged.
  * **Chemicals (`134`, `135`, `136`, `137`, `139`, `140`)**: stored inside Rebecca's Mixing Set (0 main inventory slots); cannot be carried by Billy (`blend_*`, `fa02_10_pc`). Mixing `128` Industrial Water + `139` Sulfuric Acid (`140`) and `140` + `129` Empty Battery (`95`) also requires Rebecca (`fa02_10_pc`).
  * **Green Leech Charm (`91`)**: Leech Hunter mode only; Rebecca only (`status_msg_54`: `It's a Green Leech Charm. / Billy can't take it.`); cannot be dropped or exchanged; up to 10 stack in one slot (`omake_0`).
  * **Herb mixing (`43`–`51`)**: only Rebecca can combine herbs (`fa02_10_pc` / `fa02_11_pc`); both characters can carry, drop, exchange, and use any herb or herbal mix.
* **Handguns (`3`, `4`, `17`, `19`)**: `3`/`17` are Billy's M92F and `4`/`19` are Rebecca's Samurai Edge, but neither is character-locked — either character can carry, reload, customize, and equip all four.

### Examine-transform key pairs

Several keys spawn with a generic name and change ID when examined in the inventory. Room `.bes2` scripts accept either ID:

| Ground ID | Ground name | Examined ID | Examined name | Verified `.bes2` checks |
|----------:|-------------|------------:|---------------|-------------------------|
| `65` | Train Key | `107` | Conductor's Key | `tr02.bes2` (`item_check`/`item_sub` `65` & `107`) |
| `103` | Train Key | `113` | Dining Car Key | `tr07.bes2` (`item_check`/`item_sub` `103` & `113`) |
| `68` | Facility Key | `108` | Fire Key | `sh01.bes2`, `sh0c.bes2` (`68` & `108`; `108` spawns directly in Leech Hunter) |
| `70` | Facility Key | `110` | Water Key | `sh15.bes2` (`70` & `110`) |
| `73` | Factory Key | `111` | Up Key | `bt04.bes2` (`item_sub` `73` & `111`) |
| `69` | Facility Key *(unused)* | `109` | Invalid Message *(unused)* | None |
| `74` | Factory Key *(unused)* | `112` | Down Key *(unused)* | None |

## Item ID table (`0`–`180`)

Columns:
* **Code**: `<prefix><offset:02x>` from `0x00CC7B40`/`0x00CC7B88`.
* **Name**: verbatim `message\message_item_name_eng` string (except internal slot-2 filler `180`).
* **Kind**: `weapon`, `ammo`, `health`, `ink`, `key`, `document`, or `other`.
* **Slots**: `1`, `2`, `Personal` (`+0x34`), `0` (Mixing Set / Maps / Files screen), or `—` (sentinel / unused / filler).
* **Max**: stack/ammo cap from `0x00CC6E40` (`0`–`55`), `10` for Leech Hunter charms (`90`, `91`), `1` for active non-stacking items.
* **Lifts**: `T` = Train food lift (`0x00CC6F20`), `L` = Lab item lift (`0x00CC7158`).

| ID | Hex | Code | Name | Kind | Slots | Max | Character | Lifts | Notes |
|---:|:---:|------|------|------|------:|----:|-----------|-------|-------|
| 0 | `0x00` | `we00` | Invalid Message | `other` | — | 0 | — | — | Weapon category sentinel (`WE-NULL` in `item_text_0`; JP `No Item`); `ch0b.bes2` invokes `item_get(0, 1)` |
| 1 | `0x01` | `we01` | Nothing | `other` | — | ∞ (`65535`) | — | — | Empty/unequipped sentinel (`Nothing`, JP `装備無し`) |
| 2 | `0x02` | `we02` | Knife | `weapon` | 1 | ∞ (`65535`) | — | L | Default melee knife (`max = 65535`) |
| 3 | `0x03` | `we03` | Handgun | `weapon` | 1 | 15 | — | T, L | Billy's standard army-issue handgun; either character can carry/equip; `+ 26 → 17` |
| 4 | `0x04` | `we04` | Handgun | `weapon` | 1 | 15 | — | T, L | Rebecca's S.T.A.R.S. handgun; either character can carry/equip; `+ 26 → 19` |
| 5 | `0x05` | `we05` | Hunting Gun | `weapon` | 2 | 2 | — | — | Two-slot weapon; C-rank Leech Hunter unlocks infinite ammo (`omake_3`) |
| 6 | `0x06` | `we06` | Shotgun | `weapon` | 2 | 7 | — | — | Two-slot pump-action shotgun |
| 7 | `0x07` | `we07` | Grenade Launcher | `weapon` | 2 | 255 | — | — | Two-slot; loaded with Grenades (`35`); switches ID on reload with `36`/`37` |
| 8 | `0x08` | `we08` | Grenade Launcher | `weapon` | 2 | 255 | — | — | Two-slot; loaded with Napalm Grenades (`37`); only `we08h` held model arc (no `b`/`s`) |
| 9 | `0x09` | `we09` | Grenade Launcher | `weapon` | 2 | 255 | — | — | Two-slot; loaded with Acid Grenades (`36`); only `we09h` held model arc (no `b`/`s`) |
| 10 | `0x0A` | `we0a` | Magnum | `weapon` | 1 | 8 | — | L | One-slot handgun magnum |
| 11 | `0x0B` | `we0b` | Sub-Machinegun | `weapon` | 2 | 300 | — | — | Two-slot; clear / Leech Hunter unlock; spawns in Leech Hunter (`loctbl0300`/`0301`) |
| 12 | `0x0C` | `we0c` | Invalid Message | `other` | — | 300 | — | — | Unused/cut SMG variant (`cap = 300`, reloads with `40`); no name/icon/model; listed as 2-slot in `RE_InventoryMod` |
| 13 | `0x0D` | `we0d` | Invalid Message | `other` | — | 1 | — | — | Unused weapon slot (`cap = 1`) |
| 14 | `0x0E` | `we0e` | Molotov Cocktail | `weapon` | 1 | 255 | — | L | Throwable (`max = 255`); crafted by combining `38` Empty Bottle + `39` Gas Tank |
| 15 | `0x0F` | `we0f` | Invalid Message | `other` | — | 1 | — | — | Unused weapon slot (`cap = 1`, `flags = 0x20`) |
| 16 | `0x10` | `we10` | Invalid Message | `other` | — | 15 | — | — | Unused custom handgun slot (`cap = 15`); target of cut recipe `3 + 27 → 16` (`0x00CC76A0`) |
| 17 | `0x11` | `we11` | Custom Handgun | `weapon` | 1 | 15 | — | L | Billy's Custom Handgun (`3 + 26`); either character can carry/equip; spawns in Leech Hunter (`loctbl0300..0304`) |
| 18 | `0x12` | `we12` | Invalid Message | `other` | — | 15 | — | — | Unused custom handgun slot (`cap = 15`); target of cut recipe `4 + 27 → 18` (`0x00CC76B8`) |
| 19 | `0x13` | `we13` | Custom Handgun | `weapon` | 1 | 15 | — | L | Rebecca's Custom Handgun (`4 + 26`); either character can carry/equip |
| 20 | `0x14` | `we14` | Invalid Message | `other` | — | 7 | — | — | Unused custom shotgun slot (`cap = 7`); target of cut recipe `6 + 28 → 20` (`0x00CC76C4`) |
| 21 | `0x15` | `we15` | Invalid Message | `other` | — | 8 | — | — | Unused custom magnum slot (`cap = 8`); target of cut recipe `10 + 29 → 21` (`0x00CC76D0`) |
| 22 | `0x16` | `we16` | Magnum Revolver | `weapon` | 1 | 5 | — | L | B-rank Leech Hunter unlock (`omake_2`); spawns in Train (`loctbl` room 5, flag `0xA0`) |
| 23 | `0x17` | `we17` | Rocket Launcher | `weapon` | 2 | 2 | — | — | Two-slot; S-rank clear unlock |
| 24 | `0x18` | `we18` | Invalid Message | `other` | — | ∞ (`65535`) | — | — | Unused weapon slot (`cap = 65535`); target of cut recipe `2 + 30 → 24` (`0x00CC7688`) |
| 25 | `0x19` | `cu00` | CU-NULL | `other` | — | 1 | — | — | Custom parts category sentinel (`CU-NULL`) |
| 26 | `0x1A` | `cu01` | Handgun Parts | `other` | 1 | 1 | — | L | Inside `119` Duralumin Case (`385`); combines with `3 → 17` or `4 → 19` |
| 27 | `0x1B` | `cu02` | Invalid Message | `other` | — | 1 | — | — | Unused custom parts slot; input to cut recipes `3 + 27 → 16`, `4 + 27 → 18` |
| 28 | `0x1C` | `cu03` | Invalid Message | `other` | — | 1 | — | — | Unused custom parts slot; input to cut recipe `6 + 28 → 20` |
| 29 | `0x1D` | `cu04` | Invalid Message | `other` | — | 1 | — | — | Unused custom parts slot; input to cut recipe `10 + 29 → 21` |
| 30 | `0x1E` | `cu05` | Invalid Message | `other` | — | 1 | — | — | Unused custom parts slot; input to cut recipe `2 + 30 → 24` |
| 31 | `0x1F` | `am00` | AM-NULL | `other` | — | 1 | — | T, L | Ammo category sentinel (`AM-NULL`); set in Train/Lab lift tables |
| 32 | `0x20` | `am01` | Handgun Ammo | `ammo` | 1 | 255 | — | T, L | 9x19mm Parabellum; reloads `3, 4, 17, 19` (and unused `16, 18`); max stack 255 |
| 33 | `0x21` | `am02` | Shotgun Ammo | `ammo` | 1 | 255 | — | T, L | 12 gauge shells; reloads `5, 6` (and unused `20`); max stack 255 |
| 34 | `0x22` | `am03` | Magnum Ammo | `ammo` | 1 | 255 | — | T, L | Magnum rounds; reloads `10, 22` (and unused `21`); max stack 255 |
| 35 | `0x23` | `am04` | Grenades | `ammo` | 1 | 255 | — | T, L | Explosive grenades; reloads/switches `7, 8, 9`; max stack 255 |
| 36 | `0x24` | `am05` | Acid Grenades | `ammo` | 1 | 255 | — | T, L | Sulfuric acid grenades; reloads/switches `7, 8, 9`; max stack 255 |
| 37 | `0x25` | `am06` | Napalm Grenades | `ammo` | 1 | 255 | — | T, L | Napalm grenades; reloads/switches `7, 8, 9`; max stack 255 |
| 38 | `0x26` | `am07` | Empty Bottle | `ammo` | 1 | 255 | — | T, L | Combines with `39` Gas Tank → `14` Molotov Cocktail; stackable (`max = 255`) |
| 39 | `0x27` | `am08` | Gas Tank | `ammo` | 1 | 255 | — | — | Combines with `38` Empty Bottle → `14` Molotov Cocktail; excluded from lifts |
| 40 | `0x28` | `am09` | Machinegun Ammo | `ammo` | 1 | 300 | — | T, L | Sub-machinegun magazine; reloads `11` (and unused `12`); max stack 300 |
| 41 | `0x29` | `am0a` | Invalid Message | `other` | — | 255 | — | L | Unused ammo slot (`cap = 255`); set in Lab lift table |
| 42 | `0x2A` | `re00` | RE-NULL | `other` | — | 1 | — | T, L | Recovery category sentinel (`RE-NULL`); set in Train/Lab lift tables |
| 43 | `0x2B` | `re01` | Green Herb | `health` | 1 | 1 | — | T, L | Restores health; Rebecca can combine (`43+43→46`, `43+44→49`, `43+45→48`, `43+46→47`, `43+49→50`) |
| 44 | `0x2C` | `re02` | Blue Herb | `health` | 1 | 1 | — | T, L | Cures poison; Rebecca can combine (`43+44→49`, `44+46→50`, `44+48→51`) |
| 45 | `0x2D` | `re03` | Red Herb | `health` | 1 | 1 | — | T, L | Enhances herb potency; cannot be used alone; Rebecca can combine (`43+45→48`, `45+49→51`) |
| 46 | `0x2E` | `re04` | Herbal Mix | `health` | 1 | 1 | — | T, L | Green + Green (`43 + 43`); Rebecca can add `43 → 47` or `44 → 50`; either character can use |
| 47 | `0x2F` | `re05` | Herbal Mix | `health` | 1 | 1 | — | T, L | Green + Green + Green (`43 + 46`); full heal; either character can use |
| 48 | `0x30` | `re06` | Herbal Mix | `health` | 1 | 1 | — | T, L | Green + Red (`43 + 45`); full heal; Rebecca can add `44 → 51`; either character can use |
| 49 | `0x31` | `re07` | Herbal Mix | `health` | 1 | 1 | — | T, L | Green + Blue (`43 + 44`); heals + cures poison; Rebecca can add `43 → 50` or `45 → 51` |
| 50 | `0x32` | `re08` | Herbal Mix | `health` | 1 | 1 | — | T, L | Green + Green + Blue (`43 + 49` or `44 + 46`); heals + cures poison |
| 51 | `0x33` | `re09` | Herbal Mix | `health` | 1 | 1 | — | T, L | Green + Red + Blue (`44 + 48` or `45 + 49`); full heal + cures poison |
| 52 | `0x34` | `re0a` | Invalid Message | `other` | — | 1 | — | — | Unused recovery slot; JP `プランター` (Planter) |
| 53 | `0x35` | `re0b` | First-Aid Spray | `health` | 1 | 1 | — | T, L | Full health restore |
| 54 | `0x36` | `sa00` | SA-NULL | `other` | — | 1 | — | — | Ink ribbon category sentinel (`SA-NULL`) |
| 55 | `0x37` | `sa01` | Ink Ribbon | `ink` | 1 | 255 | — | T, L | Typewriter save item; stackable (`max = 255`) |
| 56 | `0x38` | `ke00` | KEY-NULL | `other` | — | — | — | — | Key item category sentinel (`KEY-NULL`); icon `ke56_ID` is hardcoded at `0x00CE2108` for HD Suitcase |
| 57 | `0x39` | `ke01` | Gold Ring | `key` | 1 | 1 | — | T | Combines with `59` Briefcase → `60` or `61` Briefcase → `62` |
| 58 | `0x3A` | `ke02` | Silver Ring | `key` | 1 | 1 | — | T | Inside `122` Jewelry Box; combines with `59` Briefcase → `61` or `60` Briefcase → `62` |
| 59 | `0x3B` | `ke03` | Briefcase | `key` | 1 | 1 | — | — | Locked Briefcase (neither ring inserted); `+ 57 → 60`, `+ 58 → 61` |
| 60 | `0x3C` | `ke04` | Briefcase | `key` | 1 | 1 | — | — | Briefcase with `57` Gold Ring inserted; `+ 58 → 62` |
| 61 | `0x3D` | `ke05` | Briefcase | `key` | 1 | 1 | — | — | Briefcase with `58` Silver Ring inserted; `+ 57 → 62` |
| 62 | `0x3E` | `ke06` | Briefcase | `key` | 1 | 1 | — | — | Unlocked Briefcase (`item_text_144` open prompt); contains `75` Blue Keycard |
| 63 | `0x3F` | `ke07` | Lighter Fluid | `key` | 1 | 1 | — | — | Combines with `105` Lighter → `106` Lighter (`0x00CC7788`) |
| 64 | `0x40` | `ke08` | Invalid Message | `other` | — | — | — | T, L | Unused/cut key (`First-Class Cabin Key`); no icon/model; `tr0c.bes2` still runs `key_check(64)`/`item_sub(64)` |
| 65 | `0x41` | `ke09` | Train Key | `key` | 1 | 1 | — | T, L | Ground pickup name `Train Key` in `tr`; examine reveals `107` Conductor's Key (`tr02.bes2` accepts `65` or `107`) |
| 66 | `0x42` | `ke0a` | Breeding Rm. Key | `key` | 1 | 1 | — | L | Unlocks Breeding Room (`ch04.bes2`) |
| 67 | `0x43` | `ke0b` | Elevator Key | `key` | 1 | 1 | — | L | Starts elevator (`0x00CC7158` Lab lift allowed) |
| 68 | `0x44` | `ke0c` | Facility Key | `key` | 1 | 1 | — | L | Ground pickup name `Facility Key` in `sh`; examine reveals `108` Fire Key (`sh01`/`sh0c.bes2` accept `68` or `108`) |
| 69 | `0x45` | `ke0d` | Facility Key | `other` | — | — | — | — | Unused `Facility Key` variant (`flags = 0x01`, no icon/model) |
| 70 | `0x46` | `ke0e` | Facility Key | `key` | 1 | 1 | — | L | Ground pickup name `Facility Key` in `dm`; examine reveals `110` Water Key (`sh15.bes2` accepts `70` or `110`) |
| 71 | `0x47` | `ke0f` | Bl. Leech Charm | `key` | 1 | 1 | — | L | Main Story: `117` Leech Capsule + `137` Stripping Agent → `71`; checked/removed in `ch04.bes2` / `ch08.bes2` |
| 72 | `0x48` | `ke10` | Gr. Leech Charm | `key` | 1 | 1 | — | L | Main Story: referenced in `ch04.bes2` / `ch08.bes2` and `loctbl` (room 106) |
| 73 | `0x49` | `ke11` | Factory Key | `key` | 1 | 1 | — | L | Ground pickup name `Factory Key` in `bt`; examine reveals `111` Up Key (`bt04.bes2` removes `73`) |
| 74 | `0x4A` | `ke12` | Factory Key | `other` | — | — | — | L | Unused `Factory Key` variant (paired with cut `112` Down Key; no icon/model; Lab lift allowed) |
| 75 | `0x4B` | `ke13` | Blue Keycard | `key` | 1 | 1 | — | T, L | Inside unlocked `62` Briefcase; unlocks lead car electronic door (`tr02.bes2`) |
| 76 | `0x4C` | `ke14` | Keycard | `key` | 1 | 1 | — | L | Unlocks Umbrella Lab / Treatment Plant doors (`pl15.bes2`) |
| 77 | `0x4D` | `ke15` | Magnetic Card | `key` | 1 | 1 | — | T | Bypasses train brake security lock (`tr0a.bes2`) |
| 78 | `0x4E` | `ke16` | Locker Key | `key` | 1 | 1 | — | L | Unlocks locker (`dm0a.bes2`) |
| 79 | `0x4F` | `ke17` | Unity Tablet | `key` | 1 | 1 | — | — | Observatory / Chapel puzzle tablet (`Unity`) |
| 80 | `0x50` | `ke18` | Obedience Tablet | `key` | 1 | 1 | — | — | Observatory / Chapel puzzle tablet (`Obedience`) |
| 81 | `0x51` | `ke19` | Discipline Tablet | `key` | 1 | 1 | — | — | Observatory / Chapel puzzle tablet (`Discipline`) |
| 82 | `0x52` | `ke1a` | Panel Opener | `key` | 1 | 1 | — | — | Opens train floor access panels (`tr08.bes2`) |
| 83 | `0x53` | `ke1b` | Vise Handle | `key` | 1 | 1 | — | — | Operates vise holding a tablet (`sh19.bes2`) |
| 84 | `0x54` | `ke1c` | Invalid Message | `other` | — | — | — | — | Unused key slot (`flags = 0x21`, no icon/model) |
| 85 | `0x55` | `ke1d` | Invalid Message | `other` | — | — | — | — | Unused key slot (`flags = 0x11`, no icon/model) |
| 86 | `0x56` | `ke1e` | Crank Handle | `key` | 1 | 1 | — | — | Operates lift winch control (`sh0e.bes2`) |
| 87 | `0x57` | `ke1f` | Handle | `key` | 1 | 1 | — | — | Door/valve handle (`pl04.bes2`, `item_text_87`) |
| 88 | `0x58` | `ke20` | Book of Good | `key` | 1 | 1 | — | — | Examine to open (`item_text_145`) and obtain `130` Angel Wings; removed in `sh00.bes2` |
| 89 | `0x59` | `ke21` | Book of Evil | `key` | 1 | 1 | — | — | Examine to open (`item_text_146`) and obtain `131` Black Wing; removed in `sh00.bes2` |
| 90 | `0x5A` | `ke22` | Bl. Leech Charm | `other` | 1 | 10 | Billy | — | Leech Hunter only (`loctbl0300..0304`); Billy only (`status_msg_53`); cannot drop/exchange; max 10/slot |
| 91 | `0x5B` | `ke23` | Gr. Leech Charm | `other` | 1 | 10 | Rebecca | — | Leech Hunter only (`loctbl0300..0304`); Rebecca only (`status_msg_54`); cannot drop/exchange; max 10/slot |
| 92 | `0x5C` | `ke24` | Input Reg. Coil | `key` | 1 | 1 | — | L | Cable car power coil (`ch05.bes2`) |
| 93 | `0x5D` | `ke25` | Output Reg. Coil | `key` | 1 | 1 | — | L | Cable car power coil (`ch05.bes2`) |
| 94 | `0x5E` | `ke26` | Battery | `key` | 1 | 1 | — | — | Powers lifts / forklift (`sh09.bes2`, `sh1a.bes2`, `pl0c.bes2`) |
| 95 | `0x5F` | `ke27` | Hi-Power Battery | `key` | 1 | 1 | — | — | `129` Empty Battery + `140` Battery Fluid → `95` Hi-Power Battery |
| 96 | `0x60` | `ke28` | Sterilizing Agent | `key` | 1 | 1 | — | — | Sterilizes contaminated chamber (`ch06.bes2`) |
| 97 | `0x61` | `ke29` | Motherboard | `key` | 1 | 1 | — | L | Inserted into gondola control panel (`pl0b.bes2`) |
| 98 | `0x62` | `ke2a` | Invalid Message | `other` | — | — | — | — | Unused key slot (`flags = 0x00`, no icon/model) |
| 99 | `0x63` | `ke2b` | Microfilm A | `key` | 1 | 1 | — | — | Projector slide A (`sh03.bes2`) |
| 100 | `0x64` | `ke2c` | Microfilm B | `key` | 1 | 1 | — | — | Projector slide B (`sh03.bes2`) |
| 101 | `0x65` | `ke2d` | Invalid Message | `other` | — | — | — | — | Unused key slot (`flags = 0x01`, no icon/model) |
| 102 | `0x66` | `ke2e` | Shaft Key | `key` | 1 | 1 | — | L | Gold Shaft Key (`L`); used with `127` in `pl17.bes2` |
| 103 | `0x67` | `ke2f` | Train Key | `key` | 1 | 1 | — | T, L | Ground pickup name `Train Key` in `tr`; examine reveals `113` Dining Car Key (`tr07.bes2` accepts `103` or `113`) |
| 104 | `0x68` | `ke30` | Hookshot | `key` | 2 | 1 | — | — | Two-slot grappling device (`0x00CE20C8`); unique flag `0x40` (`0x00CC7870`) |
| 105 | `0x69` | `ke31` | Lighter | `key` | Personal | 1 | Billy | — | Billy's empty personal item; Wesker uses same slot in Wesker Mode; `+ 63 → 106` |
| 106 | `0x6A` | `ke32` | Lighter | `key` | Personal | 1 | Billy | — | Billy's fueled personal item (`63 + 105`); cannot be placed in lifts or transferred to Rebecca |
| 107 | `0x6B` | `ke33` | Conductor's Key | `key` | 1 | 1 | — | T, L | Examined form of `65` Train Key (`Conductor Room`); `tr02.bes2` accepts `65` or `107` |
| 108 | `0x6C` | `ke34` | Fire Key | `key` | 1 | 1 | — | L | Examined form of `68` Facility Key (`Fire`); also spawns directly in Leech Hunter (`loctbl0300..0304`) |
| 109 | `0x6D` | `ke35` | Invalid Message | `other` | — | — | — | — | Unused examined form of `69` Facility Key (`flags = 0x01`, no icon/model) |
| 110 | `0x6E` | `ke36` | Water Key | `key` | 1 | 1 | — | L | Examined form of `70` Facility Key (`Water`); `sh15.bes2` accepts `70` or `110` |
| 111 | `0x6F` | `ke37` | Up Key | `key` | 1 | 1 | — | L | Examined form of `73` Factory Key (`U`); `bt04.bes2` removes `73` or `111` |
| 112 | `0x70` | `ke38` | Down Key | `other` | — | — | — | L | Unused `Down Key` (`D`, paired with `74` Factory Key); no icon or model arc; Lab lift allowed |
| 113 | `0x71` | `ke39` | Dining Car Key | `key` | 1 | 1 | — | T, L | Examined form of `103` Train Key (`Dining Car`); `tr07.bes2` accepts `103` or `113` |
| 114 | `0x72` | `ke3a` | Invalid Message | `other` | — | — | — | T, L | Unused key slot; JP `小さなカギ` (Small Key); set in Train/Lab lift tables |
| 115 | `0x73` | `ke3b` | Invalid Message | `other` | — | — | — | L | Unused key slot (`flags = 0x30`, no icon/model); set in Lab lift table |
| 116 | `0x74` | `ke3c` | Invalid Message | `other` | — | — | — | — | Unused key slot (`flags = 0x00`, no icon/model) |
| 117 | `0x75` | `ke3d` | Leech Capsule | `key` | 1 | 1 | — | L | `117 + 137` Stripping Agent → `71` Bl. Leech Charm |
| 118 | `0x76` | `ke3e` | Dial | `key` | 1 | 1 | — | L | Dial (`ch04.bes2`) |
| 119 | `0x77` | `ke3f` | Duralumin Case | `key` | 1 | 1 | — | — | Examine to unlock with code `385` (`item_text_119`); contains `26` Handgun Parts |
| 120 | `0x78` | `ke40` | Statue of Evil | `key` | 1 | 1 | — | — | Complete `131` Black Wing + `133` Black Statue → `120`; placed on scale (`sh00.bes2`) |
| 121 | `0x79` | `ke41` | Statue of Good | `key` | 1 | 1 | — | — | Complete `130` Angel Wings + `132` White Statue → `121`; placed on scale (`sh00.bes2`) |
| 122 | `0x7A` | `ke42` | Jewelry Box | `key` | 1 | 1 | — | T | Examine to open (`item_text_147`); contains `58` Silver Ring |
| 123 | `0x7B` | `ke43` | Mixing Set | `key` | Personal | 1 | Rebecca | — | Rebecca's personal item (`+0x34`); stores one chemical (`134..137, 139, 140`) without using bag slots |
| 124 | `0x7C` | `ke44` | MO Disk | `key` | 1 | 1 | — | — | System disk (`sh0b.bes2`) |
| 125 | `0x7D` | `ke45` | Ice Pick | `key` | 1 | 1 | — | T | Train ice pick; allowed in Train lift |
| 126 | `0x7E` | `ke46` | Iron Needle | `key` | 1 | 1 | — | — | Clock minute hand (`sh0e.bes2`) |
| 127 | `0x7F` | `ke47` | Shaft Key | `key` | 1 | 1 | — | L | Silver Shaft Key (`R`); used with `102` in `pl17.bes2` |
| 128 | `0x80` | `ke48` | Industrial Water | `key` | 1 | 1 | — | L | Combines with `139` Sulfuric Acid (Rebecca) → `140` Battery Fluid |
| 129 | `0x81` | `ke49` | Empty Battery | `key` | 1 | 1 | — | — | Combines with `140` Battery Fluid → `95` Hi-Power Battery |
| 130 | `0x82` | `ke4a` | Angel Wings | `key` | 1 | 1 | — | — | Obtained by opening `88` Book of Good; `+ 132 → 121` |
| 131 | `0x83` | `ke4b` | Black Wing | `key` | 1 | 1 | — | — | Obtained by opening `89` Book of Evil; `+ 133 → 120` |
| 132 | `0x84` | `ke4c` | White Statue | `key` | 1 | 1 | — | — | Combines with `130` Angel Wings → `121` Statue of Good; removed in `sh00.bes2` |
| 133 | `0x85` | `ke4d` | Black Statue | `key` | 1 | 1 | — | — | Combines with `131` Black Wing → `120` Statue of Evil; removed in `sh00.bes2` |
| 134 | `0x86` | `ke4e` | Red Chemical | `key` | 0 | 1 | Rebecca | — | Stored in Rebecca's `123` Mixing Set; `+ 135 → 139`, `+ 136 → 137` |
| 135 | `0x87` | `ke4f` | Blue Chemical | `key` | 0 | 1 | Rebecca | — | Stored in Rebecca's `123` Mixing Set; `+ 134 → 139`, `+ 136 → 137` |
| 136 | `0x88` | `ke50` | Green Chemical | `key` | 0 | 1 | Rebecca | — | Stored in Rebecca's `123` Mixing Set; `+ 134 → 137`, `+ 135 → 137` |
| 137 | `0x89` | `ke51` | Stripping Agent | `key` | 0 | 1 | Rebecca | — | Mixed (`134/135 + 136`); `+ 117` Leech Capsule → `71` Bl. Leech Charm |
| 138 | `0x8A` | `ke52` | Invalid Message | `other` | — | — | — | — | Unused chemical slot; JP `紫の剥離剤` (Purple Stripping Agent); no icon/model |
| 139 | `0x8B` | `ke53` | Sulfuric Acid | `key` | 0 | 1 | Rebecca | — | Mixed (`134 + 135`); `+ 128` Industrial Water → `140` Battery Fluid |
| 140 | `0x8C` | `ke54` | Battery Fluid | `key` | 0 | 1 | Rebecca | — | Mixed (`128 + 139`); `+ 129` Empty Battery → `95` Hi-Power Battery |
| 141 | `0x8D` | `ke55` | Closet Key | `other` | 1 | 1 | — | T, L | Legacy GameCube clear-reward key (`Used to open the train closet.`); no icon in `item_tex.arc` or `.bes2` refs; superseded by HD Suitcase (`180`) |
| 142 | `0x8E` | `mp00` | MA-NULL | `other` | — | — | — | — | Map category sentinel (`MA-NULL`) |
| 143 | `0x8F` | `mp01` | Train Map | `other` | 0 | — | — | — | Stored on Map screen (`ui\12_item\tex\mpitem01_ID`); `item_text_143` has leftover examine prompt |
| 144 | `0x90` | `mp02` | Training Facility Map | `other` | 0 | — | — | — | Stored on Map screen (`ui\12_item\tex\mpitem02_ID`); `item_text_144` has leftover Briefcase prompt |
| 145 | `0x91` | `mp03` | Training Facility Basement Map | `other` | 0 | — | — | — | Stored on Map screen (`ui\12_item\tex\mpitem03_ID`); `item_text_145` has leftover Book prompt |
| 146 | `0x92` | `mp04` | Lab Map | `other` | 0 | — | — | — | Stored on Map screen (`ui\12_item\tex\mpitem04_ID`); `item_text_146` has leftover Book prompt |
| 147 | `0x93` | `mp05` | Treatment Plant Map | `other` | 0 | — | — | — | Stored on Map screen (`ui\12_item\tex\mpitem05_ID`); `item_text_147` has leftover Jewelry Box prompt |
| 148 | `0x94` | `mp06` | Factory Map | `other` | 0 | — | — | — | Stored on Map screen (`ui\12_item\tex\mpitem06_ID`); `item_text_148` has leftover GL text |
| 149 | `0x95` | `fa00` | FA-NULL | `other` | — | — | — | — | File/document category sentinel (`FA-NULL`); also terminates `0x00CE2138` display-order array |
| 150 | `0x96` | `fa01` | Player's Manual 1 | `document` | 0 | — | — | — | Stored on Files screen (menu order #1) |
| 151 | `0x97` | `fa02` | Player's Manual 2 | `document` | 0 | — | — | — | Stored on Files screen (menu order #2) |
| 152 | `0x98` | `fa03` | Court Order for Transportation | `document` | 0 | — | — | — | Stored on Files screen (menu order #3) |
| 153 | `0x99` | `fa04` | Investigation Orders | `document` | 0 | — | — | — | Stored on Files screen (menu order #5) |
| 154 | `0x9A` | `fa05` | Notice to Supervisors | `document` | 0 | — | — | — | Stored on Files screen (menu order #6) |
| 155 | `0x9B` | `fa06` | Passenger's Diary | `document` | 0 | — | — | — | Stored on Files screen (menu order #7) |
| 156 | `0x9C` | `fa07` | Brake Operation Manual | `document` | 0 | — | — | — | Stored on Files screen (menu order #8) |
| 157 | `0x9D` | `fa08` | Note from Conductor | `document` | 0 | — | — | — | Stored on Files screen (menu order #9) |
| 158 | `0x9E` | `fa09` | Regulations for Trainees | `document` | 0 | — | — | — | Stored on Files screen (menu order #10) |
| 159 | `0x9F` | `fa0a` | Notice to All Staff | `document` | 0 | — | — | — | Stored on Files screen (menu order #11) |
| 160 | `0xA0` | `fa0b` | Marcus' Diary 1 | `document` | 0 | — | — | — | Stored on Files screen (menu order #12) |
| 161 | `0xA1` | `fa0c` | Assistant Director's Diary | `document` | 0 | — | — | — | Stored on Files screen (menu order #13) |
| 162 | `0xA2` | `fa0d` | About the Power Regulator | `document` | 0 | — | — | — | Stored on Files screen (menu order #14) |
| 163 | `0xA3` | `fa0e` | A Verse of Poetry | `document` | 0 | — | — | — | Stored on Files screen (menu order #15) |
| 164 | `0xA4` | `fa0f` | Management Trainee's Diary | `document` | 0 | — | — | — | Stored on Files screen (menu order #16) |
| 165 | `0xA5` | `fa10` | Invalid Message | `other` | — | — | — | — | Unused file slot (`fa10`); JP `Ａ・Ｗ`; no `fa10s` arc; skipped by `0x00CE2138` |
| 166 | `0xA6` | `fa11` | Correctional Institute Inmates List | `document` | 0 | — | — | — | Stored on Files screen (menu order #18) |
| 167 | `0xA7` | `fa12` | First Investigation Unit Notes | `document` | 0 | — | — | — | Stored on Files screen (menu order #19) |
| 168 | `0xA8` | `fa13` | Marcus' Diary 2 | `document` | 0 | — | — | — | Stored on Files screen (menu order #20) |
| 169 | `0xA9` | `fa14` | Old Photograph | `document` | 0 | — | — | — | Stored on Files screen (menu order #21) |
| 170 | `0xAA` | `fa15` | Investigator's Report | `document` | 0 | — | — | — | Stored on Files screen (menu order #22) |
| 171 | `0xAB` | `fa16` | Leech Growth Records | `document` | 0 | — | — | — | Stored on Files screen (menu order #23) |
| 172 | `0xAC` | `fa17` | Laboratory Manager's Diary | `document` | 0 | — | — | — | Stored on Files screen (menu order #24) |
| 173 | `0xAD` | `fa18` | B.O.W. Report | `document` | 0 | — | — | — | Stored on Files screen (menu order #25) |
| 174 | `0xAE` | `fa19` | Microfilm Image | `document` | 0 | — | — | — | Stored on Files screen (menu order #17) |
| 175 | `0xAF` | `fa1a` | Investigator's Report 2 | `document` | 0 | — | — | — | Stored on Files screen (menu order #27) |
| 176 | `0xB0` | `fa1b` | Treatment Plant Manager's Diary | `document` | 0 | — | — | — | Stored on Files screen (menu order #28) |
| 177 | `0xB1` | `fa1c` | Gate Operation Manual | `document` | 0 | — | — | — | Stored on Files screen (menu order #29) |
| 178 | `0xB2` | `fa1d` | About Battery Fluid | `document` | 0 | — | — | — | Stored on Files screen (menu order #26) |
| 179 | `0xB3` | `fa1e` | Hookshot Operator's Manual | `document` | 0 | — | — | — | Stored on Files screen (menu order #4) |
| 180 | `0xB4` | `—` | (second slot filler) | `other` | — | — | — | — | Internal 2nd-slot filler (`0xB4`, `count = 0`) placed at odd slot `i + 1` after a 2-slot item. Note: `item_name_180` in `msg_eng` holds `Suitcase` (HD Remaster costume switcher, icon `ke56_ID` at `0x00CE2108`). |

## Executable item tables (`re0hd.exe`) and `rItemAngle`

All addresses are `.rdata` virtual addresses in the **Jan 28 2025** build (`imageBase = 0x400000`, `.rdata` at `0x00CB1000`, raw file offset `0x008AFE00`).

| VA | Type / layout | Count | Role |
|----|---------------|------:|------|
| `0x00CC6E40` | `u32[56]` | 56 | Max ammo / stack capacity for IDs `0`–`55` (`0xFFFF` = unlimited) |
| `0x00CC6F20` | `u32[142]` | 142 | Train food lift (dumbwaiter) allowed boolean (`36` enabled) |
| `0x00CC7158` | `u32[142]` | 142 | Lab item lift allowed boolean (`62` enabled) |
| `0x00CC7390` | `f32[142]` | 142 | Per-item float parameter for IDs `0`–`141` |
| `0x00CC75C8` | `u32[43]` | 43 | Ammo counter color index (`0`–`4`) for IDs `0`–`42` |
| `0x00CC7674` | `u32[4]` | 4 | Ammo counter color palette (`0xBC5050FF`, `0x87BC7AFF`, `0x89BEC5FF`, `0xBCBC5CFF`) |
| `0x00CC7688` | `ItemCombineRecipe[7]` | 7 | Weapon customization recipes (2 active + 5 cut pairs; `{0,0,0}` terminated at `0x00CC76DC`) |
| `0x00CC76E8` | `ItemCombineRecipe[8]` | 8 | Herb mix recipes (`{0,0,0}` terminated at `0x00CC7748`) |
| `0x00CC7758` | `ItemCombineRecipe[22]` | 22 | Key item & chemical combination recipes (`{0,0,0}` terminated at `0x00CC7860`) |
| `0x00CC7870` | `u32[180]` | 180 | Item property / drop flags for IDs `0`–`179` (`104` = `0x40`, `90` = `0x04`, `91` = `0x05`) |
| `0x00CC7B40` | `const char*[9]` | 9 | Category prefixes (`"we"`, `"cu"`, `"am"`, `"re"`, `"sa"`, `"ke"`, `"mp"`, `"fa"`, `"--"`) |
| `0x00CC7B88` | `i32[8]` | 8 | Category cutoff IDs (`25, 31, 42, 54, 56, 142, 149, -1`) |
| `0x00CE20AC` | `const char[]` | — | Icon path format `"ui\\12_item\\tex\\%2s%02x_ID"` |
| `0x00CE20C8` | `u32[8]` | 8 | Two-slot item IDs (`104, 5, 6, 7, 8, 9, 11, 23`) |
| `0x00CE20E8` | `const char[]` | — | Map icon path format `"ui\\12_item\\tex\\mpitem%02x_ID"` |
| `0x00CE2108` | `const char[]` | — | HD Suitcase icon path `"ui\\12_item\\tex\\ke56_ID"` |
| `0x00CE2138` | `u32[30]` | 30 | File menu display order (`29` document IDs, skipping `165`, sentinel `149`) |
| `0x00CE2508` | `WeaponReloadEntry[23]` | 23 | Weapon + ammo reload compatibility (`{0,0,0}` terminated at `0x00CE261C`) |
| `0x00CE266C` | `u32[12]` | 12 | `saDivideTable`: `[1, 15, 7, 8, 6, 6, 6, 1, 7, 300, 5, 3]` |

Binary structs (`re0hd.exe` tables and `nativePC/arc/game_systems/ingame.arc` → `item\itemAngleData`):

```c
struct ItemCombineRecipe { // 0x0C bytes (0x00CC7688, 0x00CC76E8, 0x00CC7758)
    u32 itemA;             // +0x00
    u32 itemB;             // +0x04
    u32 result;            // +0x08
};

struct WeaponReloadEntry { // 0x0C bytes (0x00CE2508)
    u32 weaponId;          // +0x00
    u32 ammoId;            // +0x04
    u32 swapsType;         // +0x08  1 when reloading Grenade Launcher changes weapon ID (7/8/9)
};

struct rItemAngle {        // 0x668 (1640) bytes: item\itemAngleData (typeHash 0x5E640ACC, .itm)
    char  magic[4];        // +0x00  "itm\0"
    u32   version;         // +0x04  1
    float angles[136][3];  // +0x08  Euler rotation (x, y, z radians) per index 0..135
};
```

### Active combination recipes

Extracted from `0x00CC7688`, `0x00CC76E8`, and `0x00CC7758` (excluding unused/cut weapon custom rows `2+30→24`, `3+27→16`, `4+27→18`, `6+28→20`, `10+29→21`; `38 + 39 → 14` Molotov Cocktail is handled alongside `am` combine logic):

* **Weapon custom**: `3 + 26 → 17` (Billy Custom Handgun), `4 + 26 → 19` (Rebecca Custom Handgun).
* **Herbs (Rebecca)**: `43+43→46`, `43+44→49`, `43+45→48`, `43+46→47`, `43+49→50`, `44+46→50`, `44+48→51`, `45+49→51`.
* **Keys**: `57+59→60`, `57+61→62`, `58+59→61`, `58+60→62`, `63+105→106`, `117+137→71`, `130+132→121`, `131+133→120`, `129+140→95`.
* **Chemicals (Rebecca)**: `128+139→140`, `134+135→139`, `134+136→137`, `134+137→136`, `134+139→135`, `135+136→137`, `135+137→139`, `135+139→134`, `136+137→134`, plus identity mixes (`134+134→134`, `135+135→135`, `136+136→136`, `136+139→136`).

## Cross-check against third-party references

* **`RE_InventoryMod`** (`crates/re0inv/src/game/inventory.rs`, `docs/game-internals.md`): `Bag` layout (`0x40` bytes, `items[6]` at `+0x04`, `personal_item` at `+0x34`, `equipped_index` at `+0x3C`) and slot-2 filler `180` match `re0hd.exe` exactly. Its `TWO_SLOT_ITEMS` array includes unused ID `12` alongside the 8 active two-slot IDs (`5, 6, 7, 8, 9, 11, 23, 104`) in `0x00CE20C8`.
* **`SRTPluginProviderRE0`** (`Structs/GameStructs/GameInventoryEntry.cs`): `ItemDatabase.Is2Slots` (`5, 6, 7, 8, 9, 11, 23, 104`) matches `0x00CE20C8`. `ItemDatabase.ItemNames` omits ID `1` (`Nothing`) and documents `155`–`179`, lists `52` as `"Herbal Mix"` (`Invalid Message` / JP `プランター`), labels `180` solely as `"2nd Slot of Previous Item"`, and contains minor typos (`"Elavator Key"`, `"Vice Handle"`, `"Tratment Plant Map"`).
* **`RE0-Autosplitter`** (`re0hd.asl`): all key-item and weapon IDs align with the game data; `65`, `103`, `68`, `70`, and `73` are labeled by their post-examine names (`Conductor's Key`, `Dining Car Key`, `Fire Key`, `Water Key`, `Up Key`) rather than their pickup `message_item_name_eng` strings (`Train Key`, `Facility Key`, `Factory Key`).
