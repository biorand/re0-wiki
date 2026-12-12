# Co-op network protocol

The network layer of online co-op ([Co-op](Co-op)): a UDP transport with a reliable ordered channel and an unreliable channel, and the handshake. Code: `src/loader/src/coop/` (`net_format.h` wire format, `reliable.h` channels, `transport.{h,cpp}` Winsock, `config.{h,cpp}` ini). Tests: `src/loader/test/coop_net_test.cpp` (portable, simulated lossy link) and `coop_transport_test.cpp` (Windows, host and guest on 127.0.0.1).

Status: transport and handshake only. The game side (player state, flags, snapshots) adds its own message types on top. The first transport is plain UDP to a direct IP:port. Steam comes later behind the same game-thread API.

## biorand-coop.ini

Co-op is on only when `<game>\biorand-coop.ini` exists. The network starts at the end of the loader's deferred init (game code decrypted, mods loaded).

```ini
[coop]
role=host            ; host | guest
peer=192.168.1.20    ; guest only: the host's address or name
port=27350           ; host: port to listen on; guest: the host's port
local_port=0         ; guest only: local port to bind (0 = any)
bind=127.0.0.1       ; local address to bind (see below)
name=Ted             ; player name shown to the other player
```

* **`bind` defaults to `127.0.0.1`** for now, so only games on the same PC can connect. A socket bound to every interface makes Windows Firewall show an "allow access" prompt, which takes the focus from the game windows during automated testing. For LAN or internet play, set `bind=0.0.0.0` (on both PCs) and allow the prompt.
* Keys and section names are case-insensitive. `;` and `#` start comments, also after a value (after a space).
* Bad values (an unknown role, a port out of range) are logged as `coop: biorand-coop.ini: ...` and the default is used.
* Other keys in `[coop]` are kept for the game side (for example a future `character=`), read with `GetConfig().GetString(key)` / `GetInt(key)`.

## Channels

Every datagram is at most **1200 bytes** (below the IPv6 minimum MTU, and Steam's limit). A Data packet carries any mix of:

| Channel | Use | Delivery |
|---|---|---|
| Reliable ordered | events, requests, snapshots | Exactly once, in order. Messages up to **512 KiB**, split into 1024-byte fragments. A save snapshot (`0x1C850` bytes) is 115 fragments. |
| Unreliable sequenced | per-frame state (~30 Hz) | At most once, never resent. Per message type, a message older than the newest one received is dropped. At most 1172 bytes. |

Message type ids are shared by both channels. **`0x00`-`0xFF` belong to the network layer; the game side defines its ids from `0x100` up** (`kFirstGameMessage`). The game-thread API refuses ids below `0x100`.

## Wire format

All integers are little-endian. Structs are written field by field, so there is no padding beyond what is listed. Strings are fixed-size, zero-padded and always NUL-terminated. The first 8 bytes of the header never change between protocol versions, so a peer with another version can still be told why it is refused.

### Packet header (20 bytes)

```c
struct PacketHeader {      // every datagram
    u32 magic;             // 0x00  0x4F435242, "BRCO" in wire order
    u16 protocol;          // 0x04  1
    u8  kind;              // 0x06  1 Hello, 2 HelloReply, 3 Data, 4 Disconnect
    u8  flags;             // 0x07  Data: bit 0 HasAck (ack/ackBits valid), bit 1 AckOnly (don't ack this one)
    u32 session;           // 0x08  chosen by the guest for each connection attempt, never 0
    u16 sequence;          // 0x0C  Data: this packet's number (+1 per packet, wraps)
    u16 ack;               // 0x0E  Data: newest packet number received from the peer
    u32 ackBits;           // 0x10  Data: bit i set = packet (ack - 1 - i) was received too
};
```

* **Hello** and **HelloReply**: the header is followed by the Hello or HelloReply body. `sequence`, `ack` and `ackBits` are 0.
* **Data**: the header is followed by zero or more chunks, up to the end of the datagram. A Data packet with no chunks is a keepalive (or, with AckOnly, only carries acks).
* **Disconnect**: no body. The sender is leaving; it is sent 3 times.

### Data chunks

```c
struct ReliableFragment {  // 12 bytes, then `length` bytes of data
    u8  kind;              // 0x00  1
    u8  reserved;          // 0x01  0
    u16 type;              // 0x02  message type (the same in every fragment)
    u16 messageSeq;        // 0x04  reliable message number, +1 per message, wraps
    u16 fragmentIndex;     // 0x06  0 .. fragmentCount-1; data goes at fragmentIndex * 1024
    u16 fragmentCount;     // 0x08  1 .. 512
    u16 length;            // 0x0A  1024 for every fragment but the last; an empty message is one fragment of length 0
};

struct UnreliableMessage { // 8 bytes, then `length` bytes of data
    u8  kind;              // 0x00  2
    u8  reserved;          // 0x01  0
    u16 type;              // 0x02  message type
    u16 sequence;          // 0x04  per message type, +1 per message, wraps
    u16 length;            // 0x06  at most 1172
};
```

A malformed chunk (bad kind, truncated, inconsistent fragment fields, a message number beyond the 256-message window) ends the connection as a protocol error.

### Handshake bodies

```c
struct Hello {             // 124 bytes; guest -> host
    u16  protocolVersion;  // 0x00  1
    u8   role;             // 0x02  1 guest (0 host)
    u8   reserved;         // 0x03
    char exeBuild[64];     // 0x04  build string found in re0hd.exe, "MasterRelease Jan 28 2025 ..."
    char loaderVersion[16];// 0x44  "dll-xxxxxxxx", see below
    u64  modsHash;         // 0x54  see below
    char playerName[32];   // 0x5C  UTF-8
};

struct HelloReply {        // 136 bytes; host -> guest
    u8   accepted;         // 0x00  1 or 0
    u8   reason;           // 0x01  reject reason (0 when accepted)
    u8   role;             // 0x02  role given to the guest: 1 guest
    u8   character;        // 0x03  the guest's character: 0 Rebecca, 1 Billy (the guest plays Billy)
    u16  protocolVersion;  // 0x04  the host's
    u16  reserved;         // 0x06
    char reasonText[96];   // 0x08  why it was refused, logged on both sides
    char hostName[32];     // 0x68  the host player's name
};
```

Reject reasons: 1 protocol version, 2 exe build, 3 loader version, 4 mods, 5 host full (it already has a guest), 6 role conflict (both set to host, or both to guest), 7 malformed.

* **Loader version**: `dll-` + 8 hex digits of an FNV-1a hash of the `dinput8.dll` file. The git sha is known only to the generator (the Docker build of the DLL has no `.git`), and the hash is exact: two copies of the same DLL always match, and any other build doesn't.
* **Mods hash**: FNV-1a 64 over the loaded mods in load order: each mod's lowercased name; for a zip, its size and the CRC of its central directory (which holds every file's CRC, so another seed in the same `biorand.zip` name differs); for a folder, each file's lowercased path and size.

