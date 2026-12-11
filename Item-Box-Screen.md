Research for an RE1HD-style item box screen in RE0 ([#133](https://github.com/biorand/re0/issues/133)). Work in progress.

## GUI files

Both games keep their menu layouts in MT Framework `.gui` files (type hash `22948394`, magic `GUI\0`). The header layout is the same in both games. The version differs:

| Game | Version (`+0x04`) | Example |
|---|---|---|
| RE1HD | `0x00021F13` | `id\e_rom\common\gui\sub\other_box` |
| RE0 (Jan 28 2025 build) | `0x00022013` | `ui\20_sub\sub` |

`+0x08` is the file size. From `+0x18` the header holds counts (instances, animations, sequences, …) at the same offsets in both versions. No parser exists yet in biohazard-utils.

### RE1HD (`bhd.exe`)

The sub screen is split across several archives under `nativePC\arc\id\e_rom\subscr\`:

| Archive | GUI | Content |
|---|---|---|
| `subscr.arc` | `id\e_rom\common\gui\sub\sub_item` (12544) | inventory |
| `subscr.arc` | `id\e_rom\common\gui\sub\sub_text` (4080) | item name and description |
| `subscr.arc` | `id\e_rom\common\gui\sub\sub_keyguide` (9520) | button guide |
| `map.arc` | `id\e_rom\common\gui\sub\other_box` (27248) | the item box list |
| `map.arc` | `id\e_rom\common\gui\sub\sub_map_text` (4512) | map text |
| `file.arc` | `id\e_rom\common\gui\sub\sub_file` (10272) | files |

`other_box` names (instances, animations, sequences):

* Rows: `txt_item_name01`–`08`, `icon_item01`–`08`, `txt_item_num01`–`08`. The list shows 8 rows.
* Frame: `a_panel` (`i_panel01`–`04`), `a_cursor_l`, `a_cursor_r`, `a_black`, `bg_shadow`, `txt_page`.
* Sequences: `START`, `LOOP`, `LEFT_ROLL`, `RIGHT_ROLL` (the page turns left and right), plus the variable `v_box`.
* Textures: `id\e_rom\common\tex\jpn\sub\map\map_00_ID_HQ` and `icon01`–`icon32` from `dummy_00_ID` (item icons are set at run time).

### RE0

The whole sub menu is one file, `ui\20_sub\sub` (168160 bytes) in `nativePC\arc\ui\sub_menu_<lang>.arc`. Its textures are `ui\20_sub\tex\sub_bg00_ID`, `sub_parts00_ID`, `sub_tab00_360_ID`/`_win_ID`, `sub_text00_<lang>_ID`, `sub_text01_<lang>_ID`, `ui\00_font\number00_ID` and `ui\23_message\tex\me_arrow01_ID`.

The item windows are two mirrored inventories, `L` (the player) and `R` (the partner):

* `i_item_window_L`/`R`, with `i_item_b_L01`–`04` (big, two-slot items), `i_item_s_L01`–`07` (small items) and `iNum_item_L01`–`08`.
* `iF_item_cursor_R01`/`02` and `iF_item_cursor_L02`: the cursors.
* `iS_menu_b_*` (`trade`, `equip`, `change01`/`02`, `empty01`–`03`) and `iS_menu_s_*`: the item command menus.
* Sequences: `DEFAULT`, `CHANGE1`–`4`, `FADE_IN`, `FADE_OUT`, `SELECT`, `DISABLE`, and the variable `vS_SWITCH`.

The `Typewriter` item box ([[Item Box]]) shows the box in the `R` window, in place of the partner's inventory.

## Next

* Write a `.gui` reader and compare the two versions field by field. If RE0 can load `other_box` (with its version patched), the box list can be shipped as is. Otherwise, rebuild it from RE0's `item_window_R` parts.
* Find how RE0 loads `ui\20_sub\sub` and drives its sequences (the `vS_SWITCH` variable, item icons and numbers), to add a box list beside the `L` window.
