# Door Skip

The door skip ([#138](https://github.com/biorand/re0/issues/138)) cuts the door animation that plays between rooms (doors, stairs, ladders). It is a player setting of the loader, not a seed option, and works with any seed or none. Code: [#177](https://github.com/biorand/re0/pull/177).

| What | When | What happens |
|---|---|---|
| Cut a door short | always | The door plays as usual. Pressing the action button cuts it short: the screen fades out as soon as the next room has loaded. |
| Door skip: On | Options → **Enhanced** → Door skip ([Options Menu](Options-Menu.md) § Enhanced settings) | No door animation and no door sound: the screen fades out and the next room fades in, the way the game goes through a vent (door model 0). |

All addresses are for the **Jan 28 2025** `re0hd.exe` (image base `0x400000`, no ASLR).

## Settings

* The setting is `DoorSkip=ON|OFF` in the `[ENHANCED]` section of the game's own `config.ini` (`%LOCALAPPDATA%\CAPCOM\RESIDENT EVIL 0 HD REMASTER\config.ini`), written by the Options menu's Enhanced page (`optionsmenu.cpp`). `doorskip.cpp` asks it at the start of each door (`DoorSkipSetting()`), so a change applies to the next door.
* For tests, `door_skip=off|press|always` in `enhanced-debug.ini` overrides both (`off` also turns the press off). Startup logs `door: hook sDoorLoad::update: ok (door_skip=press)` (or `always`).
* Before the settings moved into the game's menu (during #177) this was a seed option, `doors/skip` with `door_skip=` in `mod.ini`; that is gone.
* The hooks are installed whatever the setting, and every door is logged with its timings:

```
door: tr02 -> tr04:0, model 3 dir 0
door: done in 7516 ms (skip off): fade out 516, door arcs 93, door 5735, end 1172; changeRoom 0 ms
room=tr04
```

`fade out` is states 0 and 1 below, `door arcs` states 2 and 3, `door` state 4, `end` state 5. `room=` (from `room.cpp`) is logged once the room is playable. In press mode the done line says `pressed` or `not pressed`, and a press logs `door: Action pressed in state 4 after 1500 ms; skipping`.

## The door transition (Jan 28 2025)

A room script's `door` opcode (`0x579010`) calls `sDoorLoad::request` (`0x552AE0`) → **`sDoorLoad::start`** (`0x552B50`, `__thiscall(sDoorLoad*, room, entry, model, dir, noFade)`, `ret 0x14`), which asks `sRoomControl` for room phase 4 (see [Door Target Patching](Door-Target-Patching.md) § 2 for the opcodes). The loader's warps use the same call with model 0 ([Loader](Loader.md) § How the warp works).

* **`cRoomPhaseDoorLoad::update`** (`0x607900`, vtable slot at `0xCE6944`) calls `sDoorLoad`'s update every frame and, once `+0x43` is set, pops the phase (`0x60A330`) and calls `0x610FC0` and `0x610F30` on `sRoomControl` (the room's fade-in *(inferred)*).
* **`sDoorLoad`** (`*0xDCBEB8`, vtable `0xCD3120`, constructor `0x551720`). Update: slot 6, **`0xCD3138` → `0x552300`**.

| Offset | Type | What |
|---|---|---|
| `+0x20` | i32 | target room |
| `+0x24` | i32 | target entry |
| `+0x28` | u8 | `changeRoom` called |
| `+0x2C` | f32 | timer (state 4 and 5) |
| `+0x34` | i32 | door model (`arc\game\d\d%02x`) |
| `+0x38` | i32 | door direction (`door\scene\d%02x%d`) |
| `+0x3C` | i32 | door sound handle, `-1` when none |
| `+0x40` | u8 | don't wait for the door sound (cleared in state 2; nothing in the door code sets it) |
| `+0x41` | u8 | `!noFade` |
| `+0x42` | u8 | the model's sound bank is loaded (`0x5506E0(model)` → table `0xCD2CF8`) |
| `+0x43` | u8 | finished |
| `+0x44` | i32 | state |
| `+0x48` | i32 | next state, `-1` when none. The update copies it to `+0x44` when it isn't `-1` and never resets it, so after the first state change both hold the current state. |
| `+0x4C`..`+0x64` | resource* | the door's arc, model, motion, camera, scene (`door\scene\d%02x%d`), light (`door\sdl\d%02x%d_light`) and sound list (`door\sdl\d%02x%d_se_rbl`), loaded by `0x551FA0`; released by `0x552D50` |
| `+0x68` | unit* | the door model (`0x5527C0` creates it, `0x551F20` deletes it) |

The update returns at once while `sMain+0x60 == 0 && sMain+0x64 != 0` (paused) or `+0x43` is set. States:

| State | Code | What |
|---|---|---|
| 0 | `0x552352` | Fade out (`0x5AA4A0`, 0.5), sound fade (`0x6443B0`, 0.5), start loading the door's resources (`0x551FA0`) → 1 |
| 1 | `0x55239C` | Waits for the fade (`uGUIFade+0x280`). `0x61D7A0` (sSceneInfo), `0x60D530` (sRoomControl) → 2 |
| 2 | `0x552415` | Waits for the door's resources (`0x551FA0` returns true). Charm flags (`0x552BE0`), the door model and scene (`0x5527C0`), the target room's sound bank (`0x643390(0x61FE90(room))`). Model `0x6F` plays sound `0xB600` → 3. Otherwise: the door's motion (`0x5529B0`, which sets the timer: `fps × 2 × (1/60) × motionLength + 2`, or `1.0` without a motion) and fade in (`0x5AA2C0`, 0.5) → 4 |
| 3 | `0x5524D1` | Waits for sound `+0x3C`, then the door's motion and fade in → 4 |
| 4 | `0x552501` | The door plays (`0x552E40` moves the camera). While the timer is not 0 it goes down by `2 × mDeltaTime` each frame, and once **`0x551CC0`** returns true the next room is loaded: `0x552720` → `sRoomControl::changeRoom(room, entry, 0x20001)` (`0x610C60`), once (`+0x28 = 1`). While `0x551CC0` is false, a timer that reaches 0 is put back to 1.0. When the timer is below `mFps` (the door's last second) the screen fades to `0xFF0C0B0C` (`0x5AA550`, 0.3); with `+0x28` set → 5 |
| 5 | `0x5525CE` | Waits for: the timer ≤ 0, the fade, the door's motion (**`0x551C70`**, called at **`0x552629`**: true when the model has no motion for this direction or the motion has ended) and the door sound (`+0x3C`, unless `+0x40`). Then it stops the door sounds (`0x552E10` → `0x644DA0`), sets the new room up (`0x61A2B0`, `0x61ECD0`, `0x59D520(-1)`), asks for the room's fade-in (`0x610EA0(1, 0.2)`), deletes the model (`0x551F20`), releases the resources (`0x552D50`) and sets `+0x43 = 1`, `+0x48 = -1` |

* **`0x551CC0`** is false until the resource at `sSceneInfo+0x2DCA0` has loaded (`0x60DD80` → `0x61B120`) and `0x60DD70` (`sRoomControl+0xF8`, `0x606190`) agrees; then it does the partner's part (`0x5200E0`, `0x520850`, `0x546B70`, `0x547250`, `0x547130`, flags `+0x7C`/`+0x7D`), which can take a call more, and returns true.
* **`changeRoom` returns within one tick** (the log's `changeRoom 0 ms`; `GetTickCount64` steps are 16 ms). The next room's files are read on the loader thread, starting when the fade-out has finished (state 1 → 2), and state 4 waits for them through `0x551CC0`. In vanilla that loading is hidden behind the door animation, which takes 5.7–6.2 s on the doors measured.
* `sDoorLoad::start` (`0x552B50`) stores the target and door, sets the timer to 0, `+0x44 = 0`, `+0x48 = -1`, clears `+0x42`/`+0x43` and requests phase 4.

### Action during a door

The action button (F on the keyboard) is read through the game's input object for player 1, `*(sPad+0xC24)` (`sPad*` at `0xE2D7C8`): its vtable slot `0x44` is what a door trigger checks (cond 31, `0x566790`). The keyboard-and-mouse class (vtable `0xCE54C0`) answers it from the configured key's bit in `[0xE2E148]+0x120` or the left mouse button (`0x5FE8F0`). The usual way to that object, `0x600630(index)`, hands out a dummy (`sPad+0xC34`, vtable `0xCE58B8`) while the game-state flags have `0x2000` or `0x102` set, and a door load sets `0x300` ([Co-op](Co-op.md) § results), so the loader reads `sPad+0xC24` directly.

## How the loader skips (`doorskip.cpp`)

* Hooks: the `sDoorLoad` update vtable slot `0xCD3138` (checked to hold `0x552300`), the call to `0x551C70` at `0x552629` and the call to `0x552720` at `0x552548` (only to time `changeRoom`).
* A door starts when the update runs with state 0 (the first frame after `start`).
* **Always**: before state 0 runs, the door's model and direction are set to 0, so the game loads `d00.arc` (33 KB, about 30 ms) and plays the vent transition. Then the state 4 skip below runs on the first frame of state 4.
* **On press**: a press is taken after the action button has been seen up once since the door started (so the press that opened the door does not count). It can come in any state; the skip waits for state 4.
* **Skip** (state 4): the timer is brought down to `0.001`. Not 0: state 4 only counts down, and only calls `changeRoom`, while the timer is not 0, so 0 would never load the room. `+0x40` is set, so state 5 does not wait for the door's sound (state 5 stops the door sounds anyway), and the hook at `0x552629` reports the door's motion as finished. Everything else is the game's own code: the partner check, `changeRoom`, the 0.3 s fade and the room setup.

Nothing in a room script changes: locked doors, key prompts and messages run before the `door` opcode and are not affected, and the room loads as through the vanilla door.

## Timings

Measured on Windows with the loader's log lines (from `door: <from> -> <to>` to `room=<to>`, so from the first frame of the door to the first playable frame), on a new game on Normal with Billy in the party (`mod.ini` `start=tr02:0`), driven through the [Bot Channel](Bot-Channel.md) (warp to the door, teleport into its zone facing it, F). December 2026.

### Vanilla against Always

| Door | Model | Off | Always |
|---|---|---:|---:|
| `tr02` → `tr04:0` (save room) | 3 | 7594 ms | 1282, 1375 ms |
| `tr04` → `tr02:3` | 3 | 8156 ms | 2015 ms |
| `tr02` → `tr05:0` | 12 | 7375 ms | 1250, 1328 ms |
| `tr05` → `tr02:4` | 12 | 8125 ms | 1938, 2141 ms |
| `tr06` → `tr02:2` | 13 | | 2500 ms |
| `tr11` → `tr0f:2` (ladder down) | 88 | | 2266 ms |
| `tr0c` → `tr06:2` (stairs, walk-in zone) | 93 | | 3125, 2391 ms |
| `dm04` → `sh06:0` (other stage) | 27 | | 3109 ms |
| warp `pl0f` → `tr02:0` (other stage) | 0 | | 2078 ms |
| warp `tr0f` → `dm04:0` (first visit to the stage) | 0 | | 5156 ms |

Off splits into fade out about 0.5 s, door resources 0.08–0.11 s, door 5.7–6.2 s and end 1.0–1.4 s. Always: fade out 0.5 s, `d00.arc` 0.03–0.06 s, door 0.2–1.4 s (3.2 s on the first visit to a stage), end 0.3–1.0 s.

### On press

The same doors with F pressed again 1.5 s after the door started: 1859–1937 ms (Off: 7.4–8.2 s). Pressed at about 2.5 s: 2875–2984 ms; at about 3.5 s: 3875–3969 ms. The door is cut about 0.3 s after the press is seen, plus the 0.3 s fade.

### Partner switch

Switching characters (V, room phase 9) with Rebecca in `tr04` and Billy in `tr02`, from the key to the first playable frame with the other character (snapshot `tickMs`): **2218, 2172 ms** to Billy in `tr02`, **1735, 1703 ms** back to Rebecca in `tr04`. Always takes 1.9–2.1 s into `tr02` and 1.3–1.4 s into `tr04`, so a skipped door is as fast as a partner switch into the same room, or faster.

### Where the time goes

A skipped door into a room the size of the train corridors is about the same as a partner switch, which is the goal of #138. Doors into rooms with more files (stairs to `tr06`, other stages) take 2.4–3.1 s, and up to 5 s the first time a stage is entered. Timeline of Always, `tr0c` → `tr06:2` (2250 ms to the end of state 5, 2391 ms to playable):

| Time | What |
|---:|---|
| 0 | door starts, fade out (0.5 s), `d00.arc` |
| 532 ms | fade out done: the loader thread reads `scene\tr06.arc`, the room's `trc06000`–`trc06030` and `tru06000`, the enemies' `em10`, `em50`, `em51` and `sound\se\enemy\em10.arc`, one after another, about 80 ms each |
| 1375 ms | `sa\DX9\RoomTr06.arc` (about 0.4 s) |
| 1782 ms | `room load: tr06` (`sRoomControl::loadRoom`), `arc\room\tr\tr06.arc` |
| 2250 ms | state 5 done (its 0.3 s fade included), then the room's own fade-in |

So the time is file loading (from disk or the OS file cache; the reads are sequential), not resource setup or fixed waits, plus the two fixed fades (0.5 s out, 0.3 s in state 5) of the vent transition. While the files load, the game thread runs slowly: many frames took about 62 ms, and single frames 140–550 ms (the `sa\DX9\Room*.arc` shader archives).

Ways to make it quicker, not done (a follow-up):

* Start loading the next room when the door starts, while the 0.5 s fade-out plays, instead of after it.
* Shorter fades for Always: the screen is already black between state 1 and state 5, so state 2's fade-in to the empty `d000` scene (0.5 s) and state 4's 0.3 s fade-out only cost time.
* Cache the arcs of neighbouring rooms.

### Limit of On press

The game reads the keyboard and pads once a frame (`GetDeviceState`, `XInputGetState`), and during a door load the game thread has frames of 140–550 ms. A tap that starts and ends inside one such frame is never seen, by the game or the loader: a 120 ms key tap during the `tr04` → `tr02:3` door was missed, an 8-frame bot press (held for 8 game frames, however long they take) was seen. A longer press, or a second one, works.

## Checked in game (Windows, December 2026)

The checks below were made while the setting was still `door_skip=` (seed or `enhanced-debug.ini`); the doors behave the same with the in-game setting, which was checked separately: Door skip On from the title's Options → every door the plain fade (1.4 s, 2.0 s); switched Off from in game (status screen → Options) → the full door (7.75 s) unless Action is pressed.

With `door_skip=always` (the screen goes from the room to black to dark grey to the next room, no door model or door sound), `door_skip=press` and `door_skip=off`:

* Ordinary doors: `tr02`, `tr04`, `tr05`, `tr06` (above).
* Stairs: `tr0c` → `tr06:2` (walk-in zone). Ladder: `tr11` → `tr0f:2` after the "Climb down the ladder?" prompt.
* A door with an event: walking into the `tr08` stairs zone after the warps played the Billy and Rebecca conversation, whose own `door` (model 0) then took both to `tr0f` with the skip.
* A locked door: `tr02/1` showed "It's locked and can't be opened." and no door started.
* A stage change: `dm04` → `sh06:0`, and the loader's start warps `tr07` → `pl0f` → `tr02`.
* Partner following: Billy arrived with Rebecca through every skipped door with team mode on.
* `door_skip` from `enhanced-debug.ini` (and, before it was removed, from a mod's `mod.ini`).
* Save and load right after a skipped door: saved on arriving in `tr02` (bot `SaveSlot 19`), restarted the game, loaded slot 20 from the title: `tr02` with Billy, playable, and the next skipped doors worked. (On staging the bot's `LoadSlot` is still the copy-save that starts a new game, fixed in [#127](https://github.com/biorand/re0/pull/127), so the load went through the title menu.)
