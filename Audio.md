# Audio

How the game opens its sound output, and the loader's **Follow default audio device** setting (Options → Enhanced, see [[Options Menu#enhanced-settings-the-loader]]): the game's sound moves to the device Windows uses as its default output when that changes. Jan 28 2025 `re0hd.exe` (image base `0x400000`). Static analysis of the decrypted `.text` (dumped from a running game) with capstone, then checked in game. December 2026.

## How the game opens its sound output

The sound system is MT Framework's `sSound` with the native system `sSound::NativeSystemXAudio2` (DTI `0xE2E0BC`; `sSound::init` `0x7ED1D0`). It uses **XAudio2 2.7** (DirectX SDK June 2010, `XAudio2_7.dll`, created through COM). The exe imports no `xaudio2_*` DLL and no DirectSound. Its only `CoCreateInstance` calls (IAT `0xCB1424`) for sound are at `0x7E5DE6` and `0x7E5F93`.

| Address | What |
|---|---|
| `0x7E5F50` | Engine start (`__thiscall` on the native system, called from `0x7EDD63`). `CoCreateInstance(CLSID_XAudio2` `{5a508685-a254-4fba-9b82-9a24b00306af}` (`0xCB455C`), `IID_IXAudio2` `{8bcf1f58-9fe7-4583-8ac6-e2adc465c8bb}` (`0xCB456C`)`)`, then `Initialize(0, XAUDIO2_DEFAULT_PROCESSOR)` (vtable `+0x14`); the engine is kept at `this+0x20`. `RegisterForCallbacks(this+0x28)` (`+0x18`, the game's own engine callback). `GetDeviceDetails(0)` (`+0x10`): 6 or more output channels give `min(channels, 8)`, else 2, kept at `this+0x2C`. `SetDebugConfiguration` (`+0x3C`). **`CreateMasteringVoice(this+0x24, channels, 48000, 0, device 0, chain)`** (`+0x28`) with one effect (`this+0x3910`). |
| `0x7E5D80` | Makes the submix voices (`CreateSubmixVoice`, `+0x24`): per bus, reverb effects (`CLSID_AudioReverb` `{6a93130e-1d53-41d1-a9cf-e758800bb179}`, `0xCB4800`), processing stages 1 and 2, 48000 Hz. |

So the output is fixed to XAudio2 device 0 (the default device when the game starts) and never looked at again: after Windows' default output changes the game keeps playing on the old device, and when that device is removed XAudio2 stops (`OnCriticalError`) and the game is silent. XAudio2 2.7 has no call that moves a mastering voice to another device.

In game the engine mixes its sound itself: `GetPerformanceData` showed **one** active source voice in a room (`tr07`, `tr05`) and none on the title menu.

## The setting (`audio.cpp`)

`[ENHANCED] FollowAudioDevice=ON|OFF` in `config.ini`, **on by default** (a missing key is on). It is read when the game starts its sound: with it off at start the loader doesn't touch XAudio2 at all; turned off while playing it stops following at once; turned on while playing it applies from the next start (the help line says only "Play the sound on the Windows default output device, also after it changes."). The row is always shown, so it can be turned on again.

The loader gives the game a submix voice of its own where the game expects its mastering voice:

```
the game's voices ──> "mastering" submix voice (ours, stage 0x7FFFFFFF, the game's effect chain) ──> real mastering voice (ours)
```

* **Hooks.** `CoCreateInstance` in the exe's import table. When it creates `CLSID_XAudio2` (or the 2.7 debug CLSID) for `IID_IXAudio2`, the engine's vtable (in `XAudio2_7.dll`; only this process uses it) gets `CreateSourceVoice` (slot 8), `CreateSubmixVoice` (9), `CreateMasteringVoice` (10) and `Release` (2). From the voices' vtables, `SetOutputVoices` (slot 1, source and submix voices) and `DestroyVoice` (slot 18, submix voices). Each slot's old value is kept and called.
* **`CreateMasteringVoice`**: the real mastering voice goes on the XAudio2 device whose `DeviceID` is Windows' default render endpoint (`IMMDeviceEnumerator::GetDefaultAudioEndpoint(eRender, eConsole)`, ids compared without case), else the device XAudio2 marks as console default, else device 0. Then our submix voice with the real voice's channels and rate, sending to it, with the game's effect chain. The game gets the submix voice. If any step fails the game's own call runs unchanged.
* **A send list of `NULL`** means "the mastering voice" in XAudio2. `CreateSourceVoice`, `CreateSubmixVoice` and `SetOutputVoices` replace it with our submix voice. The game's own explicit sends to "the mastering voice" already name it.
* **The game's `DestroyVoice` on its mastering voice** destroys ours and the real one. The engine's last `Release` forgets both.
* **Following.** A thread of ours registers an `IMMNotificationClient`. `OnDefaultDeviceChanged(eRender, eConsole)`, `OnDeviceStateChanged` / `OnDeviceRemoved` of the bound device, and our own `IXAudio2EngineCallback::OnCriticalError` wake it. After 150 ms (Windows reports a change once per role) it decides (`audio_logic.h`: `Decide`, `PickDevice`, unit-tested in `test/audio_logic_test.cpp`), and if needed: detaches our submix voice (`SetOutputVoices` with no sends: XAudio2 doesn't destroy a voice others still send to), destroys the real mastering voice, makes a new one on the new device (device 0 if that fails), points our submix voice at it, and after a critical error calls `StartEngine`. The game's voices, buffers and streams are not touched, so what plays keeps playing; the switch takes about 0.3 s. A failure is retried every 2 s. A critical error and a test rebuild even with the setting off; a default change or a lost device only with it on.
* **Log** (`enhanced.log`): `audio: the game plays on device 0 of 1, Speakers / Headphones (Realtek Audio) (8 channels, 48000 Hz; asked for device 0); it follows Windows' default output`, `audio: Windows' default output is now <id>`, `audio: output moved to device N, <name> (default device changed | device removed | XAudio2 critical error | test)`, `audio: the game closed its output`, `audio: the game released its XAudio2 engine`.

### Testing (bot)

Debug action **19 `AudioTest`** ([[Bot Channel]]), answered at once: `i0 = 0` reports, `1` makes the output again on Windows' default device as a device change would, `2` on XAudio2 device `i1`. The ack's message is the state: `on dev 0/1 rebinds 1 fail 0 src 1/1 cyc y` (our graph is in, bound XAudio2 device / device count, rebinds, failures, active / total source voices, whether the engine mixed since the last query).

## Checked in game (Windows, gbe_fork, 15 Dec 2026)

The test PC has **one** active render endpoint (Realtek Speakers / Headphones; the other endpoints are not present), so a real switch of Windows' default output could not be made there. What was checked:

| Test | Result |
|---|---|
| Start with the setting on | `CoCreateInstance hook: ok`, `XAudio2 2.7 engine hooks: ok`, bound to device 0 of 1 at 1.7 s |
| `AudioTest 1` (rebuild on the default device) at boot, on the title menu and in `tr07` | `output moved to device 0 ... (test)` in 0.31–0.33 s; in `tr07` the game's source voice kept playing (`src 1/1` before and after, `cyc y` after) |
| `AudioTest 2 0` | the same on an explicit device index |
| Options → Enhanced → Follow default audio device Off, confirm | `[ENHANCED] FollowAudioDevice=OFF` written; the next start logged `Follow default audio device is off` and `AudioTest` reported `off` |
| Back to On | `FollowAudioDevice=ON`; after a restart bound again |
| Closing the game | `the game closed its output`, `the game released its XAudio2 engine`, clean exit |

Not checked: a real change of Windows' default output (needs a second endpoint: headphones, HDMI audio, or a virtual cable), device removal and the critical-error path.
