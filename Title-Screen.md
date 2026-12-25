# Title Screen

How the title plays its movies, and the loader's **Skip intro video** and **Disable demos** settings (Options → Enhanced, see [Options Menu#enhanced-settings-the-loader](Options-Menu.md#enhanced-settings-the-loader)). All addresses are for the **Jan 28 2025** `re0hd.exe` (image base `0x400000`). Static analysis of the exe unpacked with Steamless 3.1.0.5 (capstone), then checked in game (below).

## The title's states

The title object: vtable `0xCE2A08`, update `0x5EBAD0` (slot `0xCE2A28`). The update runs the GUI unit's `0x5EFB50`, then, while `+0x254` is set, switches on the state `+0x27C` (0..0x3A) through the jump table `0x5EBD18`. Each entry is a small stub (`mov ecx, esi; pop esi; jmp <state>`).

The constructor (`0x5EA530`) starts in **state 4**. Coming back from a game it starts in 6 instead (`0xDCC130` = 1, set by the save screen's "to the title", [Executable](Executable.md)) or 0x1F (`0xDCC131` = 1).

| State | Function | What it does |
|---|---|---|
| 0 | `0x5EA9E0` | Plays movie `0x2E` (`mclb`) → 1 |
| 1 | `0x5EC080` | Waits for it. Skipped by a key → the title; ended → 2 |
| 2 | `0x5EAE70` | Plays movie `0x2D` (`playdemo`) → 3 |
| 3 | `0x5EC680` | Waits for it. Skipped → the title; ended → 4 |
| 4 | `0x5EB280` | Waits for the fade (`sFade *0xDCBEA4`, `+0x20` → `+0x280` == 1), then plays movie `0x2C` (`mt10`) → 5 |
| 5 | `0x5ECDE0` | Waits for it (ended or skipped) → the title |
| 6 | `0x5EB3A0` | The title appears. When its sequence is done: sets the idle timer to 15 s (`+0x290`, `+0x294` = 15.0, flags `+0x29C` = 1) → 7 |
| 7 | `0x5ECEC0` | "Press any key" (Start Game / Quit on PC). Checks the idle timer first, see below |

"The title" is `0x5EDA00` (`__thiscall(title)`): a 0.5 s fade in (`0x5AA2C0`) when the fade is on, the title's GUI on (`+0x0C |= 0x800`, vtable `+0x68(1)`), its sequences, then state 6.

So at boot only state 4 runs before the title: **`mt10` is the intro movie** (`movie\pc\mt10_us.wmv` with `sound\movie\eng\SyukyakuDemo.sngw`). States 0–3 only run in the attract.

### Movies

The title plays them through `sEventMovie` (`*0xDCBEB0`, source `prog\game\movie\sEventMovie.cpp`): `0x5FC820(id)` plays (`ret 4`), `0x5FC740` is true once it ended (`+0x24` → `+0x11`), `0x5FC6A0` is true when a key skipped it (`+0x24` → `+0x36`). Ids map to names through the table at `0xD99540` (8-byte entries `{i32 id, char* name}`, ends with id −1; lookup `0x59CD80`); `0x5FB510` builds the file name from it (`movie\pc\<name>.wmv` in the log), and for `0x2C` adds the region `_jp` / `_us` / `_eu` from `0x544C20` (on `*0xDCC06C`: 1 jp, 3 or 0 us, else eu).

| Id | Name | Used by |
|---|---|---|
| `0x00`–`0x2B` | `md13`, `mt00`…`mp15` | The game's cutscenes |
| `0x2C` | `mt10` (`mt10_<region>.wmv`) | Title state 4: the intro at boot, and the end of the attract |
| `0x2D` | `playdemo` | Title state 2: the attract's gameplay demo |
| `0x2E` | `mclb` | Title state 0, jp region only. No such file ships |

### The attract demo (idle timer)

State 7 starts by checking the idle timer, a `cTimer` at title `+0x28C` (constructor `0x65E590`; `+0x10` flags: 1 running, 2 expired, 4 paused). The check is `0x65E600` (`bool __thiscall(cTimer*)`, no stack arguments), called at `0x5ECED4`. It also advances the timer (by the frame time, from `*0xE2D904` `+0x38` / `+0x68`), and returns true once it has run out, or when it isn't running at all (`+0x10 & 1` clear); false while it runs or is paused (flag 4). State 6 always starts it before state 7. Then state 7 sets the state to 0 when `0x544C20` is 1 (jp), else 2: the attract is `playdemo` and then `mt10`, and it goes back to the title after it.

This is the only call of `0x65E600` in the title code: the main menu (state 0x20) has no idle timer.

## The loader's settings (`title.cpp`)

Options → Enhanced has two rows for these (in `[ENHANCED]` of `config.ini`: `SkipIntro=ON|OFF`, `DisableDemos=ON|OFF`):

* **Skip intro video**: the `jmp` of state 4's jump-table stub (`0x5EBB55`, `E9` → `0x5EB280`) goes to the loader instead. Unless the attract is playing, it waits for the same fade as state 4 and then calls `0x5EDA00`, as when the movie ends, so `mt10` is never opened. During the attract (the idle timer ran out and "Press any key" hasn't run since) state 4 is left alone, so the demo still ends with `mt10`. The skip also applies to a title made in state 4 later.
* **Disable demos**: the call at `0x5ECED4` goes to the loader, which returns false without calling `0x65E600` (the timer stays where it is) while the setting is on. With it off, it calls the game's check and notes when the timer runs out (the attract starts).

Both sites are checked before either is written; if one can't be written the other is put back. The Enhanced page shows a row only when its hooks are in.

## Checked in game (Windows, gbe_fork, December 2026)

| Settings | What happened (`enhanced.log`) |
|---|---|
| SkipIntro=ON, DisableDemos=ON | `title: intro movie skipped` at 12 s, the title on screen, no movie opened in the next 35 s of idling |
| SkipIntro=OFF, DisableDemos=OFF (set on the Enhanced page, saved on close) | As the game without the loader: `mt10_us.wmv` and `SyukyakuDemo.sngw` opened at 6 s; idle, `playdemo.wmv` at 39 s, then `mt10_us.wmv` at 75 s |
| SkipIntro=ON, DisableDemos=OFF | Intro skipped at 6 s; idle, `playdemo.wmv` at 22 s, then `mt10_us.wmv` at 57 s |

The Enhanced page showed Door skip, Skip intro video and Disable demos, with their help lines.