## Connecting

1. The host binds `bind:port` and is **listening**.
2. The guest picks a random session id and sends Hello every 250 ms (logging "still waiting" every 5 s) until the host answers. It can start before the host.
3. The host checks, in order: protocol version, role, exe build, loader version, mods hash, and whether it already has a guest. It answers HelloReply. A repeated Hello of the current session (the reply was lost) gets the same answer again.
4. Accepted: both sides are **connected** with that session id, and Data packets flow. Refused: the guest goes to **rejected** and stops; both logs say why, e.g. `coop: net: the host refused us: different game exe: host has MasterRelease Jan 28 2025, guest has ... (exe build)`.

One guest only. A Hello from a new session is refused as "host full" while the current guest is active. If it comes from the current guest's IP and the current connection has been silent for 1.5 s, it is the same player whose game restarted, and it replaces the old connection.

**Dropping**: nothing received for 10 s is a timeout; a Disconnect packet or a protocol error is a disconnect. The state shows **timed out** or **disconnected** for 2 s. Then the host listens again and the guest starts connecting again with a new session. Every connection increments `ConnectionCount()`, so the game side knows to resync after a reconnect.

## Reliability

* **Acks**: each Data packet carries the newest packet number received and a bitfield for the 32 before it, so every ack is repeated in up to 33 packets and a lost ack costs nothing. A packet with chunks (or a keepalive) makes the receiver send an AckOnly packet in its next update if it has nothing else to send. AckOnly packets are not acked back.
* **Loss**: a sent packet that falls out of the ack window (older than newest ack - 32) without being acked counts as lost (`PacketsLost()`), and its reliable fragments are sent again at once.
* **Retransmit**: a fragment not acked within the RTO is sent again, in a new packet. RTO = SRTT + 4 × RTTVAR (RFC 6298 smoothing), from 30 ms to 2 s, 250 ms before the first sample. It doubles on each resend of the same fragment, up to 16×, capped at 2 s.
* **RTT**: sampled when the newest ack in a packet acks a pending, non-AckOnly packet.
* **Order**: the receiver buffers out-of-order fragments and delivers whole messages in order. A fragment of a message already delivered or already held is a duplicate and is dropped.
* **Flow control**: at most 32 KiB of fragment data sent and not acked; at most 256 messages and 1 MiB from the oldest unacked message on (which bounds the receiver's buffer); at most 32 packets per update, since one ack covers 33.
* **Keepalive**: a packet at least every 100 ms.

## Game-thread API

`biorand::coop::net` (`transport.h`). A background thread owns the socket. The game thread only touches locked queues, so nothing blocks on the network.

```cpp
bool Start(const Config&);   // done by the loader from biorand-coop.ini
void Stop();
State GetState();            // Off, Listening, Connecting, Connected, Rejected, TimedOut, Disconnected
const char* StateText();     // "connected", "timed out", ...
bool SendReliable(uint16_t type, const void* data, size_t size);    // false unless Connected
bool SendUnreliable(uint16_t type, const void* data, size_t size);
bool Receive(uint16_t& type, std::vector<uint8_t>& payload);       // drain every frame
float RttMs();
uint32_t PacketsLost();
uint32_t ConnectionCount();
```

The `Transport` class behind these functions can be instantiated more than once (the test runs a host and a guest in one process). Log lines start with `coop: net:`.
