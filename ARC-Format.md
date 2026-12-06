# ARC format (MT Framework, RE0 HD)

Little-endian. Unverified against our own reader yet. The ARC reader/writer issue verifies it with a round-trip over all 2903 arcs.

```c
struct ArcHeader {        // 0x00
    char   magic[4];      // "ARC\0"
    u16    version;       // 7
    u16    fileCount;
};

struct ArcEntry {         // 0x50 (80) bytes each, follows header
    char   path[64];      // backslash path, no extension
    u32    typeHash;      // file type hash (maps to extension)
    u32    compressedSize;
    u32    decompressedSize; // top 2 bits are flags (0x40000000 observed)
    u32    offset;        // absolute
};
// Data starts at 0x8000. Each entry is zlib-compressed.
```

To do:
* Type hash → extension table for RE0
* Alignment and padding rules when writing
* Meaning of the flag bits
* Whether the game accepts uncompressed entries

See [[References]] (ARCtool, Gibbed.MT, RE_InventoryMod arc reader).
