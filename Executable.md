# re0hd.exe

| | |
|-|-|
| Build string | `MasterRelease Jan 28 2025 16:45:59` (PDB path `MasterReleaseWin32\re0hd.pdb`, PDB not shipped) |
| Arch | x86 (32-bit, machine `0x14c`), image base `0x400000`, no ASLR |
| Size | 10,468,384 bytes |
| DRM | SteamStub (`.bind` section). `.text` is decrypted at runtime: unpack with Steamless or dump from the running process before static analysis |
| Graphics | Direct3D 9 (`d3d9.dll`, `d3dx9_43.dll`) |
| Imports | advapi32, avifil32, d3d9, d3dx9_43, **dinput8**, gdi32, gdiplus, imm32, iphlpapi, kernel32, msvfw32, ole32, oleaut32, psapi, shell32, steam_api, user32, winmm, wmvcore, ws2_32, xinput1_3 |
| Not imported | `ddraw.dll` (a ddraw proxy would never load) |
| Steam app id | 339340 |

There is an older build ("Aug 28 2018"). Addresses differ between builds. We only support Jan 28 2025.

## Unpacking (SteamStub removal)

The shipped exe is wrapped in **SteamStub Variant 3.1 (x86)**. [Steamless](https://github.com/atom0s/Steamless) removes it statically (no need to run the game).

| File | SHA-256 |
|------|---------|
| `re0hd.exe` (Steam, packed, 10,468,384 bytes) | `67418c3a307b49e9bde8123df4cad1fa910f3a29adc3e4c0ba64eb96524bc14b` |
| `re0hd.exe.unpacked.exe` (Steamless output, 10,282,064 bytes) | `6cbc98ebf988033ef7274c86b2d07f3887f7fceb444c8f2b051ca8b412c5a1cd` |

If your packed hash differs you have a different build: stop and check the build string.

Work on a **copy** of the exe, never inside the game folder. Never commit or upload the unpacked exe.

**Windows**: `Steamless.CLI.exe re0hd.exe` → writes `re0hd.exe.unpacked.exe` next to it.

**Linux** (tested with wine 11.20, wine-mono 11.3.0, Steamless v3.1.0.5):
1. Download `Steamless.v3.1.0.5.-.by.atom0s.zip` from the Steamless GitHub releases and unzip it.
2. Use a dedicated prefix with wine-mono (put `wine-mono-<ver>-x86.msi` in `~/.cache/wine/` first so `wineboot` installs it without a dialog; the version wine wants is in the "Wine Mono" wiki page or `strings` of `appwiz.cpl`):
   `WINEPREFIX=<prefix> wineboot -u`
3. Under wine-mono the CLI fails with `Could not load file or assembly 'Steamless.API'`. Copy `Plugins/Steamless.API.dll` and `Plugins/SharpDisasm.dll` next to `Steamless.CLI.exe`.
4. From the Steamless folder: `WINEPREFIX=<prefix> wine Steamless.CLI.exe 'Z:\<path to copy>\re0hd.exe'`
5. Expected log: `File is packed with SteamStub Variant 3.1!` … `.text section is encrypted` … `Successfully unpacked file!`

Result: sections `.text` (0x401000, 0x8AF88B bytes, decrypted), `.rdata` (0xCB1000), `.data` (0xD6A000), `.rsrc`; `.bind` removed. Entry point `0xC48248`.

## Known addresses (Jan 28 2025, from public notes — verify before relying on them)

| Address | What | Source |
|---------|------|--------|
| `0xCD57D8` | `.bes2` script opcode table (312 entries) | Tether RE0_NOTES |
| `0x579010` | Door opcode handler → `sDoorLoad::request` | Tether RE0_NOTES |
| `0x610C60` | `changeRoom(room, entry, flags)` | Tether RE0_NOTES |
| `0x410BB0` | Enemy spawn record creation (0x5C-byte records, registry of 1000) | Tether RE0_NOTES |
| `0x4DFA00` | Reads the "stage item table" (on-disk source unknown) | Tether RE0_NOTES |
| `0x4DE500` | Floor item `put` | RE_InventoryMod |
| `0xDCBF44` | `sItem*`: Rebecca bag +0x24, Billy bag +0x64 | RE_InventoryMod |
| `0xDCE0A8` | Dropped floor items (28 × 0x24) | RE_InventoryMod |
| `0xDCC014` | Flag manager | RE_InventoryMod |
| `0xDCDC78` | `sEnemy` | RE_InventoryMod |

Inventory bag: `{ i32 unk; { i32 id; i32 count; } slots[6]; personal item; equipped index }`. Item ID 180 fills the second slot of two-slot items.

See [[References]] for links.
