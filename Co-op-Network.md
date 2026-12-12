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

## State sync (design)

Shared world state for [#139](https://github.com/biorand/re0/issues/139) M2: flags, bags, room node lists, desync detection. Code: `src/loader/src/coop/sync_format.h` (wire), `flag_sync.h`, `bag_sync.h`, `room_sync.h`, `state_hash.h`, `sync_session.h` (one object for the game glue); test `coop_sync_test`. All of it is pure C++: it works on byte buffers the glue copies out of the game, and it returns what the glue must write back. It doesn't touch game memory, so the tests run anywhere. The game addresses are in [[Co-op#shared-state-static]]. **Not wired into the game yet.**

All sync messages go on the **reliable ordered** channel, ids **`0x180`-`0x1BF`** (`0x100`-`0x17F` are `game_format.h`'s). Integers are little-endian.

### Rules

| State | Authority | Sync |
|---|---|---|
| Flags (`0x11C`-byte bitset) | host's order | Each PC diffs the bitset every frame against a **shadow** (the last bitset seen plus every remote change applied). Local changes go out as one `FlagDelta`. The guest applies its own changes at once. The host applies every guest change as it arrives and acks it, so **the last change in the host's order wins**. The guest keeps the seq of its newest unacked change per flag and skips host changes to that flag while the host's `ack` is older, because the guest's change comes later in the host's order. When the host has nothing of its own to send, an empty delta carries the ack. |
| Bag of character *c* | the PC controlling *c* | Both bags (+ the `sItem+0xA0+c` byte as word 16) are diffed every frame. The owner sends the whole bag (`BagState`, version+1) on change. A change to the other bag becomes a `BagProposal` of `(word, old, new)` triples. The owner applies all of them if every `old` matches its bag, and none otherwise. Each proposal gets a `BagState` answer (Accepted/Rejected). While its proposals are in flight, the proposer doesn't apply owner states (so nothing flickers). A rejected proposal is reported so the glue can undo the other half of an exchange. |
| Room *R* node list | owner of *R* (table below) | `NodeEvent`s for pickups/drops/edits, and the whole list (`RoomNodes`) on hand-off. Only the owner allocates dynamic nodes. |
| HP of *c* | the PC controlling *c* | Hashed only. Sent by `game_format.h` player state. |
| Save record | host | `ResyncBlock` kind Save (hard resync, applied by the glue as in [[Co-op#snapshot-apply-hard-resync]]). |

**No echo.** Everything applied from the peer is written into the shadow at once. So the glue **must apply all returned ops before the next `OnLocalFrame`**, or the next diff would send the old value back as a local change.

**Flag apply method** (`FlagOp::method`): enemy flags `0x312..0x411` use `setFlag` `0x59BD50` if the glue's callback says the flag's records are in its current room, otherwise a raw write `0x59CD20`. BGM flags `0x812..0x8DF` use `setFlag`, then one `0x643490` per batch (`FlagApply::bgmRefresh`). All other flags use `setFlag`. Room-local flags (`*0xDCBEBC+0x58`) aren't synced.

### Room ownership

| Host in *R* | Guest in *R* | Owner |
|---|---|---|
| yes | yes | host |
| yes | no | host |
| no | yes | guest |
| no | no | host |

A player's room comes from `PlayerRoom` (`kNoRoom` `0xFFFF` while loading). Both PCs compute the table. **Hand-off:** when a PC owned *R* and then leaves it or stops owning it, it sends `RoomNodes(R)` (reason Handoff). If it is still in *R* (the host walks into the guest's room), the glue first stores the live units with `0x412C30`. Examples: the guest enters an empty room → the host sends it. The guest leaves its room → the guest sends it. The host leaves the shared room → the host sends it (the guest becomes the owner). The guest leaves the shared room → nothing (it didn't own it).

**Pickups:** a pickup by the owner is a fact, and the peer removes the node too (`0x4DE730` if the unit is loaded, else record `type = 0` for a loctbl slot or free the node for a dynamic one). A pickup by the non-owner is a claim, applied locally at once. If the item is already gone, the owner answers `PickupRejected` and the claimer takes the item back out of its bag (`UndoPickup`).
**Drops:** an owner drop is `Drop(slot, node)`. A non-owner drop has already allocated a local slot, so it sends `DropRequest(localSlot, node)`. The owner allocates and answers `Drop(slot, tempSlot = localSlot, node)`, and the requester moves its node and repoints the unit's `arrangeSlot` (`MoveNode`). If an owner drop meanwhile landed on the requester's temp slot, the temp slot isn't freed.

### Desync detection

* Every **2 s** each PC sends `StateHashes`: FNV-1a 64 (seeded with the block kind) of the flag shadow, both bag shadows, both HPs, and every non-empty room neither player is in.
* **Quiescence:** each side counts the sync messages it sent and received (StateHashes excluded). The receiver compares only if `hashes.recvCount == my sentCount` (the peer had applied everything I sent). Because the channel is ordered, the hashes arrive after everything the peer sent before them. Flags and bags are hashed from the shadows, so game changes not yet diffed don't count.
* **Hysteresis:** a block must differ in 2 comparisons in a row, and a block is resynced at most once per 3 s.
* **Fix:** the block's authority sends a `ResyncBlock`, and the other side sends a `ResyncRequest` (which the authority ignores within the cooldown if it just sent that block). Authorities: flags and save → host, bag and HP *c* → the PC controlling *c*, room → its owner.

### Messages

`FlagDelta` `0x180` (12 + 4n bytes)

| Off | Type | Field |
|---|---|---|
| `0x00` | u32 | seq: sender's flag seq, +1 per delta with changes (an ack-only delta repeats it) |
| `0x04` | u32 | ack: newest peer seq applied |
| `0x08` | u16 | count *n* (≤ 2272) |
| `0x0A` | u16 | reserved |
| `0x0C` | n × {u16 id; u8 value 0/1; u8 reserved} | changes |

`FlagFull` `0x181` (`0x12C` bytes): `0x00` u32 seq, `0x04` u32 ack, `0x08` u64 hash (checked; a mismatch drops the message), `0x10` u8[`0x11C`] bitset (flag *n* = bit `n&7` of byte `n>>3`, which matches `getFlag`'s dword order). The host sends it on connect and as the Flags resync block.

`BagState` `0x182` (`0x50` bytes): `0x00` u8 character (0 Rebecca, 1 Billy), `0x01` u8 answer (0 none, 1 accepted, 2 rejected), `0x02` u16 reserved, `0x04` u32 version, `0x08` u32 proposal id answered (0 none), `0x0C` u8[`0x44`] BagData (the `0x40`-byte `Bag`, then u32 = the `sItem+0xA0+c` byte).

`BagProposal` `0x183` (12 + 12n bytes): `0x00` u8 character, `0x01` u8 count *n* (1..17), `0x02` u16 reserved, `0x04` u32 id (≠0), `0x08` u32 baseVersion, `0x0C` n × {u8 word 0..16; u8[3]; u32 old; u32 new}.

`RoomNodes` `0x184` (8 + `0x60`n bytes): `0x00` u16 room (<175), `0x02` u8 reason (1 Handoff, 2 Resync, 3 Request), `0x03` u8, `0x04` u16 count, `0x06` u16, `0x08` n × {u16 slot; u16; u8[`0x5C`] node}. The entries are sorted by slot, with node `next` set to -1. The receiver frees its other nodes of that room, takes the slots off its free list and relinks the list in slot order.

`NodeEvent` `0x185` (`0x6C` bytes): `0x00` u16 room, `0x02` u16 slot, `0x04` u8 kind (1 Pickup, 2 PickupRejected, 3 Drop, 4 DropRequest, 5 Update, 6 Free), `0x05` u8, `0x06` u16 tempSlot (`0xFFFF` unless a Drop answers a DropRequest), `0x08` i32 item, `0x0C` i32 amount, `0x10` u8[`0x5C`] node (Drop/DropRequest/Update).

`PlayerRoom` `0x186` (8 bytes): `0x00` u16 room (`0xFFFF` none), `0x02` u16, `0x04` u32 seq.

`StateHashes` `0x187` (`0x2C` + 12n bytes): `0x00` u32 sentCount, `0x04` u32 recvCount, `0x08` u64 flags, `0x10` u64 bag[2], `0x20` i32 hp[2], `0x28` u16 room count, `0x2A` u16, `0x2C` n × {u16 room; u16; u64 hash}. A room missing from the list counts as empty.

`ResyncRequest` `0x188` (4 + 4n bytes): `0x00` u16 count, `0x02` u16, then n × {u8 kind; u8 index; u16 room}. Kinds: 1 Flags, 2 Bag (index = character), 3 Room, 4 Hp (index = character), 5 Save.

`ResyncBlock` `0x189` (8 + length bytes, up to the 512 KiB reliable limit): `0x00` u8 kind, `0x01` u8 index, `0x02` u16 room, `0x04` u32 length, `0x08` payload: an encoded `FlagFull` / `BagState` / `RoomNodes`, an i32 life, or a `0x1C850`-byte save record.

### Glue API (`SyncSession`)

```cpp
SyncSession s({.self = Player::Host /*or Guest*/, .local = Character::Rebecca,
               .enemyFlagInRoom = [](uint16_t flag) { /* records with flagA = flag in my room? */ }});
s.SetArrange(&arrangeView);           // ArrangeView over sArrange (*0xDCC010), size >= 0x24FC0
s.Start(frame, out);                  // on connect (host sends FlagFull; both send their bag)
// every frame, in this order:
s.OnLocalFrame(frame, nowMs, out);    // frame = {flags ptr, BagData[2], hp[2]}
for (msg : received) if (IsSyncMessage(msg.type)) s.OnMessage(msg.type, msg.payload, nowMs, apply, out);
apply...;                             // flags.ops (+bgmRefresh), bags, nodes, rooms, handoffs, hp, saveRecord, rejectedProposals
for (m : out) net::SendReliable(m.type, m.payload.data(), m.payload.size());
// room change (after the old room was stored into sArrange):
for (h : s.OnLocalRoom(room, out)) if (h.snapshot && h.from == s.Self()) s.SendRoomSnapshot(h.room, out);
// local pickups/drops/node edits (hooks at 0x4DE730 / 0x4DE500):
s.LocalEvent(out, [&](RoomSync& r, Outbox& o) { r.OnLocalPickup(room, slot, item, amount, o); });
s.Rebase(frame);                      // after a load or hard resync: adopt without sending
```

`NodeOp` kinds the glue implements: RemovePickup, WriteNode, FreeNode, AllocateForPeer (owner: allocate with `0x40FB10`, then `ConfirmPeerDrop`), MoveNode, UndoPickup. `FreeList` hooks (take/release a slot) are the glue's, because the free-list format at `+0x24FA4`/`+0x24FA8` isn't known yet.

**Open (need the game):** the free-list format; whether `spawnUnit` writes nodes on room entry (that would make the room hashes of occupied rooms differ, which is why they aren't compared); when exactly the glue may apply a hand-off `RoomNodes` for the room it stands in.
