# Co-op network protocol

The network layer of online co-op ([Co-op](Co-op.md)): a reliable ordered channel and an unreliable channel over a datagram link (UDP or Steam), and the handshake. Code: `src/loader/src/enhanced/coop/` (`net_format.h` wire format, `reliable.h` channels, `link.h` the datagram-link interface, `endpoint.h` handshake and connection over any link, `transport.{h,cpp}` network thread and the UDP link, `steam_link.{h,cpp}` + `steam_abi.h` the Steam link, `config.{h,cpp}` settings). Tests: `src/loader/test/coop_net_test.cpp` (portable, simulated lossy link), `coop_link_test.cpp` (portable, host and guest endpoints over an in-memory lossy link) and `coop_transport_test.cpp` (Windows, host and guest on 127.0.0.1).

Status: everything on this page is built and in use. The transport, the handshake and the [player state](#player-state-game_formath) carry every session. The [state sync](#state-sync-design), the [enemy and combat sync](#enemy-and-combat-sync-design) and the [story sync](#story-sync-design) were wired into the game in Co-op M2, M5 and M6 and have been played through the whole campaign; their results are on [Co-op](Co-op.md) ([What works now](Co-op.md#what-works-now), [Open items](Co-op.md#open-items)). The default transport is plain UDP to a direct IP:port. The user played it over a LAN on two PCs (Co-op [M14](Co-op.md#m14-lan-fixes-game-over-the-guests-new-game-the-first-train-fight), [M15](Co-op.md#m15-team-mode-after-the-join-the-other-players-actions-the-tr11-cable)). `--steam` on the command line (and every Steam invite) sends the same packets through the Steam client instead ([Steam transport](#steam-transport)). The user reported that an invite session between two Steam accounts on two PCs worked on 14 Dec 2026 ([checklist](Co-op-Steam-Invites.md#two-account-checklist-worked-14-dec-2026)).

## Settings

Players set nothing: co-op comes from **Steam invites** ([Co-op Steam Invites](Co-op-Steam-Invites.md)), on by default. The network of an invite's session starts when the other player answers. A **fixed session** (LAN without Steam, the test harness) comes from the game's **command line** (Steam's launch options), and its network starts at the end of the loader's deferred init (game code decrypted, mods loaded):

```
re0hd.exe --host [address][:port] [--name Ted]      host: listen on address (default 0.0.0.0) and port (default 27350)
re0hd.exe --join address[:port] [--name Ted]        guest: connect to the host there
re0hd.exe --host --steam [steamid64]                Steam link instead of UDP; host: optional, the only account that may connect
re0hd.exe --join --steam <host's steamid64>         guest: the host's SteamID64 (no address needed)
```

* `--host` binds the address it is given (`0.0.0.0` when none). `--join` binds `0.0.0.0`, or `127.0.0.1` when the host is on the same PC (`127.x.x.x` or `localhost`), so a test never opens a socket on the network. A socket bound to every interface makes Windows Firewall show an "allow access" prompt once.
* A value can also follow `=` (`--join=192.168.0.4`). Ports are decimal: `01234` is 1234, not octal (review S12). A bad port is logged (`coop: command line: ...`) and the default is used; `--join` without an address (or `--join --steam` without an id) leaves co-op off.
* **A session needs nothing else**: the host plays Rebecca, the guest Billy, zapping is off, the partner is the other player's network puppet, hits on the puppet are dropped and the game keeps running unfocused. A session from the command line turns invites off.
* The start-up log says which source is active, once: `coop: source: a session from the command line (host; Steam invites off): ...`, `coop: source: Steam invites (lobby steam): single-player until someone joins`, or `coop: source: none (invites=0 in enhanced-debug.ini)`.

**Developer and test switches** go in a `[coop]` section of `<game>\enhanced-debug.ini`, the gated test file (see [Loader#debug-options-enhanced-debugini](Loader.md#debug-options-enhanced-debugini)); the lines before it are the loader's own debug options. The command line's switches come after it, so they win. Any `[coop]` section (even an empty one) also lets several games run on one PC.

```ini
bot=1                ; the loader's debug options (not co-op's)
[coop]
name=A               ; the player name when the command line has no --name (the local test lobby)
steam_api=auto       ; steam: auto | messages | p2p
steam_channel=0      ; steam: channel number, the same on both PCs
net_delay=75         ; a bad network on what THIS game sends (impair.h), off unless set: ms one way
net_jitter=25        ; +- ms (the same on both games: round trip = 2 x net_delay)
net_loss=2           ; percent, 0.01 steps
net_reorder=0        ; 1: jitter may reorder datagrams
; the invite keys (lobby=local, ...: [[Co-op Steam Invites]]) and the in-game keys ([[Co-op#co-op-settings]])
```

The `net_*` keys and the bot's `CoopTest` 2–4 (simulate, cut the link, reset) are in [Co-op#simulated-bad-network-impairh-debug-only](Co-op.md#simulated-bad-network-impairh-debug-only).

* The session keys (`role`, `peer`, `port`, `local_port`, `bind`, `transport`, `peer_steamid`) are not read from `enhanced-debug.ini`: each is logged (`coop: enhanced-debug.ini [coop]: role= is not read ...`) and dropped. A session comes from the command line only.
* Keys and section names are case-insensitive. `;` and `#` start comments, also after a value (after a space). Bad values are logged as `coop: settings: ...` and the default is used; the `[coop]` lines in use are logged once (`coop: enhanced-debug.ini [coop]: net_delay=40 ...`).
* One parser, `ParseCoopSettings` (`config.h`), reads `enhanced-debug.ini`'s `[coop]` (`DebugIniCoopSection`) and then the command line's (`CoopArgsToSettings`) once, from `DllMain`: the network fields plus `CoopConfig::game` (`GameOptions`, the typed in-game settings). An invite's session is parsed the same way on top of the `[coop]` lines. `GetConfig()` gives the result to both the network and the game side.
## Channels

Every datagram is at most **1200 bytes** (below the IPv6 minimum MTU, and Steam's limit). A Data packet carries any mix of:

| Channel | Use | Delivery |
|---|---|---|
| Reliable ordered | events, requests, snapshots | Exactly once, in order. Messages up to **512 KiB**, split into 1024-byte fragments. A save snapshot (`0x1C850` bytes) is 115 fragments. |
| Unreliable sequenced | per-frame state (~30 Hz) | At most once, never resent. Per message type, a message older than the newest one received is dropped. At most 1168 bytes. |

Message type ids are shared by both channels. **`0x00`-`0xFF` belong to the network layer; the game side defines its ids from `0x100` up** (`kFirstGameMessage`). The game-thread API refuses ids below `0x100`.

## Wire format

All integers are little-endian. Structs are written field by field, so there is no padding beyond what is listed. Strings are fixed-size, zero-padded and always NUL-terminated. The first 8 bytes of the header never change between protocol versions, so a peer with another version can still be told why it is refused.

### Packet header (24 bytes)

**Protocol 28** (`t3/coop-a1-spectate-swap`, 17 Dec 2026): the header and the layouts are unchanged; `PlayerState` flag `0x400` away (with `0x20`: the sender spectates across rooms by choice, its own character waits parked where it left it; the receiver keeps that character parked and hidden instead of giving it to the AI), and the swap request (`0x200`) now stays after the button is let go and waits through menus, doors and events ([Co-op#spectating-across-rooms-the-swaps-camera-a-swap-that-waits-the-changes-veil-branch-t3coop-a1-spectate-swap](Co-op.md#spectating-across-rooms-the-swaps-camera-a-swap-that-waits-the-changes-veil-branch-t3coop-a1-spectate-swap)). **Protocol 27** (`t3/coop-a2-inventory`, 17 Dec 2026): the header is unchanged. `BagProposal` `0x183` carries the moves of a give or an exchange (byte `0x02`, [below](#messages)), which the owner places in its own bag itself, and `PlayerState` version 5 (93 bytes) adds the sender's outfit and map floor ([below](#playerstate); [Co-op#live-bags-a-safe-exchange-exchange-when-close-the-partner-on-the-map-outfits-branch-t3coop-a2-inventory](Co-op.md#live-bags-a-safe-exchange-exchange-when-close-the-partner-on-the-map-outfits-branch-t3coop-a2-inventory)). **Protocol 26** (`t3/coop-restart-markers`, 16 Dec 2026): the header is unchanged. Three Restart messages are new, one per stream: `SyncRestart` `0x19C`, `StoryRestart` `0x20E` and `EnemyRestart` `0x1CE`. A `SyncSession`, `StorySync` or `EnemySync` made anew on one PC on the same connection (the guest's Quit to title and rejoin, an F5 Resync) posts its Restart first. The other PC then forgets that stream's receive seqs and starts the sync counts again ([below](#desync-detection); [Co-op#restart-markers-a-session-made-anew-on-one-pc-on-the-same-connection-branch-t3coop-restart-markers](Co-op.md#restart-markers-a-session-made-anew-on-one-pc-on-the-same-connection-branch-t3coop-restart-markers)). **Protocol 25** (`t3/coop-leftovers`, 16 Dec 2026): the header is unchanged; `ItemFetch` `0x20D` is new (story messages, after `TimerOp`; [Co-op#leftovers-the-other-players-item-screen-after-a-skipped-charchange2-box-modes-item-box-triggers-that-read-the-partner-branch-t3coop-leftovers](Co-op.md#leftovers-the-other-players-item-screen-after-a-skipped-charchange2-box-modes-item-box-triggers-that-read-the-partner-branch-t3coop-leftovers)). **Protocol 24** (`t3/coop-enemies-5`, 16 Dec 2026): no layout changes; two `EnemyState` fields mean something new. A child of Marcus of type `0x41` (a leech, `childIndex` = its slot `+0x73AC + i*0x10`, 0..4) has `variant` = `0x01` parked (its act flag `+0x67C4` is `0xFFFF`: ready on Marcus) | `0x02` hidden (`+0xFC8` bit `0x2`, `setModelVisible(1, …)`); the Centurion (`0x3A`) has `motion1` / `frame1` = its captive Rebecca's (`+0x6C98`, `uEnemy3bRebecca`) layer 0 (`+0x4A4` / `+0x4EC`) instead of its own layer 1 (unused, `0xFFFF`). A protocol 23 peer would play those as the Centurion's layer 1 and ignore the leech variant ([Co-op#marcuss-leeches-the-centurions-rebecca-the-last-effects-and-grabs-branch-t3coop-enemies-5](Co-op.md#marcuss-leeches-the-centurions-rebecca-the-last-effects-and-grabs-branch-t3coop-enemies-5)). **Protocol 23** (`t3/coop-followups`): see [Co-op#follow-ups-one-player-at-the-item-box-the-blank-mirror-guard-the-puppets-motion-speed-pushed-crates-branch-t3coop-followups](Co-op.md#follow-ups-one-player-at-the-item-box-the-blank-mirror-guard-the-puppets-motion-speed-pushed-crates-branch-t3coop-followups). **Protocol 22** (`t3/coop-pause-death`, 16 Dec 2026): the header is unchanged; `DeathReload` `0x19B` (8 bytes, laid out as `NewGameAck`: u32 serial, u8 1 the host reloads its last save after a game over / 0 it doesn't or its load failed), host → guest; the guest keeps its title hidden until then ([Pause Menu#co-op](Pause-Menu.md#co-op)). **Protocol 21** (`t3/coop-enemies-4`, 16 Dec 2026): the header is unchanged; `HitEffect` `0x1D6` gets functions 7..21 (the enemies' attack effects) and a `target` byte, and `EffectSpawn` `0x1D7` is new ([below](#messages-1); [Co-op, enemies](Co-op.md#enemies-attack-effects-on-both-pcs-the-infected-bats-bats-takeover-targets-grabs-rechecked-branch-t3coop-enemies-4)). (Protocols 17 to 20 are the other branches' of that day: the swap, room objects, team results and the item box, the live join.) **Protocol 16** (`t3/coop-session`, 16 Dec 2026): the header is unchanged; `HelloReply.character` is the host's choice, the character it doesn't control (so far always Billy): a session re-formed from a game keeps the host's character ([Co-op, session fixes](Co-op.md#sessions-re-formed-sessions-keep-the-hosts-character-and-places-joining-from-a-game-the-guests-typewriter-save-branch-t3coop-session)). (Protocol 15 is `HitEffect`, `t3/coop-effects`.) **Protocol 14** (`t3/coop-doors`, 16 Dec 2026): the header is unchanged; `PlayerState` version 4 grows to 92 bytes with the door in progress (flag `0x100`, `doorRoom`, `doorEntry`, `doorModel`, `doorDir`; [below](#playerstate)). **Protocol 13** (`t3/coop-spectator`): `PlayerState` flag `0x80` frozen. **Protocol 12**: the room state (`PlayerRoom`, `NodeEvent`, `RoomNodes`, ownership) keyed by the arrange list room (tr1f → tr07). **Protocol 11** (`t3/coop-night-disconnects`): the header is unchanged; `RoomNodes` and the room hashes leave out both players' own arrange nodes (each PC's own: a hand-off freed the other's player node), and `TimerState` refreshes (no change since the last state) go on the unreliable channel; starts, stops, mode changes and jumps stay reliable (they had held every story message behind their resends). **Protocol 10** (the co-op review fixes, `t3/coop-review-fixes`): the header is unchanged; HelloReply gets reject reason 9 StillConnected (review S6), and `EnemyDied` `0x1CA` grows to 88 bytes with a `u32 seq` (protocol 9, review S10). **Protocol 5** (M13, `coop-m13-robustness`): the header is unchanged; `TimerState` `0x209` grows to 20 bytes (`u32 hostMs` at `0x10`). **Protocol 4** (M8, `t3/coop-m8-shared-timers`): the header is unchanged; it adds `TimerState` `0x209` and `TimerOp` `0x20A`. **Protocol 3** (M6e, `t3/coop-m6e-leech-marcus-sync`): the header is unchanged; it adds `LeechPieces` `0x1CC`. **Protocol 2** (loader commits after `6e223e0` on `coop`). Protocol 1 had a 20-byte header without `epoch`; a protocol 1 peer is refused with "different co-op protocol version" (its header is still read: the first 8 bytes are the same).

```c
struct PacketHeader {      // every datagram
    u32 magic;             // 0x00  0x4F435242, "BRCO" in wire order
    u16 protocol;          // 0x04  2
    u8  kind;              // 0x06  1 Hello, 2 HelloReply, 3 Data, 4 Disconnect
    u8  flags;             // 0x07  Data: bit 0 HasAck (ack/ackBits valid), bit 1 AckOnly (don't ack this one)
    u32 session;           // 0x08  chosen by the guest for each connection attempt, never 0
    u16 sequence;          // 0x0C  Data: this packet's number (+1 per packet, wraps)
    u16 ack;               // 0x0E  Data: newest packet number received from the peer
    u32 ackBits;           // 0x10  Data: bit i set = packet (ack - 1 - i) was received too
    u32 epoch;             // 0x14  chosen by the host for each connection it accepts, never 0 (see below)
};
```

* **Hello** and **HelloReply**: the header is followed by the Hello or HelloReply body. `sequence`, `ack` and `ackBits` are 0. `epoch` is 0 in a Hello and in a refusal; an accepting HelloReply carries the connection's epoch (a guest ignores an accepting reply with epoch 0).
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
    u16 length;            // 0x06  at most 1168
};
```

A malformed chunk (bad kind, truncated, inconsistent fragment fields, a message number beyond the 256-message window) ends the connection as a protocol error.

### Handshake bodies

```c
struct Hello {             // 124 bytes; guest -> host
    u16  protocolVersion;  // 0x00  2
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
    u8   character;        // 0x03  the guest's character: 0 Rebecca, 1 Billy (protocol 16: the one the host doesn't control)
    u16  protocolVersion;  // 0x04  the host's
    u16  reserved;         // 0x06
    char reasonText[96];   // 0x08  why it was refused, logged on both sides
    char hostName[32];     // 0x68  the host player's name
};
```

Reject reasons: 1 protocol version, 2 exe build, 3 loader version, 4 mods, 5 host full (it already has a guest), 6 role conflict (both set to host, or both to guest), 7 malformed, 8 stale session (the Hello's session was accepted before; the guest doesn't stop, it retries with a new session), 9 still connected (the host has an active connection from this IP or SteamID; the guest retries, see below).

* **Loader version**: `dll-` + 8 hex digits of an FNV-1a hash of the `dinput8.dll` file. The git sha is known only to the generator (the Docker build of the DLL has no `.git`), and the hash is exact: two copies of the same DLL always match, and any other build doesn't.
* **Mods hash**: FNV-1a 64 over the loaded mods in load order: each mod's lowercased name; for a zip, its size and the CRC of its central directory (which holds every file's CRC, so another seed in the same `biorand.zip` name differs); for a folder, each file's lowercased path and size.

## Connecting

1. The host binds `bind:port` and is **listening**.
2. The guest picks a random session id and sends Hello every 250 ms (logging "still waiting" every 5 s) until the host answers. It can start before the host.
3. The host checks, in order: protocol version, role, exe build, loader version, mods hash, and whether it already has a guest. It answers HelloReply. A repeated Hello of the current session (the reply was lost) gets the same answer again.
4. Accepted: the host picks the connection's **epoch** (random, never 0, never the previous one) and sends it in the HelloReply header. Both sides are **connected** with that session id and epoch, and Data packets flow. Refused: the guest goes to **rejected** and stops; both logs say why, e.g. `coop: net: the host refused us: different game exe: host has MasterRelease Jan 28 2025, guest has ... (exe build)`.

One guest only. A Hello from a new session from another IP or SteamID is refused as "host full" while the current guest is active. If it comes from the current guest's IP or SteamID and the current connection has been silent for 1.5 s, it is the same player whose game restarted, and it replaces the old connection. If the old connection is still active (a restart within 1.5 s), the host answers **StillConnected** (reason 9) instead of "host full" (review S6: a fast restart used to give up for good). The guest keeps sending Hellos of the same attempt, and once the old connection has been silent 1.5 s the next Hello replaces it (about 2 s in the tests). After 5 s of StillConnected (`kStillConnectedRetryMs`) the guest gives up as rejected ("the host still has an active connection from this address"), so a real second game on the same address is refused after 5 s instead of at once.

**A reset's Disconnect** (`Endpoint::Reset`, a protocol error) is sent 3 times, and the resetting side remembers the connection: Data of it from the peer is answered with another Disconnect (at most every 100 ms, for the 10 s timeout; logged once, "the other player still sends on the connection we reset: telling it again"). Before (review S5), one lost Disconnect left the peer on the dead connection until its 10 s timeout, longer than an invite session's 5 s reconnect grace. Now a reconnect takes 2.1-2.4 s in `coop_link_test` (`TestResetDisconnectLost`, all three Disconnects dropped).

**Stale packets across a reconnect.** A connection is (session, epoch). Every Data and Disconnect carries both, and one that doesn't match the current connection (or comes from another address) is dropped before the reliable or unreliable channel sees it, so a packet still in flight from connection N can't be delivered on N+1: not its reliable fragments (the new connection's message numbers start at 0 again) and not its unreliable messages (the per-type sequence restarts too). The host's epoch covers a guest that picks the same session id again. The host also remembers the last 16 sessions it accepted: a Hello of one of them (a late copy of the guest's previous attempt) can't start or replace a connection; it gets reject reason 8, which a guest still on that session (it never got the accepting reply, and the host's connection timed out) answers by retrying with a new session. A guest never reuses the previous attempt's session. Tests: `coop_net_test` (two connections with the same session and different epochs over 20% loss, the old one's in-flight packets fed to the new one), `coop_link_test` (a reconnect with the first connection's packets still in flight, some delayed past the reconnect, and its messages never taken, over 20% loss; a late Hello; the stale-session retry), `coop_transport_test` (`gameFrames` across a reset).

**Dropping**: nothing received for 10 s is a timeout; a Disconnect packet or a protocol error is a disconnect. The state shows **timed out** or **disconnected** for 2 s. Then the host listens again and the guest starts connecting again with a new session. Every connection increments `ConnectionCount()`, so the game side knows to resync after a reconnect.

## Reliability

* **Acks**: each Data packet carries the newest packet number received and a bitfield for the 32 before it, so every ack is repeated in up to 33 packets and a lost ack costs nothing. A packet with chunks (or a keepalive) makes the receiver send an AckOnly packet in its next update if it has nothing else to send. AckOnly packets are not acked back.
* **Loss**: a sent packet that falls out of the ack window (older than newest ack - 32) without being acked counts as lost (`PacketsLost()`), and its reliable fragments are sent again at once.
* **Retransmit**: a fragment not acked within the RTO is sent again, in a new packet. RTO = SRTT + 4 × RTTVAR (RFC 6298 smoothing), from 30 ms to 2 s, 250 ms before the first sample. It doubles on each resend of the same fragment, up to 16×, capped at 2 s.
* **RTT**: sampled when the newest ack in a packet acks a pending, non-AckOnly packet.
* **Order**: the receiver buffers out-of-order fragments and delivers whole messages in order. A fragment of a message already delivered or already held is a duplicate and is dropped.
* **Packing order** (review S8): each update packs due reliable fragments (new and resent) into up to `reliablePacketsPerUpdate` (16) of its 32 packets first, then unreliable messages (what doesn't fit is dropped, as before), then more reliable fragments in the room left. Before, unreliable messages went first and could take every packet: under 40 full-size unreliable messages per millisecond no reliable message arrived at all. `coop_net_test` `TestReliableUnderUnreliableLoad`: 3 s of that load at 5 % loss, all 125 reliable messages arrive in order both ways, worst wait 28 ms.
* **Flow control**: at most 32 KiB of fragment data sent and not acked; at most 256 messages and 1 MiB from the oldest unacked message on (which bounds the receiver's buffer); at most 32 packets per update, since one ack covers 33.
* **Send queue**: at most 8 MiB and **16384 messages** queued (`QueueReliable` fails past either). The message limit matters for empty or tiny messages: past 32768 queued messages the 16-bit message numbers would alias, and a late ack of a finished message could ack a queued one that was never sent.
* **Keepalive**: a packet at least every 100 ms.

## Game-thread API

`enhanced::coop::net` (`transport.h`). A background thread owns the socket. The game thread only touches locked queues, so nothing blocks on the network.

```cpp
bool Start(const Config&);   // done by the loader for a session (command line or invite)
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

```cpp
void EndFrame();                       // end of the game's late frame (coop::OnLateFrame)
void ResetConnection(const char* why); // drop the connection; both sides reconnect (= resync)
```

**Receive queues (inboxes).** Every queue of received messages is bounded (`net::Inbox`, `inbox.h`, pure; test `coop_net_test`), and each message is tagged with the connection (`ConnectionCount()`) it arrived on:

| Queue | Limit | Holds |
|---|---|---|
| `Endpoint` (network thread) | 16384 messages, 16 MiB | messages of the connection until the transport takes them (every 5 ms) |
| `Transport` (network → game thread) | 16384 messages, 16 MiB | messages until `Receive` |
| `sync_glue` | 16384 messages, 16 MiB | sync messages (all reliable) until the session takes them |
| `enemy_glue` | 4096 messages, 4 MiB | enemy messages until a playable frame (batches `0x1C0`-`0x1C7` are unreliable) |

On overflow an inbox drops, in order: messages of an earlier connection, the oldest unreliable messages, the new message if it is unreliable. A reliable message that still doesn't fit can't be dropped (the ordered stream would have a hole), so that connection's queued messages are dropped, nothing more of it is queued, the overflow is logged once (`game inbox full (...): dropping connection #N to resync`, `receive queue full`, `resetting the connection: the sync inbox is full`), and the connection is reset. The reconnect resyncs the game (join snapshot). `story_glue`'s inbox is not bounded yet.

**Connection changes and the game's frames** (`Config::gameFrames`, set by the loader). The glue modules notice a new connection once per frame, after the frame's messages were taken, and reset (clear their inbox) then. So without care the first messages of a new connection, taken in the frame that saw it, were cleared as left over, and messages of the old connection still queued were taken as the new one's. With `gameFrames`, `GetState()`, `ConnectionCount()` and the sends use the state adopted at the last `EndFrame()`; `Receive()` returns only messages of that connection (older ones are dropped, newer ones wait) and only from the second frame that sees the connection, after every glue module has reset for it. A message the game sent while its frame still worked on an earlier connection is not sent on a later one.

**Layers.** `Transport` (Windows: thread, locked queues) → `Endpoint` (`endpoint.h`, pure: handshake, timeouts, reconnects, one `Connection` of `reliable.h`) → `IDatagramLink` (`link.h`). A link sends and receives datagrams of up to 1200 bytes to and from a `LinkAddress` (`host` u64 + `port` u32): UDP uses IPv4 + port, Steam uses the SteamID64 with port 0. "Same host" (the rule that lets a restarted guest replace its silent connection) compares `host` only: the same IP, or the same Steam account. The wire format and the handshake are the same over every link.

## Steam transport

`--steam` (and a Steam invite's session): the packets above go through the Steam client, which relays them when there is no direct route (no port forwarding, no IP addresses). Code: `steam_link.cpp`.

* **The loader never initialises Steam.** The game calls `SteamAPI_Init` itself. The network thread polls every 500 ms until `steam_api.dll` is loaded and `SteamAPI_GetHSteamUser()` is non-zero (log: `steam: waiting: ...`), then gets the interfaces and logs `steam: ready (<API>, channel <n>); our SteamID is <id64>`. That is the id the guest puts in `peer_steamid`. Until then the state is Listening (host) or Connecting (guest, nothing sent yet).
* **API** (`steam_api=auto`): `ISteamNetworkingMessages002` from `SteamClient()->GetISteamGenericInterface(...)`, which the Steam client serves through the game's old `steam_api.dll` ([Co-op#steam](Co-op.md#steam)). Each datagram is `SendMessageToUser(peer, data, size, Unreliable | NoNagle | AutoRestartBrokenSession, steam_channel)`, read with `ReceiveMessagesOnChannel(steam_channel)`. `SteamNetworkingUtils004::CheckPingDataUpToDate(1e10)` (`InitRelayNetworkAccess`) starts the relay at once. If the client doesn't serve it (or `steam_api=p2p`), the old `ISteamNetworking005` (`SteamNetworking()` export) is used instead: `SendP2PPacket(peer, ..., k_EP2PSendUnreliable, steam_channel)`, `IsP2PPacketAvailable` / `ReadP2PPacket`, and `AllowP2PPacketRelay(true)`. `steam_api=messages` refuses the fallback.
* **Sessions.** Steam holds a peer's packets until we accept a session with them (or send to them first). With `peer_steamid` set, the link calls `AcceptSessionWithUser` / `AcceptP2PSessionWithUser(peer)` every 250 ms. That needs no callbacks. The guest always has `peer_steamid` (the host). The host may leave it out. Then it learns who is calling from session-request callbacks, and accepts any caller (the handshake still allows only one guest): the SteamNetworkingMessages function-pointer callback (`SetConfigValue(204 Callback_MessagesSessionRequest, Global, Ptr)`, run by `ISteamNetworkingSockets012::RunCallbacks` on the network thread), and the `steam_api.dll` callbacks `P2PSessionRequest_t` (1202) and `SteamNetworkingMessagesSessionRequest_t` (1251). The old DLL keeps callbacks in an unlocked map that `SteamAPI_RunCallbacks` walks on the game thread, so those two are registered from the game thread (`net::SteamGameThreadTick()` in `coop::OnLateFrame`) once the link is ready. With `peer_steamid` set on the host, requests from other accounts are logged and ignored.
* **Interfaces as raw vtables** (`steam_abi.h`): only the methods called, in SDK order. `ISteamClient014` #12 `GetISteamGenericInterface`; `ISteamUser017` #2 `GetSteamID` (returns `CSteamID` through a hidden pointer on MSVC x86); `ISteamNetworking005` #0-7; `ISteamNetworkingMessages002` #0-5; `ISteamNetworkingUtils004` #7 `CheckPingDataUpToDate`, #16 `SetConfigValue`; `ISteamNetworkingSockets012` #41 `RunCallbacks`; and `CCallbackBase` (MSVC order: call-result `Run`, `Run`, `GetCallbackSizeBytes`; then `u8 flags`, `int id`). `SteamNetworkingIdentity` is 136 bytes, pack 1 (type 16 = SteamID, size 8, id64 at `+8`). `SteamNetworkingMessage_t` is pack 8: `m_pData +0x00`, `m_cbSize +0x04`, `m_identityPeer +0x0C`, `m_pfnRelease +0xB4`, `m_nChannel +0xB8`.
* **Windows Firewall:** once Steam starts its relay/ICE code inside `re0hd.exe`, it opens UDP sockets on all interfaces. So the first Steam session can show the firewall prompt for the game exe, just like `--host 0.0.0.0` (a `--join` to a host on the same PC binds `127.0.0.1` and never does).

**Tested:** the interface lookups and the vtable layouts used for them ([Co-op#steam](Co-op.md#steam), `coop_steam_probe`), and everything above the link with an in-memory link (`coop_link_test`). **In game:** the user's two-account test on two PCs (14 Dec 2026) worked. That was an invite session, which runs on this Steam link, so it covers ~~sending over Steam~~, ~~a session between two Steam accounts~~ and ~~the game running with the Steam link~~ ([checklist](Co-op-Steam-Invites.md#two-account-checklist-worked-14-dec-2026)). Which API it used (`ISteamNetworkingMessages002` or the `ISteamNetworking005` fallback) and the log lines weren't recorded. **Still not tested:** the session-request callbacks (an invite session gives both sides the peer's SteamID, so a host without `peer_steamid` never came up), a fixed session with `--host --steam` / `--join --steam <id>` from the command line, and the probe's `--send` loopback ([Co-op#steam](Co-op.md#steam)).

Lobby and invite support (instead of exchanging SteamIDs by hand) is built (#176): [Co-op, Lobby and invites](Co-op.md#lobby-and-invites-built-in-176). Steam invites ("Option A": invite-only joining, the native status box and the freeze while the host's game is sent, the title menu lock, vtable indices, call results): [Co-op Steam Invites](Co-op-Steam-Invites.md).

## Player state (`game_format.h`)

Each PC sends its own character ~30 times a second on the unreliable channel; the other PC drives its partner from it ([Co-op#m1-networked-puppets](Co-op.md#m1-networked-puppets)). Code: `src/loader/src/enhanced/coop/game_format.h` (pure), used by `coop.cpp`; test `coop_game_test`. Game message ids `0x100`-`0x17F` belong to `game_format.h`.

<a id="playerstate"></a>`PlayerState` `0x100` (unreliable, **version 5, 93 bytes** since protocol 27; version 1 was 72 bytes, version 3 86, version 4 92), sent from the late-frame hook every frame that is ≥ 1000/`send_hz` − 2 ms after the last send, so 30 Hz at 60 fps. Code: `game_format.h` (`EncodePlayerState` / `DecodePlayerState`), test `coop_game_test` (`TestPlayerStateLayout`):

| Off | Type | Field | Source (unit = the sender's controlled `uPlayerBase`) |
|---|---|---|---|
| `0x00` | u8 | version | 5. Another version is dropped |
| `0x01` | u8 | character | 1 Rebecca, 2 Billy (by vtable), 0 unknown |
| `0x02` | u16 | flags | `0x1` playable (`cRoomPhaseMain` ran this frame), `0x2` aiming (think state 1), `0x4` damage (think state 2), `0x8` dying (think state 3 or HP ≤ 0), `0x10` poisoned (status `0x1`), `0x20` spectating (the sender's character is out of play), `0x40` gamepad (`sGamePad +0xBCD`: its struggles weigh more), `0x80` frozen (a pause mode stops `sGameUnit`'s chara line 9; protocol 13), `0x100` door (the sender is in a door transition to `doorRoom`; protocol 14), `0x200` swap request (the sender asks to swap characters; protocol 17), `0x400` away (with `0x20`: the sender spectates across rooms by choice, its character parked where it left it; protocol 28) |
| `0x04` | u32 | frame | sender's frame counter |
| `0x08` | u32 | timeMs | sender's clock (QPC, ms, any origin) |
| `0x0C` | i32 | room | scene `+0x0C` (room id after bgchange), -1 none |
| `0x10` | i32 | cameraCut | scene `+0x10` |
| `0x14` | f32[3] | pos | `+0x40` (stage coordinates) |
| `0x20` | f32 | yaw | `2·atan2(qy, qw)` of `+0x50` |
| `0x24` | u16 | motion0 | layer 0 packed motion `+0x4A4` |
| `0x26` | u16 | motion1 | layer 1 packed motion `+0x5E4` |
| `0x28` | f32 | frame0 | layer 0 frame `+0x4EC` |
| `0x2C` | f32 | frame1 | layer 1 frame `+0x62C` |
| `0x30` | f32 | speed0 | layer 0 speed `+0x4FC` |
| `0x34` | u32 | weapon | `+0x6950` |
| `0x38` | i16 | hp | `+0x1030` |
| `0x3A` | i16 | maxHp | 150 / 250 |
| `0x3C` | u32 | status | `+0x68C4` |
| `0x40` | u8 | condition | `+0x68BC` |
| `0x41` | u8 | thinkState | `think+0x08` |
| `0x42` | u8 | thinkSub | `think+0x0C` |
| `0x43` | u8 | aimDir | `+0x6954` |
| `0x44` | i32 | listRoom | scene `+0x08`: the base room whose arrange list holds the character's node (tr06 = 6 while `room` is its variant tr1e), -1 none |
| `0x48` | f32[3] | origin | scene `+0x20`, the room's origin |
| `0x54` | u16 | struggles | frames the sender struggled in a damage state (`think+0x34`), counting up and wrapping |
| `0x56` | i16 | doorRoom | flag `0x100`: the room the door goes to (`sDoorLoad` `mRoom`), else -1 |
| `0x58` | u8 | doorEntry | its entry (`sDoorLoad` `mEntry`) |
| `0x59` | u8 | doorModel | the door model as the door started (`mModel`, read in door skip's `BeginDoor` before door skip sets it to 0) |
| `0x5A` | u8 | doorDir | its direction (`mDirection`) |
| `0x5B` | u8 | costume | the sender's character's selected outfit (`sPlayerCostume::getCurrentCostume` `0x546B20`, its id byte), `0xFF` unknown or spectating. The receiver selects it for the puppet's character and reloads the model ([Co-op#live-bags-a-safe-exchange-exchange-when-close-the-partner-on-the-map-outfits-branch-t3coop-a2-inventory](Co-op.md#live-bags-a-safe-exchange-exchange-when-close-the-partner-on-the-map-outfits-branch-t3coop-a2-inventory)) |
| `0x5C` | u8 | mapFloor | the map floor of the sender's camera cut (`SceneInfo +0x38 + cut * 0x140 + 0x34`), `0xFF` unknown: the other PC's open map draws the partner only on the floor it shows |

The door fields are what a spectating PC needs to start the same door at once (`RequestRoomWarp(room, entry, model, direction)` → `sDoorLoad::startLoad` `0x552AE0`), and what tells a PC that the other player's door leads out of its room (`doorRoom` ≠ `listRoom`: the puppet fades out). [Co-op#doors-and-room-objects-the-spectators-door-the-partners-fade-tr15s-sliding-door-and-power-branch-t3coop-doors](Co-op.md#doors-and-room-objects-the-spectators-door-the-partners-fade-tr15s-sliding-door-and-power-branch-t3coop-doors).

A message that is short, has another version or a non-finite float is dropped (`rejected` in the log line).

**Playback** (`StateBuffer`): the last 32 states, in sender-time order (older or duplicate `timeMs` dropped). The clock offset is the smallest `localArrival − timeMs` seen (it creeps up 1 ms per later state, so a drifting clock is followed); the puppet shows the sender's state at `now − offset − interp_delay` (100 ms), interpolating position and yaw (the short way round) between the two states around it, and the frame when both have the same motion. Across a room change it holds the older state. Past the newest state it holds the newest.

**Log** every 5 s: `coop: net connected rtt 0.3 ms lost 0 | sent 150 (30.0/s) received 150 (30.0/s) rejected 0 | remote sh00 | driven 1 parks 4 unparks 4 motion sets 3 resyncs 58`.

## State sync (design)

Shared world state for [#139](https://github.com/biorand/re0/issues/139) M2: flags, bags, room node lists, desync detection. Code: `src/loader/src/enhanced/coop/sync_format.h` (wire), `flag_sync.h`, `bag_sync.h`, `room_sync.h`, `state_hash.h`, `sync_session.h` (one object for the game glue); test `coop_sync_test`. All of it is pure C++: it works on byte buffers the glue copies out of the game, and it returns what the glue must write back. It doesn't touch game memory, so the tests run anywhere. The game addresses are in [Co-op#shared-state-static](Co-op.md#shared-state-static). **Wired into the game** by `sync_glue.cpp` in M2; results and the glue's details: [Co-op#m2-shared-state](Co-op.md#m2-shared-state).

All sync messages go on the **reliable ordered** channel, ids **`0x180`-`0x1BF`** (`0x100`-`0x17F` are `game_format.h`'s). Integers are little-endian.

### Rules

| State | Authority | Sync |
|---|---|---|
| Flags (`0x11C`-byte bitset) | host's order | Each PC diffs the bitset every frame against a **shadow** (the last bitset seen plus every remote change applied). Local changes go out as one `FlagDelta`. The guest applies its own changes at once. The host applies every guest change as it arrives and acks it, so **the last change in the host's order wins**. The guest keeps the seq of its newest unacked change per flag and skips host changes to that flag while the host's `ack` is older, because the guest's change comes later in the host's order. When the host has nothing of its own to send, an empty delta carries the ack. |
| Bag of character *c* | the PC controlling *c* | Both bags (+ the `sItem+0xA0+c` byte as word 16) are diffed every frame. The owner sends the whole bag (`BagState`, version+1) on change. A change to the other bag becomes a `BagProposal` of `(word, old, new)` triples, with the moves of a give or an exchange (protocol 27). **The owner decides where a moved item goes**: a proposal with moves is replayed on the owner's current bag (`PlaceMoves`, below) and its words are ignored; one without moves is applied only if every `old` matches its bag, all or none. Each proposal gets a `BagState` answer (Accepted/Rejected). While its proposals are in flight, the proposer doesn't apply owner states or bag resync blocks (so nothing flickers; proposals in flight are never dropped, the owner still answers them). A rejected give/exchange is **compensated** (see [Bag rejections](#bag-rejections)). |
| Room *R* node list | owner of *R* (table below) | `NodeEvent`s for pickups/drops/edits, and the whole list (`RoomNodes`) on hand-off. Only the owner allocates dynamic nodes. |
| HP of *c* | the PC controlling *c* | Hashed only. Sent by `game_format.h` player state. |
| Save record | host | `ResyncBlock` kind Save (hard resync, applied by the glue as in [Co-op#snapshot-apply-hard-resync](Co-op.md#snapshot-apply-hard-resync)). |

#### Bag rejections

A give or exchange touches both bags in one frame, but only the other bag's half is a proposal: our own half is already in our bag (and sent as our `BagState`). If the owner rejects the proposal (it changed one of those words first: a pickup into the same slot, firing the gun being exchanged, its bag filling up), the item would vanish, or an exchange would duplicate one. So (`bag_sync.h`, issue [#139](https://github.com/biorand/re0/issues/139)):

* **Moves.** When both bags change in the same frame, the items that left one and arrived in the other are recorded with the proposal (`MatchMoves`): first whole slots with the same id and count, then amounts by id (ammo onto a stack). Each move keeps the partner's slot, whether it was a whole slot or a stack (and the stack's count after it), and a two-slot item's filler (id 180 in slot+1). Changes that aren't moves (a script on the wrong PC) are only reported (`BagOutcome::Dropped`): a script that also runs on the owner's PC would otherwise give the item twice.
* **The owner places the moves** (protocol 27; before, the proposer retried a rejected one up to 3 times): `PlaceMoves` replays them on the owner's own bag as it is when the proposal arrives. An item taken must still be there, in any slot (whole: same id and count, so a gun that fired since is not "the same gun"). An item given goes to the slot it was aimed at if that is free, else the first free grid slot, **never onto another item** (personal slot 6 only to slot 6; a two-slot item to an even slot with slot+1 free; onto a stack only up to the stack count the original action made, else a new stack). Takes go first, so an exchange can reuse the freed slot. If something doesn't fit, the owner rejects the whole proposal and its bag doesn't change.
* **Undo.** If the owner rejects it (bag full, the item taken is gone or changed), our half is undone (`BagOutcome::Undone`, `SyncApply::bagUndos`): the glue calls `removeItem` `0x4DB910` for each item we took and `addItem` `0x4DB4C0` for each item we gave on its **own** bag. What `addItem` can't place (−1) is dropped at the player's feet through `sItemPut::put` `0x4DE500` (via the drop hook, so the peer gets the drop); if that isn't possible either (no player unit, no scene), the item is kept and tried again every 500 ms on a running frame, and a swap waits for it (protocol 27). The next diff sends our bag as an owner change.
* Every action is placed or undone **whole**, so an exchange never duplicates: the swap goes through entirely, or we give back what we got and get back what we gave.
* **Resync blocks** for the mirrored bag are held while proposals are in flight, like any `BagState`. The owner sent the block before it got those proposals (ordered channel) and still answers each, so dropping them (and undoing them) would duplicate an item the owner then accepts.
* After a message whose apply edits our own bag in game (a bag undo, `UndoPickup`), the glue stops feeding the inbox until the next frame's diff, so an accepted proposal for our bag (written whole from the shadow) can't overwrite it.

Tests (`coop_sync_test`, clean and 20 % loss): give vs. a pickup into the same slot (placed in another slot, nothing lost), owner bag full (item back to the giver; on the floor when the giver's bag filled up too), exchange vs. the owner firing / using up / re-equipping the item (undone or placed, never duplicated), a bag resync arriving while the give is in flight (accepted, in another slot if needed), a give aimed at a slot the owner filled meanwhile (another slot; refused and given back when the bag is full: `TestBagStaleSelection`), `PlaceMoves`' choices one by one (`TestPlaceMovesSlots`) and the 16 Dec 2026 session's exchange (`TestBagSessionExchange`).

**No echo.** Everything applied from the peer is written into the shadow at once. So the glue **must apply all returned ops before the next `OnLocalFrame`**, or the next diff would send the old value back as a local change.

**Flag apply method** (`FlagOp::method`): enemy flags `0x312..0x411` use `setFlag` `0x59BD50` if the glue's callback says the flag's records are in its current room, otherwise a raw write `0x59CD20`. BGM flags `0x812..0x8DF` use `setFlag`, then one `0x643490` per batch (`FlagApply::bgmRefresh`). All other flags use `setFlag`. Room-local flags (`*0xDCBEBC+0x58`) aren't synced.

### Room ownership

| Host in *R* | Guest in *R* | Owner |
|---|---|---|
| yes | yes | host |
| yes | no | host |
| no | yes | guest |
| no | no | host |

A player's room comes from `PlayerRoom` (`kNoRoom` `0xFFFF` while loading). Both PCs compute the table. **The room key** (protocol 12) is the arrange list the room keeps its nodes in, the scene's base room: a variant counts as its base room (tr1e 30 → tr06 6, tr1f 31 → tr07 7, tr21 33 → tr0f 15) in `PlayerRoom`, node events, ownership, hand-offs and hashes ([Co-op#items-night-no-item-lost-room-variants-the-drops-yaw-the-valve-and-the-hosts-process-15-dec-2026](Co-op.md#items-night-no-item-lost-room-variants-the-drops-yaw-the-valve-and-the-hosts-process-15-dec-2026)). Story and enemy AI keep their own room ids. **Hand-off:** when a PC owned *R* and then leaves it or stops owning it, it sends `RoomNodes(R)` (reason Handoff). If it is still in *R* (the host walks into the guest's room), the glue first stores the live units with `0x412C30`. Examples: the guest enters an empty room → the host sends it. The guest leaves its room → the guest sends it. The host leaves the shared room → the host sends it (the guest becomes the owner). The guest leaves the shared room → nothing (it didn't own it).

**Pickups:** a pickup by the owner is a fact, and the peer removes the node too (`0x4DE730` if the unit is loaded, else record `type = 0` for a loctbl slot or free the node for a dynamic one). A pickup by the non-owner is a claim, applied locally at once. The owner keeps its last 32 pickups (who took which item at which slot). If the owner took the item first, it answers `PickupRejected` and the claimer takes the item back out of its bag (`UndoPickup`). The same claim again changes nothing, and a claim the owner can't place (the item not on its floor at that slot, not known as taken) is left to the claimer: a refusal must leave the item in a bag. A floor item at the slot must be the claimed item (record id, node `+0x10`). A pickup of our own drop whose `DropRequest` the owner hasn't answered yet waits for the answer and goes out for the owner's slot (its temp slot is only ours).
**Drops:** an owner drop is `Drop(slot, node)`. A non-owner drop has already allocated a local slot, so it sends `DropRequest(localSlot, node)`. The owner allocates and answers `Drop(slot, tempSlot = localSlot, node)`, and the requester moves its node and repoints the unit's `arrangeSlot` (`MoveNode`). If an owner drop meanwhile landed on the requester's temp slot, the temp slot isn't freed.

### Desync detection

* Every **2 s** each PC sends `StateHashes`: FNV-1a 64 (seeded with the block kind) of the flag shadow, both bag shadows, both HPs (the M2 glue sends 0: the puppet's HP lags), and every non-empty room neither player is in (node bytes `+0x4C..+0x57` left out; the record's pos and rot, node `+0x28..+0x3F`, rounded by 8 mantissa bits and magnitudes below 1e-3 taken as 0, since a store's round trip through the unit isn't exact).
* **Quiescence:** each side counts the sync messages it sent and received (StateHashes excluded). The receiver compares only if `hashes.recvCount == my sentCount` (the peer had applied everything I sent). Because the channel is ordered, the hashes arrive after everything the peer sent before them. Flags and bags are hashed from the shadows, so game changes not yet diffed don't count.
* **Restart markers** (protocol 26): a `SyncSession` made anew on one PC posts `SyncRestart` (reply 0) before anything else, and the other PC answers it once (reply 1). Whoever posts one starts its sent count at 0, and whoever receives one starts its received count at 0. Neither is counted. On the ordered channel both directions then count the same messages from the last marker on, whatever an inbox dropped before it (the guest's `ResetSession` drops `s_inbox`). Before, a guest's Quit to title and rejoin left the counts apart for the rest of the connection, so no hashes were compared again. The receiver also restarts the flags' receive seq and ack state and the hysteresis streaks.
* **Hysteresis:** a block must differ in 2 comparisons in a row, and a block is resynced at most once per 3 s.
* **Fix:** the block's authority sends a `ResyncBlock`, and the other side sends a `ResyncRequest` (which the authority ignores within the cooldown if it just sent that block). Authorities: flags and save → host, bag and HP *c* → the PC controlling *c*, room → its owner. A `ResyncBlock` from a PC that isn't the block's authority is dropped (`SyncStats::blocksRefused`; review finding 7: a guest could overwrite the host's flags or send a save record).

### Validation of remote values

The other PC's values are checked before the game sees them (review finding 3; ranges from [Item IDs](Item-IDs.md), [Item Placement Format](Item-Placement-Format.md) and [Co-op#snapshots-save-record](Co-op.md#snapshots-save-record)). A message that fails is malformed and dropped whole, except where noted.

| What | Check | Where |
|---|---|---|
| Room ids | below 175 (`kRoomCount`) in every room and enemy message, `EnemyHit` included; the room view's own lookup returns nothing past 175 | `sync_format.h`, `enemy_format.h`, `combat_format.h`, `room_sync.h` |
| Bags (`BagState`, a `BagProposal`'s new value, a save record's two bags) | item ids 0..180 (180 is the second slot of a two-slot item), counts -1..`0xFFFF`, the personal item likewise, equipped index -1..5, the per-character byte 0..255; word 0 is not checked | `BagData::Valid`, `ValidBagWord` |
| sArrange nodes (`RoomNodes`, `NodeEvent` Drop/DropRequest/Update) | record type (node `+0x0C`) 0 (removed pickup), `0x02`/`0x05` (Rebecca's / Billy's spawn), `0x10`..`0x6F` (enemies), `0x70` (fixed objects), `0x71` (items) or `0x78` (script items), so `sArrange::spawnUnit` (`0x410BB0`) never makes a unit of a class that doesn't exist; `0x71`/`0x78` carry an item id (node `+0x10`) 0..180 | `Node::Valid` |
| `NodeEvent` PickupRejected | `item` 0..180 (it is taken back out of the bag) | `Read(NodeEvent)` |
| Save record (`ResyncBlock` Save) | exactly `0x1C850` bytes; the `sItem` block (`+0x1C78C`: both bags without their first word, `0x3C` bytes each) passes the bag check. The rest is the game's own format, loaded as a save from disk is | `SaveRecordValid` |
| Resync block ids | as above (`ValidBlock`), and only from the block's authority | `sync_format.h`, `SyncSession::ApplyBlock` |
| Puppet motions (`PlayerState`, the spectator copy) | packed `(bank << 8) \| index`, bank below 16, the unit's bank loaded (`unit +0xEF4 + bank*4`) and index below its motion count (`u16 [[bank]+0x68]+6`, the check script op `0x579A90` makes); layer 1 may be `0xFFFF` (none). A bad one isn't played (logged, at most 20 times) | `RemoteMotionOk` (`coop.cpp`) |
| Weapons (`PlayerState`, the spectator copy) | 0..24 (`WeaponDataTable` `0xD90B38`); a bad one isn't set | `RemoteWeaponOk` |
| Enemy puppets | layer 0 and 1 motions as for players; a zombie's variant (`+0x6AB0`) 0..2; routine ≤ 4 (decoder) | `enemy_glue.cpp` |

Not checked: an enemy's `attr`, `sub` and mesh bits (no per-class bounds are known; they are written into the enemy's own fields only).

**Bounded state** (review finding 4): at most `kMaxBatchEnemies` (112: 8 parts of 14) remote enemies per room, and at most 8 pending hand-offs, each dropped after 5 s.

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

`BagProposal` `0x183` (12 + 12n + 16m bytes): `0x00` u8 character, `0x01` u8 count *n* (1..17), `0x02` u8 moves *m* (0..28, protocol 27), `0x03` u8 reserved, `0x04` u32 id (≠0), `0x08` u32 baseVersion, `0x0C` n × {u8 word 0..16; u8[3]; u32 old; u32 new}, then m × {u8 slot 0..6; u8 flags (`0x1` given to the bag's owner, else taken from it; `0x2` a whole slot; `0x4` a two-slot item); u16 item id; i32 count; i32 stackTo (a give onto a stack: the stack's count after the original action); i32 fillerCount (two-slot: the filler's count)}. Both the old and the new value of each word must be valid bag words.

`RoomNodes` `0x184` (8 + `0x60`n bytes; every node must pass the [record check](#validation-of-remote-values)): `0x00` u16 room (<175), `0x02` u8 reason (1 Handoff, 2 Resync, 3 Request), `0x03` u8, `0x04` u16 count, `0x06` u16, `0x08` n × {u16 slot; u16; u8[`0x5C`] node}. The entries are sorted by slot, with node `next` set to -1. The receiver frees its other nodes of that room, takes the slots off its free list and relinks the list in slot order.

`NodeEvent` `0x185` (`0x6C` bytes): `0x00` u16 room, `0x02` u16 slot, `0x04` u8 kind (1 Pickup, 2 PickupRejected, 3 Drop, 4 DropRequest, 5 Update, 6 Free), `0x05` u8, `0x06` u16 tempSlot (`0xFFFF` unless a Drop answers a DropRequest), `0x08` i32 item, `0x0C` i32 amount, `0x10` u8[`0x5C`] node (Drop/DropRequest/Update).

`PlayerRoom` `0x186` (8 bytes): `0x00` u16 room (`0xFFFF` none), `0x02` u16, `0x04` u32 seq.

`StateHashes` `0x187` (`0x2C` + 12n bytes): `0x00` u32 sentCount, `0x04` u32 recvCount, `0x08` u64 flags, `0x10` u64 bag[2], `0x20` i32 hp[2], `0x28` u16 room count, `0x2A` u16, `0x2C` n × {u16 room; u16; u64 hash}. A room missing from the list counts as empty.

`ResyncRequest` `0x188` (4 + 4n bytes): `0x00` u16 count, `0x02` u16, then n × {u8 kind; u8 index; u16 room}. Kinds: 1 Flags, 2 Bag (index = character), 3 Room, 4 Hp (index = character), 5 Save. Checked (review S1): Flags and Save have index 0 and room 0, Bag and Hp an index below 2 and room 0, Room index 0 and a room below 175; anything else makes the message malformed.

`ResyncBlock` `0x189` (8 + length bytes, up to the 512 KiB reliable limit): `0x00` u8 kind, `0x01` u8 index, `0x02` u16 room, `0x04` u32 length, `0x08` payload: an encoded `FlagFull` / `BagState` / `RoomNodes`, an i32 life, or a `0x1C850`-byte save record (exactly that size, and its bags must pass the [bag check](#validation-of-remote-values)). The block id is checked as in `ResyncRequest`.

`SyncRestart` `0x19C` (4, protocol 26): `0x00` u8 reply (0 a new session, 1 the answer; others refused), `0x01` u8[3] 0. See [desync detection](#desync-detection). The receiver starts its received count, the flags' receive seq (and on the guest the pending changes the old host had acked) and the desync streaks again. It answers a reply 0 once.

### Glue API (`SyncSession`)

```cpp
SyncSession s({.self = Player::Host /*or Guest*/, .local = Character::Rebecca,
               .enemyFlagInRoom = [](uint16_t flag) { /* records with flagA = flag in my room? */ }});
s.SetArrange(&arrangeView);           // ArrangeView over sArrange (*0xDCC010), size >= 0x24FC0
s.Start(frame, out);                  // on connect (host sends FlagFull; both send their bag)
// every frame, in this order:
s.OnLocalFrame(frame, nowMs, out);    // frame = {flags ptr, BagData[2], hp[2]}
for (msg : received) if (IsSyncMessage(msg.type)) s.OnMessage(msg.type, msg.payload, nowMs, apply, out);
apply...;                             // flags.ops (+bgmRefresh), bags, bagUndos, nodes, rooms, handoffs, hp, saveRecord, rejectedProposals (log)
for (m : out) net::SendReliable(m.type, m.payload.data(), m.payload.size());
// room change (after the old room was stored into sArrange):
for (h : s.OnLocalRoom(room, out)) if (h.snapshot && h.from == s.Self()) s.SendRoomSnapshot(h.room, out);
// local pickups/drops/node edits (hooks at 0x4DE730 / 0x4DE500):
s.LocalEvent(out, [&](RoomSync& r, Outbox& o) { r.OnLocalPickup(room, slot, item, amount, o); });
s.Rebase(frame);                      // after a load or hard resync: adopt without sending
```

`NodeOp` kinds the glue implements: RemovePickup, WriteNode, FreeNode, AllocateForPeer (owner: allocate with `0x40FB10`, then `ConfirmPeerDrop`), MoveNode, UndoPickup. `FreeList` hooks (take/release a slot) are the glue's, because the free-list format at `+0x24FA4`/`+0x24FA8` isn't known yet.

**Found in game (M2):** the free lists are singly linked through node `+0x00` (heads `+0x24FA4` below slot 1000, `+0x24FA8` from 1000, −1 = empty), and the first dynamic slot is `sArrange+0x24FAC` (the loctbl count), not 1000. A hand-off `RoomNodes` for a room the receiver has loaded only removes picked-up items (live units are stored when the room is left). Right after a join, the locfix nodes of ~37 rooms differed in record `+0x44..+0x4F` (a runtime matrix row the save record doesn't restore), so `HashRoom` leaves node `+0x4C..+0x57` out (`kNodeUnhashedBegin/End` in `state_hash.h`).

**Glue order on join (M2):** the host sends `ResyncBlock(Save)` first, then the `FlagFull` and `BagState` of `Start`. The guest's session exists from the connection and takes messages up to the save record (so `sentCount`/`recvCount` stay equal); it calls `Start` (rebase + its bag) once the record is loaded. A guest's F5 resync sends `ResyncRequest{Save}` through `LocalEvent` (counted). Shared death uses `GameOver` `0x1D5` ([combat](#messages-1)) from the M2 glue: sent when the local room phase becomes 14; the receiver calls `startGameOver`.

## Enemy and combat sync (design)

Enemies and combat for [#139](https://github.com/biorand/re0/issues/139) M5 (Plan tasks 24–28). Code: `src/loader/src/enhanced/coop/enemy_format.h` (enemy messages), `combat_format.h` (combat messages), `enemy_sync.h` (`EnemySync`, the hit routing table); test `coop_enemy_test`. Pure C++ like the state sync: the glue reads units into `EnemyState`, writes puppet targets back and calls the game's damage functions for the hits it returns. The game side is in [Co-op#enemies-static](Co-op.md#enemies-static), [Co-op#enemy-puppets-static](Co-op.md#enemy-puppets-static) and [Co-op#puppet-weapons-static](Co-op.md#puppet-weapons-static). **Wired into the game** by `enemy_glue.cpp` and checked in game: [Co-op#m5-enemies](Co-op.md#m5-enemies).

Ids **`0x1C0`-`0x1FF`**: `0x1C0`-`0x1CC` enemies, `0x1D0`-`0x1D7` combat, the rest reserved. Only the batches and `LeechPieces` are unreliable; everything else is reliable ordered.

### Rules

* **One AI owner per room**, from the [Room ownership](#room-ownership) table (the host owns a room both players are in). The owner runs the routines. On the other PC the units are **puppets**: the five routine thunks skip the AI ([Co-op#one-hook-for-every-enemys-ai-the-five-routine-thunks](Co-op.md#one-hook-for-every-enemys-ai-the-five-routine-thunks)) and `EnemySync::Sample` gives what to write.
* **States**: while the other player is in its room, the owner samples every enemy unit there (the glue's collector) at **20 Hz** (`sendIntervalMs` 50; with 16 ms frames the gaps alternate 48/64 ms) and sends `EnemyRoomBatch`. Nothing is sent while the other player is elsewhere.
* **Playback**: per enemy, the last 8 samples. The clock offset is the smallest `arrival − timeMs` seen (it creeps up 1 ms per later batch, as `StateBuffer`), and a puppet shows the owner at `now − offset − 100 ms`. Position is linear, yaw goes the short way round, and the frames of layers 0/1 are interpolated when both samples have the same motion. Past the newest sample the newest is held; samples with a `seq` at or below one already received for that enemy are dropped. In the tests (16 ms frames, 10 ms latency) puppets trail by 116 ms, and by up to 128 ms with 20% loss and 30 ms jitter.
* **Roster**: the owner sends `EnemySpawnInfo` (every unit it has in the room, corpses included, with its rolled HP/variant/pose) when the other player enters, when the set of `(net id, type)` changes (a child is created), and on `EnemySpawnRequest`. Each batch names the roster version it belongs to. A non-owner that is still behind 500 ms later asks again (at most once a second). `CompareRoster(localUnits)` lists units the owner has and this PC lacks, units this PC has that the owner lacks, and type mismatches. HP and variant come from the owner's states, so the local rolls don't matter.
* **Deaths**: the owner sends `EnemyDied` once per enemy when a sample has `life ≤ 0` or `state & 8`. The puppet gets it once in `EnemyApply::deaths` (or from the first dead batch state, whichever is first). From then on, `Sample` returns `Dying` with the death state: copy it once, then let the unit's own death routines run ([Co-op#death-on-a-puppet](Co-op.md#death-on-a-puppet)).
* **Back up after a death**: a later batch state of that enemy that is alive again ends `Dying` (the puppet is driven again, stat `revived`), and the owner re-arms its `EnemyDied`, so a second death is reported again. Seen in game: a zombie at −2 HP stood up again with 10 on the owner.
* **Kill count**: `EnemyState::lastAttacker` / `lastWeapon` (from `+0x6860` / `+0x6864`) name the killer, so the shooter's PC can count its own kill.

### Hit routing

`RouteEnemyHit(self, owner, attacker)` at the enemy's `+0x8C`, `RoutePlayerHit(self, owner, target)` at the player's `+0x88` / `0x517340`. `owner` is the PC running the enemy's AI (`EnemySync::AiOwner(room)`). The result depends only on whether this PC is the owner, so host and guest have the same table.

| Event | This PC owns the enemy's room | The other PC owns it |
|---|---|---|
| Local player hits an enemy | apply | drop; send `EnemyHit` to the owner |
| Puppet hits an enemy | drop (its PC sends `EnemyHit`) | drop |
| Something else hits an enemy (explosion, enemy) | apply | drop |
| Received `EnemyHit` (glue applies it with attacker = its puppet of the shooter) | apply | (never: see hand-off) |
| Enemy hits the local player | apply | drop (comes as `PlayerHit`) |
| Enemy hits the puppet | drop; send `PlayerHit` / `GrabEvent` to its PC | drop |
| Received `PlayerHit` / `GrabEvent` for the local character | apply (attacker = the local puppet of that enemy) | apply |

Every combination of host/guest × owner/non-owner × local/puppet target is checked in `coop_enemy_test`.

**Dedupe**: `EnemyHit` carries the sender's `seq` (from 1). The owner applies only a `seq` newer than the last one it applied and acks it in every batch (`hitAck`) and in `EnemyHandoff`. The sender keeps unacked hits (at most 64). `PlayerHit` and `GrabEvent` share one sequence and are applied once each. `ShotFired` carries a per-character counter, and the receiver replays `counter − last` events (at most 4 at a time). `OnDisconnect` resets all of them, because the peer may come back as a new process.

### Hand-off

When a room changes owner while the old owner is still in it, or leaves the room with the other player still there, **the old owner sends `EnemyHandoff`**: its last sample of every unit (collected at that moment, else the last batch) and its `hitAck`. The new owner:

1. **waits** (`RoomMode::AwaitingHandoff`, units held: `IsPuppet` stays true) until the hand-off arrives, or for 1 s. If the hand-off came before this PC learned of the room change, it was kept and is used at once;
2. returns a `Takeover`: the states to write into the units (pos, yaw, motion, life, attr, state, mesh bits, variant, pose, routine/sub/arg). Then, for each one, `ChooseTakeoverAction` gives what to do: routine 1/3 → `setAction(routine, sub, 0, arg)` (step 0 re-inits the sub on this PC); routine 2 → `setAction(1, 0, 0, 0)` (back to the decide state; not the crow, whose routine 2 is its fall); routine 0/4 or dead → nothing. After that the puppet flag is cleared;
3. applies **its own unacked hits** with a `seq` above the hand-off's `hitAck` (`Takeover::unackedHits`). Those are hits the old owner received after it stopped owning the room (counted as misrouted and dropped there). So each hit is applied exactly once, on whichever PC owned the enemy when the hit arrived;
4. without a hand-off (1 s timeout, or `OnDisconnect`), it takes over from the newest batch state per enemy and that batch's `hitAck`.

**A load while the session goes on** (Dec 2026, [Splits night 2](Co-op.md#splits-night-2-game-over-and-continue-at-the-splits-splits-5-6-and-11-in-both-roles-the-save-made-apart-15-dec-2026)). The save record builds the units in their spawn state (sh2a's Centurion: routine 0, no motion), so a guest that loads must not take its own units for the truth. A guest's **hard resync** that leaves a room whose AI it runs keeps the live states (`HoldForReload`) and puts them back on its first playable frame (`ResumeAfterReload`, a `Takeover` from those states). A guest sync that **starts** in the game (a join or rejoin) learns the host's room before its own, so in a shared room it runs (the host spectating) it waits for the host's hand-off.

| Change | Old owner | New owner |
|---|---|---|
| Host leaves the shared room | host: `EnemyHandoff`, enters its new room | guest: waits, takes over |
| Host walks into the guest's room | guest: `EnemyHandoff`, units become puppets (`EnemyApply::becamePuppets`) | host: its fresh spawns wait, take over (the guest's HP/variant/pose win) |
| Guest leaves the shared room | — | — (the host keeps it and stops sending) |
| Guest enters the host's room | — | the host sends the roster and batches at once |
| Disconnect | — | every puppet of the local room is ours at once |

### Messages

`EnemyState` (80 bytes, inside the messages below; room from the message):

| Off | Type | Field | Unit |
|---|---|---|---|
| `0x00` | u16 | slot | net id: arrange slot `+0xFF0` (0..1255), or the parent's slot for a child |
| `0x02` | u8 | childType | 0 = not a child, else the child's chara type |
| `0x03` | u8 | childIndex | index in the parent's array (Marcus `0x45`: `+0x728C` = 0, `+0x729C + i*0x10` = 1 + i; Marcus `0x41`: `+0x73AC + i*0x10` = i, 0..4) |
| `0x04` | u8 | type | chara type |
| `0x05` | u8 | flags | `0x1` hidden, `0x2` no collision (`+0x16EC` bit 0) |
| `0x06` | u8 | routine | `+0x67A4` (≤ 4) |
| `0x07` | u8 | sub | `+0x67A8` |
| `0x08` | f32[3] | pos | `+0x40` |
| `0x14` | f32 | yaw | `2·atan2(qy, qw)` of `+0x50` |
| `0x18` | u16 | motion0 | `+0x4A4` |
| `0x1A` | u16 | motion1 | `+0x5E4` (`0xFFFF` none); the Centurion (`0x3A`): its captive Rebecca's layer 0 motion (`[+0x6C98]+0x4A4`, protocol 24) |
| `0x1C` | f32 | frame0 | `+0x4EC` |
| `0x20` | f32 | frame1 | `+0x62C`; the Centurion: its captive Rebecca's layer 0 frame (`[+0x6C98]+0x4EC`) |
| `0x24` | f32 | speed | `+0x1004` |
| `0x28` | i16 | hp | `+0x1030` |
| `0x2A` | u8 | target | `+0x6B80` as a character (0 none, 1 Rebecca, 2 Billy) |
| `0x2B` | u8 | variant | `+0x6AB0` (zombie); a Marcus leech child (`0x41`): `0x01` parked (act flag `+0x67C4` = `0xFFFF`), `0x02` hidden (`+0xFC8` bit `0x2`) (protocol 24) |
| `0x2C` | u32[4] | attr | `+0x6840`, `+0x6844`, `+0x6848`, `+0x684C` |
| `0x3C` | u32 | state | `+0x6A0C & ~(0x40000 \| 0x80000 \| 0x1000000 \| 0x2000000)` (masked on write and on read) |
| `0x40` | u32[2] | meshBits | `+0x110`, `+0x114` |
| `0x48` | u32 | arg | `+0x67B0` |
| `0x4C` | u8 | pose | `+0x67C8` |
| `0x4D` | u8 | lastAttacker | `+0x6860` as a character (3 = something else) |
| `0x4E` | u16 | lastWeapon | `+0x6864` |

A state with a non-finite float, a slot ≥ `0x4E8` or a routine > 4 makes its message invalid.

`EnemyRoomBatch` **`0x1C0 + part`** (unreliable, 20 + 80n bytes): `0x00` u8 version (1), `0x01` u8 part, `0x02` u8 partCount (1..8), `0x03` u8 count (≤ 14), `0x04` u16 room, `0x06` u16 rosterVersion, `0x08` u32 seq (owner's sample number, the same in every part), `0x0C` u32 timeMs (owner's clock), `0x10` u32 hitAck, `0x14` n × `EnemyState`. **Splitting:** the largest unreliable message is 1168 bytes (1200 − packet header 24 − chunk header 8; 1172 before protocol 2), so a part holds `(1168 − 20) / 80` = **14** states. At most 8 parts (112 enemies). Enemies past that are left out and counted. **Each part has its own message id** because the unreliable channel drops a message older than the newest one *of the same type*: with one id, a reordered part 0 would be dropped as older than part 1 of the same sample.

`EnemySpawnInfo` `0x1C8` (8 + 12n): `0x00` u16 room, `0x02` u16 version, `0x04` u16 count, `0x06` u16, then n × {u16 slot; u8 childType; u8 childIndex; u8 type; u8 variant; u8 pose; u8 flags (bit 0 dead); i16 hp; u16}.

`EnemyHandoff` `0x1C9` (16 + 80n): `0x00` u16 room, `0x02` u16 count, `0x04` u32 seq, `0x08` u32 timeMs, `0x0C` u32 hitAck, `0x10` n × `EnemyState`.

`EnemyDied` `0x1CA` (88, protocol 9): `0x00` u16 room, `0x02` u16, `0x04` u32 seq (the sender's batch seq when it died), `0x08` `EnemyState` (the death sample). A death whose seq is older than the last batch received for that enemy is stale and dropped (`deathsStale`; review S10: a late `EnemyDied` killed an enemy that had revived).

`EnemySpawnRequest` `0x1CB` (4): `0x00` u16 room, `0x02` u16.

`EnemyRestart` `0x1CE` (4, protocol 26, reliable): `0x00` u32 reserved. Posted first by a new `EnemySync` (`EnemySync::Begin`). The receiver forgets the old object's newest `EnemyHit` and `PlayerHit` / `Grab` seqs, its hit ack, each puppet's batch seq and the `ShotFired` counters.

`LeechPieces` **`0x1CC`** (unreliable, 8 + 56n bytes, protocol 3; on in every session since [Co-op M7](Co-op.md#m7-leech-form-marcus-visible-game-over-split-4), off with `leech_sync=0`), owner → non-owner, about 30 Hz for each living leech-form Marcus (`0x43`) while both players are in its room: `0x00` u16 room, `0x02` u16 slot (the Marcus's arrange slot), `0x04` u8 count n (1..18), `0x05` u8, `0x06` u16, `0x08` n × {u32 state `+0x6F90 + i*4` (≤ 31); u32 flags `+0x6AB8 + i*4`; f32[12] matrix `+0x6B10 + i*0x40`, rows 0..3, x y z}. Any other count, a larger state, a non-finite float, `room = 0xFFFF` or a slot ≥ `0x4E8` makes it invalid. See [Co-op M6e](Co-op.md#m6e-leech-form-marcus-pieces-not-visible-yet).

`ShotFired` `0x1D0` (36): `0x00` u8 character, `0x01` u8 kind (1 fire = think (1, 5), 2 reload = (1, 6)), `0x02` u8 aimDir (`+0x6954`), `0x03` u8, `0x04` u16 counter, `0x06` u16 room, `0x08` u32 weapon (`+0x6950`), `0x0C` f32 aimAngle (`0x50F750`), `0x10` f32[3] pos, `0x1C` f32 yaw, `0x20` u32 timeMs. The receiver plays each one with `changeState 0x4FB2A0(think, 1, 5 | 6, 0)` on its puppet and drops the puppet's hits ([Co-op#recommendation](Co-op.md#recommendation) of Puppet weapons).

`EnemyHit` `0x1D1` (60), shooter's PC → room owner: `0x00` u32 seq, `0x04` u8 attacker (character), `0x05` u8 source (0 shot `0x5313B0`, 1 melee `0x52EF90`, 2 projectile (resolved with `getShooter 0x533900`), 3 other), `0x06` u16 room, `0x08` u16 slot + u8 childType + u8 childIndex, `0x0C` i32 level, `0x10` u32 weapon, `0x14` u32 extra1, `0x18` u32 extra2 (the `HitInfo` fields `+0x00..+0x0C`), `0x1C` u16 hitPart, `0x1E` u16, `0x20` f32[3] hitPos (relative to the enemy's pos on the shooter's PC), `0x2C` f32[3] attackerPos, `0x38` f32 attackerYaw. The owner rebuilds the 0x18-byte `HitInfo` with `attacker` = its puppet of the shooter and `skip` = 0, and calls `enemy->vtable[+0x8C](puppet, &(enemyPos + hitPos), &info)`.

`PlayerHit` `0x1D2` (56), owner → target's PC: `0x00` u32 seq, `0x04` u8 target character, `0x05` u8 enemyType, `0x06` u16 room, `0x08` net id (4), `0x0C` f32[4] hitPos, `0x1C` u32 group, `0x20` u32 index (the `0x512570` arguments), `0x24` f32[3] enemyPos, `0x30` f32 enemyYaw, `0x34` u32. The target's PC calls `+0x88(enemyPuppet, &hitPos, group, index, enemyPuppet)` on its own unit.

`GrabEvent` `0x1D3` (20), owner → target's PC: `0x00` u32 seq (the PlayerHit sequence), `0x04` u8 target, `0x05` u8 enemyType, `0x06` u16 room, `0x08` net id, `0x0C` u32 phase (the `0x517340` argument), `0x10` i16 damage (life the grab took with `setLife`), `0x12` u16. Option (a) of [Co-op#enemy--player](Co-op.md#enemy--player): the enemy stays with one owner.

`HitEffect` `0x1D6` (32), owner → other PC: an enemy's effect function replayed on the puppet. `0x0A` u8 `target` (protocol 21): the player the effect is drawn on (1 Rebecca, 2 Billy; 0 none), needed by functions 7..17 (the attack effects drawn at the target). Functions: 0..6 the owner-hit effects of `t3/coop-effects`; 7 / 8 Hunter `__PutAttackEffect` / `__PlayHitSE`, 9 Stinger, 10 Cerberus, 11 Proto-Tyrant, 12 Plague Crawler, 13 spider, 14 Marcus (attack effects), 15 Queen Leech 1's hit sound, 16 / 17 Eliminator attack effect / hit sound, 18 / 19 leech attack / crush, 20 zombie head burst (draw-only), 21 Centurion damage effect. Addresses: [Co-op, enemies](Co-op.md#enemies-attack-effects-on-both-pcs-the-infected-bats-bats-takeover-targets-grabs-rechecked-branch-t3coop-enemies-4).

`EffectSpawn` `0x1D7` (60, protocol 21), owner → other PC: a one-shot `callEffect` / `callEffectCommon` spawn inside an enemy's routine (a listed call site, the handle dropped there), replayed on the puppet: `0x00` u16 room, `0x02` net id (4), `0x06` u8 type, `0x07` u8 site (index in the joined site list, < 64), `0x08` u8 model (0 none, 1 the enemy, 2 a player), `0x09` u8 model's character, `0x0A` u8 common, `0x0B` u8 pad, `0x0C` u32 effect no, `0x10` i32 joint, `0x14` u32 provider, `0x18` f32[3] pos (relative to the enemy without a model), `0x24` f32[3] rot, `0x30` u32[2] colour (the ColorParam's first two words), `0x38` u32 flags. The other PC makes it with its puppet as the unit and provider.

`PlayerDied` `0x1D4` (12): `0x00` u8 character, `0x01` u8 cause (0 unknown, 1 enemy, 2 poison, 3 other), `0x02` u16 room, `0x04` killer net id (slot `0xFFFF` = none), `0x08` u32 frame. `GameOver` `0x1D5` (8): `0x00` u8 reason (1 a character died, 2 retry, 3 quit), `0x01` u8 character, `0x02` u16, `0x04` u32 frame.

### Glue API (`EnemySync`)

```cpp
EnemySync es({.self = Player::Host, .localCharacter = kRebecca});     // kBilly on the guest
es.SetCollector([](uint16_t room, std::vector<EnemyState>& out) { /* each enemy unit of room */ });
// room changes, both players, in the order they're learned (as SyncSession::OnLocalRoom / PlayerRoom):
es.SetRoom(Player::Host, room, nowMs, out, apply);
es.OnDisconnect(nowMs, apply);                          // connection lost: puppets become ours
// every frame:
for (msg : received) if (IsEnemyMessage(msg.type)) es.OnMessage(msg.type, msg.payload, nowMs, apply, out);
es.Update(nowMs, out, apply);                           // owner: batches, roster, deaths; new owner: hand-off timeout
apply.takeovers   -> write states, ChooseTakeoverAction -> setAction (+0xFC), clear the puppet flag, apply unackedHits
apply.becamePuppets, enemyHits (+0x8C, fromNetwork), playerHits (+0x88), grabs, deaths, shots,
      rosterChanged (CompareRoster), playerDied, gameOver
for (m : out.reliable)   net::SendReliable(m.type, ...);
for (m : out.unreliable) net::SendUnreliable(m.type, ...);
// routine thunk hook, per unit:
if (es.IsPuppet(id)) switch (es.Sample(id, nowMs, s)) { Drive: write s; Dying: copy once, run the routine; Unknown: hold }
// damage hooks:
switch (es.RouteEnemyHit(id, attacker))  { SendToOwner: es.SendEnemyHit(hit, out); return 0; Drop: return 0; ApplyLocal: original }
switch (es.RoutePlayerHit(id, target))   { SendToTarget: es.SendPlayerHit(hit, out) / SendGrab; return 0; ... }
// local weapon state machine entering (1, 5) / (1, 6):
es.SendShot(shot, out);
```

**Tests** (`coop_enemy_test`): every message round-trips, refuses truncated and padded payloads, NaN, bad slots and routines; batch splitting for 0..130 enemies (each part ≤ 1168 bytes and accepted by `Connection::QueueUnreliable`); the routing table; interpolation (lerp, yaw across ±π, frame only within one motion, hold, stale samples, offset creep); two peers over `net::Connection` with 0% and 20% loss + 30 ms jitter: 30 enemies (3 parts) followed within 116–128 ms, HP/variant from the owner, roster compare, guest hits applied once and acked, PlayerHit/Grab once, 5 shots replayed, a kill reported once; a spawn mismatch (missing, extra, other type) and a child created later; the host leaving mid-fight with a hit in flight (applied once, the guest takes over from the hand-off); the host walking into the guest's room (waits, takes over, the guest's rolls win, the guest's units become puppets); the hand-off timeout, a hand-off received early, and a disconnect.

**In the game** (`enemy_glue.cpp`, [Co-op#m5-enemies](Co-op.md#m5-enemies)): the glue calls `SetRoom(self, kNoRoom)` when a door or warp *starts*, so the old owner's `EnemyHandoff` carries the units as they were and arrives before the new owner's 1 s wait ends. On the owner, a `PlayerHit` on the puppet is also applied to the puppet itself (HP and think state put back at once), because an enemy's grab only proceeds when `+0x88` accepts it; the grab's phases and the life it takes are read from the puppet each frame (`+0x69CC`, HP) and sent as `GrabEvent`. `ShotFired` is sent when the local think enters `(1, 5)`/`(1, 6)` or its step goes back to 0 there.

**Open:** whether the glue can tell the puppet's projectile (chara `0x72`) from the local one's at `+0x8C` before the shooter is set; the sub numbers of attack/grab subs per class (a takeover mid-grab restarts the sub rather than going to sub 0); what the leech's grab release `0x49A6D0` does on a puppet leech.

## Story sync (design)

Room scripts, cutscenes, story splits and game over for [#139](https://github.com/biorand/re0/issues/139) M6 (Plan tasks 31–36). Code: `src/loader/src/enhanced/coop/story_format.h` (messages), `story_sync.h` (`TriggerAuthority`, `EventBarrier`, `SplitPolicy` + the split table, `GameOverPolicy`, and `StorySync`, which holds all four); test `coop_story_test`. It's pure C++ like the state sync. The glue hooks the trigger start, the event ops and the split ops, asks what to do, and does it. The game side is in [Co-op#story-hooks-static](Co-op.md#story-hooks-static), and the splits are in [Billy and Rebecca Splits](Billy-and-Rebecca-Splits.md) (see its [Co-op policy](Billy-and-Rebecca-Splits.md#8-co-op-policy) table). Wired into the game by `story_glue.cpp`; what ran in game is in [Co-op#m6-story](Co-op.md#m6-story).

Ids **`0x200`-`0x23F`**, all on the reliable ordered channel. Game over reuses `PlayerDied` / `GameOver` (`0x1D4`/`0x1D5`, [combat](#messages-1)).

### Room scripts (`TriggerAuthority`)

Each PC scans its own player's room (`0x568270`) and treats its own character as "controlled". The glue hooks **`0x57F800(room, index, type)`**, and asks only when `0x57F840` says the trigger isn't running yet. The trigger's class comes from its condition type (`ClassifyTrigger`, a table) and its subject (`+0x0C`). `TriggerConfig::overrides` can set the class of a single `(room, index)`.

| Class | Condition types | Decision |
|---|---|---|
| Local | 18 room load, 35 camera cut, 36 post-door | Every PC runs its own copy and nothing is sent. A player who walks into a room the other player is already in still needs the room set up. |
| Action | 1 action, 2 examine, 8 item use, 30 hookshot, 31 door | Runs on the presser's PC, which sends `TriggerFired`. |
| PlayerAuto | 6 camera cut p1 active (`0x564620`: scene `+0x10`, the controlling player's camera; not the entry); 4/5 with subject `0x20000` (controlled) | Runs on the PC of the player it is about, which sends `TriggerFired`. |
| RoomAuto | all other types (12 the room's p1-th enemy is dead (`0x564D00`), 11 flags, 14/15 either character, 25 enemies, 26/27/34/40 objects, 10/17 pickups, 37, partner-subject 4/5, …) | Runs on the **room owner** ([Room ownership](#room-ownership)), which sends `TriggerFired`. The other PC returns 0 (Suppress). |
| PartnerOnly (M6c, class 4) | per trigger (`kBuiltInTriggerClasses`): tr00 T4 | The script only places or poses the AI partner (subject `0x30000`), which in co-op is the other player. While connected it runs on **neither** PC and is never sent; offline it runs. |

**In game** (corrections from M6): an **Action** trigger of a playing peer is not replayed (`ActionNotReplayed`, `TriggerConfig::replayActions = false`): a door or an examine would walk this player through the door or show the message here; its effects come by state sync. A **passive** PC (`SetPassive`, the spectator) starts no non-Local trigger of its own and replays every class. An automatic trigger whose condition stays true is started by the game every frame (the script exits at once); it's sent once per dedupe window, not every frame. **M6c:** each restart within the window renews the record, so such a trigger is sent once per streak, and again only after its condition was false for a whole window (tr00 T3 after the brake split used to be sent every second). In a replayed script, `item_get` / `item_sub` / `Sub_GetItem` / `ItemPut` are skipped: the item arrives with the shared bags.

**Replay:** a PC that receives `TriggerFired` while its player is in that room runs it once: `Replay` → the glue calls `0x57F800` through the hook, and the hook answers `RunLocal` once without sending anything. An armed replay expires after one frame. The receiver ignores it if its player is elsewhere (state sync carries the effects), if the `seq` is old, or if it ran the same `(room, index)` itself within the **dedupe window (1 s)**. In that last case both PCs fired it at once (both walked into the zone, or an ownership race), so each runs it once. While a replay of `(room, index)` is recent, the local scanner's own hit on it is suppressed, and that restart renews the record (the streak stays the peer's). **Waiting for the room** (`ReplayQueue`): the message can arrive while this PC is still in the door or room load into that room (its player's room is the new one ~0.7 s into a door; a door takes ~8.3 s, ~1.4 s with door skip, which is per PC). The replay waits for as long as this player is in that room, playable or not (up to 60 s), runs on the first playable frame there, and is dropped only after 5 s in another room. Meanwhile the glue calls `KeepReplay` every frame, as it does while the replayed script runs, so the record doesn't expire and the scanner doesn't start the trigger as its own run once the room is playable. `KeepRunning` (every running trigger thread, every frame) keeps a trigger's records recent while it runs: a restart right after a long run is a repeat of it, not a new run ([Co-op#mixed-door-skip-a-story-trigger-during-the-other-players-door-load](Co-op.md#mixed-door-skip-a-story-trigger-during-the-other-players-door-load)). **Ordering:** after a `Replay`, the glue applies the rest of that frame's received messages in the next frame. The flag changes the peer's run made come after `TriggerFired` on the ordered channel, and the replayed script must start before them, or it would take different branches.

### Cutscenes (`EventBarrier`)

The host coordinates. Per kind (`PolicyOf`): **Demo** and **Movie** hold both PCs, pull the other player in, and have an end barrier. **AfterDemo** is a sync point: both PCs hold, they're released together, and there's no end phase. **EventExec** isn't held and sends nothing, because replayed triggers already run it on both PCs.

1. A script reaches `Demo_Start` / `PlayMovie`. The glue calls `OnLocalOp` at the handler entry, but only while the thread's step (`+0x38`) is 0. **Hold** → return 0, and the op runs again next frame. On the host this creates the event: a serial, then `EventStart`. On the guest it sends a proposal (`EventStart` with serial 0), and the host answers with the event. If both scripts reach the same op at once (same room, id and script position), the guest's proposal joins the host's event.
2. **Pull:** if the other player isn't in the event's room, the host sends `PullRequest(room, pos, yaw)` to the guest, or pulls itself (`apply.pulls`). The glue warps with `sDoorLoad::request`.
3. **Ready:** a PC is ready when its own script is held at the op (`Script`), or when it has been in the room, **playable**, for `directGraceMs` (500 ms) without one (`Direct`). Playable is the glue's `SetLocalPlayable` (a frame in phase Main): not during a door or room load into the room, where the player's room is already the new one; a frame that isn't playable starts the grace again. A released `Direct` playback starts on a playable frame. The grace is `scriptGraceMs` (5 s) if this PC ran or replayed the event's trigger, because its script copy should arrive. The guest sends `EventReady`.
4. **Start:** once both PCs are ready, the host sends `EventRelease(Start)` and applies it at the same moment. A held script gets `Run` on its next call. A `Direct` PC gets `apply.playDirect`, and the glue plays the demo or movie itself. If its script reaches the op later, it gets `SkipOp` (return 1 without the original). A PC that was released before it was ready doesn't play the event: it gets `SkipOp`, and the guest sends `EventDone(skipped)`. **Start timeout** 30 s: the host releases without the guest (`timedOut`). The host's own readiness has the same deadline (review S2): when the guest is ready and the host never is (an event the guest started that the host's script never reaches), the host releases Start after 30 s anyway (`hostStartTimeouts`); before, both waited forever. Readiness times are wrap-safe: the time in the room counts from the later of entering the room and the event's creation, taken as the smaller of the two elapsed times (review S11: `max()` of two tick values picked the wrong one across the 32-bit clock's wrap).
5. **Skip:** `VoteSkip`, then `SkipVote`. In game the vote is keyboard Esc during a Demo/Movie this PC plays; the game doesn't see that Esc, and on `EventRelease(Skip)` each PC presses Esc itself ([Co-op#m6-story](Co-op.md#m6-story)). Both votes → `EventRelease(Skip)`. A host vote alone passes after `skipTimeoutMs` (5 s; 0 = both must vote). A guest vote alone never forces a skip. `apply.peerVotes` is for the UI.
6. **End:** when the op (or the direct playback) finishes, the glue calls `OnLocalEnd`, and while it returns true the player stays paused. The guest sends `EventDone`. Once both are done, the host sends `EventRelease(End)`. **End timeout** 15 s.
7. **Disconnect:** `EventRelease(Cancel)` locally. Every hold is freed, and from then on everything runs as single-player.

**Two events at once in different rooms:** the host runs one at a time. A guest proposal that arrives while an event is on waits in one slot. A player whose own script is held at another event in another room is **excused**: it isn't pulled and isn't waited for, so it misses the first event. Its own event runs next and pulls the other player. `ShouldHold()` is true while an event waits to start, while this PC waits at the end, or while a local op waits for its turn.

### Story splits (`SplitPolicy`)

`SplitTable()` is data, one row per story op. Each row has the split, the room, the trigger (or any), the op, the co-op action, the role of each character after the op (Play / Spectate / Wait), what ends a spectate, and a note. Rows for a specific `(room, trigger)` come first, then `(room, any)`, then generic rows for any room. The rows are listed in [Billy and Rebecca Splits#8-co-op-policy](Billy-and-Rebecca-Splits.md#8-co-op-policy). `OnLocalOp(room, trigger, op, getFlag, pos, yaw)` returns an outcome:

| Action | Op | What the glue does |
|---|---|---|
| KeepOwn | `CharChange`, `CharChange2` | Skips the op: each PC keeps its own character. If the row **forces** a character (for example `dm0b` T5 → Rebecca, whose door goes into the vent), the other character's PC ends its copy of the script there (`endScript`). |
| Skip | `TraceOff`, `TraceOn`, `SubPause`, `SubContinue` | Skips the op. Two human players have no AI partner to leave behind or call. |
| PullOther | `SubMove` | Skips the op, because the partner is the other player's own character. If the other player isn't in the room, sends `PullRequest` (reason Split) to its PC. |
| BothPresent | `SubAreaCheck`, `TraceCheck` | `result` = 1 when both players are in the room. |
| NotFollowing | `TraceCheck` (except tr02 T1, BothPresent) | `result` = 0: the other player never follows this PC's player through a door. Never sent (no roles change), so no protocol bump. |
| SpectateBegin | `SubDelete`, new game | The spectator's character is out of play. On the PC that keeps playing, the op runs (it deletes the spectator's puppet). On the spectator's PC it must not run (it would delete the other player's puppet); the glue hides the local character instead. `SpectatorWarp()` gives the room to follow the other player into. |
| SpectateEnd | `TraceOn` at a rejoin | The spectator plays again. Its PC is already in the room, because it was following. |
| HostTimer | `TimeAttack`, `TimeAttackEnd` | For now the op runs on each PC. **TODO:** host-owned timers. |
| EndBoth | `GameOver` | The op runs, and the glue calls `GameOverPolicy::OnLocalGameOverOp`. |

Roles are absolute values. Whichever PC runs a role-changing op sends `SplitDirective(Apply)` with the new roles, so a repeat does no harm. The host sends `SplitDirective(State)` on connect. `FromFlags(getFlag)` rebuilds the roles after a load from flags 98, 121/109/113/108, 178/177, 192/197 and 217/258.

**Spectating** (the cable car problem): from `ch03` T2 (`SubDelete`) to `pl0f` T4, Billy (and his bag) is out of the story while Rebecca goes through `ch05`, `ch0c`, `bt00`..`bt04` and `pl00`..`pl0f`. The Billy player **spectates** for that whole stretch: its PC follows Rebecca room by room and watches her puppet. It plays again at `pl0f` T4 (`TraceOn`, roles Play/Play). The same state covers the start of the game (Billy until `tr0f` T4), the Centurion cage (Rebecca from `sh1d` T15 to T9) and the basement fall (Rebecca from `dm02` T5 to `dm05` T5).

### Game over (`GameOverPolicy`)

Either player dying ends the game for both. `OnLocalDeath` sends `PlayerDied` and `GameOver(PlayerDied, character)`. The other PC gets `StartGameOver` once, and a second death in the same frame does nothing. A script `GameOver` op (for example the basement `Alone` timer) sends `GameOver(PlayerDied, 0)`. On the game over screen the **host's** retry or quit is final, and the guest follows. The guest's own choice reaches the host as `PeerChoice`. After a retry load, call `Reset()`. **TODO:** the host owns the `TimeAttack` timers (brake 3:30, basement 5:00, `pl18` 5:00). Until then each PC runs its own timer, and whichever PC's timer runs out first ends the game.

### Messages

`TriggerFired` `0x200` (16): `0x00` u32 seq (from 1), `0x04` u16 room, `0x06` u8 index, `0x07` u8 type (<45), `0x08` u8 who (Player), `0x09` u8 class (1 Action, 2 PlayerAuto, 3 RoomAuto; Local is never sent), `0x0A` u16, `0x0C` u32 subject (`+0x0C`).

`EventStart` `0x201` (40): `0x00` u32 serial (host's, from 1; 0 = guest proposal), `0x04` u32 proposal (≠0), `0x08` u8 kind (1 Demo, 2 Movie, 3 EventExec, 4 AfterDemo), `0x09` u8 proposer, `0x0A` u16 room, `0x0C` u32 id, `0x10` u32 scriptPos, `0x14` u16 triggerRoom (`0xFFFF` unknown), `0x16` u8 triggerIndex, `0x17` u8 ordinal (M6b: the event op's number in its trigger's run, 1 = first, 0 unknown), `0x18` f32[3] pos, `0x24` f32 yaw (where a pulled player arrives). **Event key:** kind + room, then, when both sides know the trigger and an ordinal, the same trigger and the same ordinal; else id + scriptPos. A script that branches by character (`PlayerCheck`) reaches another op on each PC (ch03 T6: Demo 82 for Rebecca, 81 for Billy), and with this key each PC plays its own in one event. The played-memory (`SkipOp`) uses the same key, so the next event op of the same run (ordinal + 1) is a new event.

`EventReady` `0x202` (8): `0x00` u32 serial, `0x04` u8 who, `0x05` u8 mode (1 Script, 2 Direct), `0x06` u16 room. `EventDone` `0x203` (8): `0x00` u32 serial, `0x04` u8 who, `0x05` u8 skipped, `0x06` u16. `SkipVote` `0x204` (8): `0x00` u32 serial, `0x04` u8 who, `0x05` u8 vote (1 skip, 0 withdraw), `0x06` u16.

`PullRequest` `0x205` (24): `0x00` u32 serial (0 for a split), `0x04` u16 room, `0x06` u8 entry (`0xFF`: use pos), `0x07` u8 reason (1 Event, 2 Split), `0x08` f32[3] pos, `0x14` f32 yaw. The guest accepts an event pull only for its current event. Split pulls go either way.

`EventRelease` `0x206` (8): `0x00` u32 serial, `0x04` u8 phase (1 Start, 2 End, 3 Skip, 4 Cancel), `0x05` u8 flags (bit 0: timed out), `0x06` u16.

`SplitDirective` `0x207` (16): `0x00` u32 seq, `0x04` u8 split (0–11, 20 PuzzleTraceOff, 21 CoopGate), `0x05` u8 op (SplitOp), `0x06` u16 room, `0x08` u8 trigger, `0x09` u8 action (CoopAction), `0x0A` u8 Rebecca's role, `0x0B` u8 Billy's role (0 unchanged, 1 Play, 2 Spectate, 3 Wait), `0x0C` u8 phase (1 Apply, 2 State), `0x0D` u8 endsAt (split), `0x0E` u16.

`ChoiceResult` `0x208` (8, M6c): `0x00` u16 room, `0x02` u8 trigger, `0x03` u8 0, `0x04` i32 answer (0–15: the row chosen, 1-based; 0 cancelled). Sent by the PC whose player answers (`ChoiceAuthority`; M6c: host → guest only). Since `fddca1b` that is the PC that ran the trigger, and only a replay of the other player's run waits for the answer; since M8 a choice in an automatic trigger (PlayerAuto, RoomAuto) is answered by the room's owner, because both PCs can start it as their own run in the same frame (tr00 T3). The other PC's copy of the script takes the answer. The guest keeps at most 16 answers, each for 120 s; a disconnect drops them and each PC decides again.

`TimerState` `0x209` (16, M8, host → guest): `0x00` u32 seq (from 1), `0x04` u32 ackOp (the last `TimerOp` seq applied), `0x08` f32 ticks (−1.0 stopped, else 0..108000), `0x0C` u8 flags (1 running, 2 ticking, 4 expired), `0x0D` u8 mode (`+0x64`), `0x0E` u16 0. Running ⇔ ticks ≥ 0, and a stopped timer isn't ticking. Sent when the host's timer starts, stops, changes mode or jumps up, and every 200 ms while it runs. The guest drops a state older than the last one, and follows none until its last op is acked (at most 2 s). See [Co-op#shared-countdown-timer-timersync-protocol-4](Co-op.md#shared-countdown-timer-timersync-protocol-4).

`TimerOp` `0x20A` (12, M8, guest → host): `0x00` u32 seq (from 1), `0x04` u8 kind (1 Start, 2 End), `0x05` u8 mode, `0x06` u16 0, `0x08` i32 ticks (Start: 1..108000; End: 0, mode 0). A `TimeAttack` / `TimeAttackEnd` the guest's script ran (its own run or a replay). The host applies it as the op would (a Start only when its timer is stopped), and acks it with `ackOp`. A seq at or below the last one is ignored.

`ItemFetch` `0x20D` (8, protocol 25): `0x00` u16 room, `0x02` u8 trigger, `0x03` u8 0, `0x04` u16 item (1..255), `0x06` i16 count (> 0). Sent by the PC whose own run reached `Sub_ReadyGet` after its skipped `CharChange2` (pl0c T4/T5, pl14 T4: the script's character is the other player's), with the other player in the room. The receiver opens the item screen on its own player for that item; its `Sub_GetResult` goes back as a `ChoiceResult` `0x208` for the same (room, trigger), which the sender's `Sub_GetResult` takes.

`StoryRestart` `0x20E` (4, protocol 26): `0x00` u32 reserved. Posted first by `StorySync::SetConnected(true)` (a new story session, or a connection again). The receiver forgets the old one's `TriggerFired` and `SplitDirective` seqs, and the host its `TimerOp` ack (the guest its `TimerState` seq).

A message is refused if it is truncated, padded, has a non-finite float, a bad room, kind, player, role or action, or a zero seq/serial.

### Glue API (`StorySync`)

```cpp
StorySync story({.self = Player::Host, .localCharacter = kRebecca});   // guest: Player::Guest, kBilly
story.SetConnected(true, out, apply);                // host sends its split state; false frees every hold
story.Splits().FromFlags(getFlag);                   // new game / after a load
story.SetRoom(Player::Host, room, nowMs);            // both players, as SyncSession / EnemySync
story.SetLocalPlayable(playableThisFrame, nowMs);    // every frame: not in a door or room load (Direct readiness)
// 0x57F800 hook (trigger not running):
switch (story.Triggers().OnLocalTrigger(room, i, type, trigger->subject, nowMs, out)) { Suppress: return 0; default: original }
// Demo_Start 0x571890 / PlayMovie 0x56E180 entry, step 0:
switch (story.Barrier().OnLocalOp({kind, id, room, scriptPos, trigRoom, trigIndex, pos, yaw}, nowMs, out))
    { Hold: return 0; SkipOp: return 1; Run: original }
if (eventFinishedHere && story.Barrier().OnLocalEnd(nowMs, out)) keepPlayerPaused();
story.Barrier().VoteSkip(true, nowMs, out);          // skip button during an event
// split ops (CharChange2 0x5697D0, TraceOff 0x569E80, SubMove 0x56AE20, SubDelete 0x56FDD0, SubAreaCheck 0x569DA0, ...):
SplitOutcome o = story.Splits().OnLocalOp(room, trigger, op, getFlag, pos, yaw, out);
    // !o.runOriginal: return done without it; o.endScript: end the thread; o.result >= 0: the op's value
// local death (0x5ADCA0 for the local unit): story.GameOver().OnLocalDeath(cause, killer, frame, out);
// EnemyApply::playerDied / gameOver: story.GameOver().OnRemoteDied(d) / OnRemoteGameOver(g) -> StartGameOver / Retry / Quit
// every frame:
for (msg : received) if (IsStoryMessage(msg.type)) story.OnMessage(msg.type, data, size, nowMs, out, apply);
story.Update(nowMs, out, apply);
apply.replays     -> ReplayQueue: 0x57F800 on the first playable frame in the room (then the rest of the received
                     messages next frame); Triggers().KeepReplay while queued or running, KeepRunning per running thread
apply.pulls       -> sDoorLoad::request(room / pos)
apply.playDirect  -> play the demo / movie without a script
apply.releases    -> Skip: skip the playback; Cancel: drop the event
apply.directives, apply.spectatorWarp, apply.peerVotes
```

**Tests** (`coop_story_test`): every message round-trips and refuses truncated and padded payloads, NaN, and bad rooms, kinds, players, roles and seqs. The class table. Two peers over a simulated ordered link (40 ms): a Local trigger on both; an Action trigger from each side replayed once (through the hook, with nothing sent); a RoomAuto trigger suppressed on the non-owner and replayed; the guest's own room; a PlayerAuto trigger fired on both at once (no replays); an ownership race, a duplicate seq, an override, replay expiry, disconnect; `ReplayQueue` (kept through a 7 s load across the clock's wrap, dropped after 5 s elsewhere or a 60 s load), `KeepReplay` / `KeepRunning` (no own run after a replay or a 9 s run). The barrier with one PC in a door load (no release and no direct playback until it is playable and its replayed script reaches the op; `Direct` readiness counts from playable). The barrier with both players in the room (both scripts, released one frame apart, the host waits at the end); crossing proposals (one event); a pull of the guest (the guest plays directly, and its late script copy gets SkipOp); a guest movie that pulls the host; skip by both votes, a guest vote alone (never skips), the host deciding after the timeout, `skipTimeoutMs` 0; start and end timeouts; disconnect before the start and during the end barrier; two events in two rooms (no deadlock, no timeout). The split table: every story split 1–11 has rows, every spectate has an end, and lookups by `(room, trigger)`, `(room, any)` and generic. The policy: the cable car (`CharChange2` ends the Billy PC's copy, `SubDelete` runs only on the Rebecca PC, the spectator follows her, the rejoin in `pl0f`), the brake roles swapped by Flag 109, `SubMove` pulls, `SubAreaCheck`, directives, `FromFlags`. Game over: a death, both dying at once, retry and quit choices, the script op, offline.

**Open questions, answered in game (M6, Jan 28 2025):**

| Question | Answer |
|---|---|
| Does a script started by `0x57F800` run its first ops inside that call (making the replay ordering rule unnecessary)? | **No, the rule is needed.** The thread only runs from the next script pass. In the first version the replayed script exited at its flag gate: the host's flag changes, sent after `TriggerFired`, had already been applied by the shared state. Now a received trigger waits until this PC's room is playable, and the shared-state inbox waits while replays are pending. |
| Can a demo be played without its script (`playDirect`)? | **Yes, with the original handler on a private thread**: a `0x88`-byte thread whose script is `00 <op> <id hi> <id lo>` (`Demo_Start` 0xE3 / `PlayMovie` 0xB7, big-endian id), stepped once per playable frame until it returns 1. Calling `0x549720` + `requestPhase(10)` by hand isn't needed. The handler only finishes after the demo phase, because scripts run in phase Main only. **But** a demo's script often does more than the op (tr08 T11: `PlayerEquip`, the partner's unit), and a PC that played Demo 2 directly asserted later (`ResourcePtr.h:181`). |
| A safe way to end a script thread (`endScript`)? | Clearing the thread's active byte (`+0`, which `0x57F6F0` checks when it looks for a free slot) and returning 0. **Untested**: no forcing `CharChange2` was reached. |
| `SubMove` | Must **run** when a partner unit exists: at the tr0f join it brings Billy's unit into the room for the first time. Skipping it left no partner. The network moves the puppet from the next frame on. |
| The Local class for types 12/36 | **Type 12 isn't room setup**: it's "the room's p1-th enemy record is dead" (`0x564D00`), shared state, so it's RoomAuto now (tr0f T05: Marcus dead → Billy joins). Type 6 is "camera cut p1 active", not the entry. Types 4 and 14 are level-triggered ("is in the zone"). 18/35/36 stay Local. |
| Still open | Whether `SubDelete` clears Billy's bag in `sItem` and how it comes back at `pl0f`; ~~where a spectator's character is put at a later rejoin (the basement: Rebecca in `dm05`)~~ (split 8 played in [Co-op M8](Co-op.md#split-8-dm05-t5-basement-rescue)); ~~the `pl18` valves on Rebecca's PC~~ ([M10](Co-op.md#the-valves-8089489-ac0cd18)); ~~`CharChange2` in `pl18` T2 (not forcing Billy)~~ (KeepOwn on both PCs, [M9](Co-op.md#split-11-pl20-t4--pl18-t2-the-queen-leech-partly-working), [M10](Co-op.md#m10-the-queen-leech-the-pl18-valves-and-the-ending-spectator-hand-off)). ~~Splits 3–11 haven't run in game yet.~~ (all ran by [M9](Co-op.md#m9-splits-5-6-7-and-11-timer-edge-cases-saving)) |

**Open before M6 (kept for reference):** whether a script started by `0x57F800` runs its first ops inside that call (if it does, the replay ordering rule isn't needed); whether a demo can be played without its script (`0x549720(demo)` + `requestPhase(10)`) for `playDirect`; a safe way to end a script thread for `endScript`; whether `SubDelete` clears Billy's bag in `sItem`, and how the bag comes back at `pl0f`; where a spectator's character is put when it plays again (the basement: Rebecca in `dm05`); whether the 4 valves in `pl18` fire for Rebecca's PC (they're the AI partner's job in single-player); the Local class for types 12/36 (do any of them change shared state?); `CharChange2` in `pl18` T2 isn't marked as forcing Billy, so both PCs continue the script. Is that safe with room-local flags?
