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
