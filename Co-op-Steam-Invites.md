# Co-op: Steam invites (Option A)

Research for joining a co-op game through a Steam invite ([Co-op](Co-op.md), [Co-op Network](Co-op-Network.md)). The host invites a friend; the friend's game either starts with a connect string or gets a join callback; the guest's title menu is locked while the link is up; a host already in a game freezes behind the game's own status box while its game is sent to the guest; a guest already in a game gets a Yes/No box first.

**Status: built (#176, branch `t3/coop-steam-invite`; inviting from the friends list and the invite dialog on `t3/coop-invite-dialog`; the fixes from the first two-PC test on `t3/coop-invite-feedback`, [M19](#m19-closing-the-game-the-sessions-end-load-game-in-step-the-start-caption)) and tested in game over UDP on one PC; the user reported that the two-account Steam test (two PCs, two Steam accounts) worked on the night of 14 Dec 2026.** How a friend gets invited: [Inviting](#inviting-the-friends-list-and-the-invite-dialog). Sections 1-4 below are the static research it started from; [Implementation](#implementation-176) is what was built and what the game showed. Which steps of the [two-account checklist](#two-account-checklist-worked-14-dec-2026) were seen wasn't recorded. Research sources: the Jan 28 2025 `re0hd.exe` (packed SHA-256 `67418c3a…bc14b`, unpacked with Steamless 3.1.0.5, Ghidra 12.2 headless and capstone scripts), the game's `steam_api.dll` (FileVersion `02.19.34.93`), the message archives `nativePC\arc\message\msg_<lang>.arc`, the public Steamworks SDK 1.29 headers (`isteamfriends.h`, `isteammatchmaking.h`, `isteamutils.h`, `steam_api.h` from the [rlabrecque/SteamworksSDK](https://github.com/rlabrecque/SteamworksSDK) mirror) and the Steamworks documentation pages read in Dec 2026. Lines marked *(inferred)* are reasoning from the code, not something the code says directly.

## Summary

| Question | Answer |
|---|---|
| The status box | `sDialog` (`*0xDCBEA0`) owns one `uGUIDialog` (layout `ui\14_dialog\dialog`). `sDialog::open(group, msgId, type, seconds, priority, flag)` = `0x5A77F0` (`__thiscall`, `ret 0x18`). Type 1 is the status box (no buttons, no input), 2 Yes/No, 3 OK. Close `0x5A7130`, result `0x5A74D0`. The text is message `msgId` of message group `group` (a `.gmd` in `msg_<lang>.arc`). |
| During gameplay? | **Yes.** The save screen uses it in game, and so does the script op `0x12E mes_dialog`. The box runs on move line 30, which neither the pause menu (mode 6) nor the full freeze (mode 3) stops. |
| Does it block input or pause? | **No.** The box only reads the pad. Callers freeze the game themselves: `mes_dialog` pushes the message room phase, and the "profile changed" error sets game-state flag `0x8000`. |
| Our own text | Hook `rGUIMessage::getMessage` (`0x887090`), or patch the `.gmd`. Group `0x11` (`hd_saveload`) messages 6–11 and 23–26 are the placeholder `HARDUMMY` in all eight languages and no code opens them. |
| Yes/No | **Yes:** `sDialog::openYesNo(group, msgId, defaultNo, priority, flag)` = `0x5A78F0` (`ret 0x14`). Poll `0x5A74D0`: 0 = waiting, 1 = Yes (left button), 2 = No, 3 = replaced by another request, 4 = nothing open. "Create save data?" is `openYesNo(0x11, 1, 0, 0, 1)`. |
| Freezing | The game already has a full freeze, used by the "profile changed" error (`sAccountManager`, `0x4021E0`). Game-state flag `0x8000` makes `sGamePause` turn on pause mode 3, which stops every move line except 30. `sAccountManager +0x28 == 2` makes `sRoomControl::move` skip the room phase (scripts, triggers, the TimeAttack countdown). Play time stops on game-state flag `0x10`. The pause menu is a different mode (6), and it stops play time and room control too. |
| Title menu | Main menu = title state 0x20 (`0x5ED690`). Cursor `+0x288`: 0 Load Game → state 0x23, 1 New Game → state 0x21. Refusing them is a check in the title update hook, which co-op already has. The attract movies start when the 15 s idle timer of state 7 (*Press any key*) runs out (cTimer at `title +0x28C`). Its own pause bit (`title +0x29C` bit `0x4`) stops it. Greying the items out is not solved. |
| Steam | The DLL matches SDK 1.29: `SteamFriends014`, `SteamMatchMaking009`, `SteamUtils007`. The vtable indices are in the tables below. Call results use the same `CCallbackBase` as callbacks; the game itself does this (`0x7121B0`). **The game registers `GameLobbyJoinRequested_t` (333) and `LobbyDataUpdate_t` (505) itself** (an MT Framework lobby helper). It doesn't register `GameRichPresenceJoinRequested_t` (337) or `GameOverlayActivated_t` (331), and doesn't set rich presence. |
| Invite-only (updated) | **Seen in Steam's own UI** ([Inviting](#inviting-the-friends-list-and-the-invite-dialog)): the friends list offers a game invite only for a persona lobby, `connect_private` or `connect`; a private lobby alone gets none. We set `connect_private` (*Invite to Play*, invite-only), never `connect`. The original research: **Documented:** `InviteUserToGame(friend, connect)` needs neither a lobby nor the `connect` key, and the friend gets the string on the command line or in callback 337. The `connect` rich presence key enables *Join Game* for **every** friend. A `k_ELobbyTypePrivate` lobby can only be joined by invite. **Not documented:** what makes the friends list's own *Invite to Game* entry appear. *(inferred)* Steam shows it when the inviter is in a lobby (it invites to the lobby) or has `connect` set. Recommendation: no `connect` key; either our own friend picker + `InviteUserToGame`, or a private lobby + `ActivateGameOverlayInviteDialog`. See [Invites](#invites-connect-string-or-lobby). |

## Implementation (#176)

Loader files (in `src/loader/src/enhanced/coop/`): `invite.h` (pure logic, `coop_invite_test`), `lobby.h/.cpp` (the Steam and local lobby backends, callback 333), `invite_glue.cpp` (boxes, the freeze, going live), with hooks in `sync_glue.cpp` (the title, the join record) and `config.cpp` (the runtime session).

### Setup

Invites need no setup: they are on in every game without `--host` / `--join` on its command line, which stays **single-player until someone joins**: no co-op hook is installed before then, only the lobby. A session from the command line (`--host` / `--join`, [Co-op Network#settings](Co-op-Network.md#settings)) turns invites off. The keys below are developer and test switches in the `[coop]` section of `<game>\enhanced-debug.ini`; a player never sets them. They don't turn co-op on, and a `[coop]` section also lets a second game run on the same PC (the local test lobby).

| Key (`enhanced-debug.ini [coop]`) | Default | |
|---|---|---|
| `invites` | `1` | `0`: no lobby; invites are ignored |
| `lobby` | `steam` | `steam`: a private Steam lobby. `local`: tests on one PC (files in `lobby_dir`, UDP on 127.0.0.1, bot CoopTest 9 stands in for an invite) |
| `lobby_dir` | `%TEMP%\re0-enhanced-lobbies` | `local` only |
| `lobby_port` | `27350` | `local` only: the UDP port a host listens on |

| `lobby_invite_only` | `0` | `local` only: `1` = entering needs a lobby invite, like a private Steam lobby (tests the knock) |
| `invite_presence` | `1` | `0` (tests): never write rich presence (`connect_private`, `enhanced_knock`). A second game on the same Steam account would otherwise overwrite or clear the first one's |

### Flow

1. **Every player** opens a private lobby of two at start (`CreateLobby(k_ELobbyTypePrivate = 0, 2)`), the inviter's own. It waits for `ISteamUser::BLoggedOn` (checked once a second): an offline client answers `EResult 3` at once. Lobby data: `enhanced_coop=1`, `host=<SteamID64>`, `loader=<LoaderVersionText, dll-xxxxxxxx>`, `protocol=8` (M19; 7 before). The log reads the data back once (`read back: marker 1, host us, loader ours, protocol 8; owner us, members 1 of 2`). Never public or friends-visible.
2. **Inviting**: the friends list's *Invite to Play* (our rich presence `connect_private`). There is no invite key or menu entry in the game (the F6 key and the F5 menu's entry were removed on 15 Dec 2026); only the bot opens Steam's invite dialog. See [Inviting](#inviting-the-friends-list-and-the-invite-dialog).
3. **The friend accepts**: with the game closed, Steam starts it with `+connect_lobby <id>` (parsed from `GetCommandLineW` at start; *Invite to Play* puts our `connect_private` string, the same text, on the command line); with it running, callback 333 `GameLobbyJoinRequested_t` (a lobby invite) or 337 `GameRichPresenceJoinRequested_t` (*Invite to Play*: its connect string goes through the same parser) arrives. The loader registers its own `CallbackBase` for 333 on the game thread and **replaces the game's handler** `0x682680` (bytes `56 8B 74 24 08` checked) with a `jmp`, so the game's MT lobby helper doesn't act on it. The same request twice within 5 s is ignored.
4. **The guest** enters the lobby (`JoinLobby`, `LobbyEnter_t`, response 1 = ok, 4 = full; any other answer, such as 3 *not allowed* for a private lobby without a lobby invite, starts the [knock](#the-knock-a-private-lobby-needs-a-lobby-invite)) and checks the data: the marker, then `loader` equal to its own (else the box *Can't join … you have a different version of Enhanced*, member state `mismatch`, and it leaves; nothing connects), then `protocol`. A guest in its own game first gets the Yes/No (below). Then it sets the member data `enhanced_state=joining` and arms the network as guest with `peer_steamid` = the lobby's `host`.
5. **The host** polls the members every 500 ms. A member in state `joining` arms its network as host; `declined` / `mismatch` / `busy` show a box and nothing starts.
6. **Going live**: when the connection is up, `GoLiveRuntimeSession` puts in the co-op hooks (`InstallGameHooks`, `EnsureCoopRoomHooks`) and the role is fixed for the rest of the process. A later invite with the same role restarts only the network (seen: a guest whose host quit took a new host's invite).

Member data `enhanced_state`: `joining`, `declined`, `mismatch`, `busy`.

### Inviting: the friends list and the invite dialog

**What Steam shows.** With only our private lobby, right-clicking a friend showed *Watch Game*, *Community Hub* and *Invite to Watch*: no game invite (seen with the private lobby open, `members 1 of 2`). Steam's own friends UI (`Steam\steamui\sp.js`, the friend context menu and the chat member list, Steam client of Nov 2026) decides it like this, for the inviter's own persona while it plays a game (`m_unGamePlayedAppID` ≠ 0):

| Inviter has | Friends-list entry | Sends | Other friends see |
|---|---|---|---|
| `persona.m_game_lobby_id` ≠ `"0"` (a lobby Steam advertises in the persona: friends-only or public; **not** set for our private lobby) | *Invite to Lobby* | `InviteToLobby` → the friend gets 333 / `+connect_lobby` | *Join Game* for every friend |
| `SteamClient.WebChat.GetPrivateConnectString(appid)` non-empty = rich presence **`connect_private`** | *Invite to Play* | `InviteToGame(friend, that string)` → the friend gets 337 / the string on the command line | nothing (*Join Game* and *View Game Info* come from `connect`, `HasRichPresenceForViewGameInfo`) |
| `persona.connect_string` = rich presence **`connect`** | *Invite to Play* | the same | *Join Game* for **every** friend (also on the profile and in *View Game Info*), as documented |

The overlay's friends list (Shift+Tab) is the same web UI, so it shows the same (the user saw no invite there either). Steam's invite dialog (`ActivateGameOverlayInviteDialog(lobby)`) is different: it always lists friends and sends **lobby** invites for the given lobby.

**The trade-off (not enabled):** `connect` or a friends-only lobby would add *Invite to Game* / *Join Game* without any rich presence trick, but then **any** friend could join without being invited. Neither is set. `connect_private` gives the same *Invite to Play* entry and shows nothing to the other friends; the only thing it gives up is that a friend whose own (modded) client reads our rich presence could learn the lobby id, and still only gets in as a friend through the knock below.

**What the loader does:**

| | How | Log |
|---|---|---|
| *Invite to Play* | rich presence `connect_private = "+connect_lobby <our lobby id64>"` (the same text as Steam's own lobby invites, so a cold start and callback 337 both parse it) while a friend can join: our lobby is open, nobody is connected or connecting, and this game isn't joining or the guest of another. Deleted (`SetRichPresence(key, "")`) otherwise, set again when the slot frees. Steam drops it when the game quits | `rich presence connect_private = +connect_lobby #xxxx …: SetRichPresence true; read back: the same` |
| Callback 337 | `GameRichPresenceJoinRequested_t` (`CSteamID friend; char connect[256]`, 264 bytes) registered next to 333; the game has no handler for it | `join request from Steam (callback 337, Invite to Play)` |
| The invite dialog (bot `CoopTest` 13 only) | Players invite from the friends list. The F6 key (`invite_key`) and the F5 menu's *Co-op: invite a Steam friend (F6)* were removed (15 Dec 2026); only the bot opens the dialog. Checks, in order: invites off by a session from the command line (`--host` / `--join`) or `invites=0`, connected, joining, a guest, `lobby=local`, Steam not up, not logged on, lobby not open, `IsOverlayEnabled` false; else `ActivateGameOverlayInviteDialog(our lobby)`. Either way a status box for 3-5 s (below). One request a second at most | `Steam's invite dialog (bot (CoopTest 13)): ActivateGameOverlayInviteDialog(our lobby #xxxx) called …` or `… not opened: <why>` |
| Whether the overlay opened | `GameOverlayActivated_t` (331, `{u8 active}`) registered by us (the game has none) | `the Steam overlay opened (GameOverlayActivated_t, 31 ms after we asked …)`, or `no GameOverlayActivated_t within 3 s …` |

Invite dialog boxes (group `0x11`, the rotating ids; `Box::Invite`):

| Why | Text |
|---|---|
| opened | Steam invite: pick a friend / in the Steam overlay. |
| a session from the command line | Steam invites are off: / the command line sets up the game / (--host / --join). |
| `invites=0` | Steam invites are off / (invites=0 in enhanced-debug.ini). |
| connected | You are already in a co-op game. |
| joining | Steam invite: you are joining / a friend's game. |
| a guest | Steam invite: you joined a friend's game. / Restart the game to invite friends. |
| `lobby=local` | Steam invite: not with lobby=local / (the test lobby on this PC). |
| Steam not up | Steam invite: Steam isn't running. |
| offline | Steam invite: Steam is offline. / Invites need Steam to be online. |
| lobby not open | Steam invite: your lobby isn't open yet. / Try again in a few seconds. |
| overlay off | Steam invite: the Steam overlay isn't on. / Turn it on in Steam (Settings, In Game) / and restart the game. |

#### The knock: a private lobby needs a lobby invite

*Invite to Play* sends no lobby invite, and `k_ELobbyTypePrivate` is documented as "the only way to join the lobby is from an invite". So a guest that isn't let in (`LobbyEnter_t` response other than 1 and 4, e.g. 3 *not allowed*) **knocks**: its own rich presence `enhanced_knock = <lobby id64>` (rich presence reaches friends in the same game), and `JoinLobby` again every 2 s for up to 30 s, then *Couldn't join*. The host, while a friend can join and its `connect_private` is set (nobody else has its lobby id to knock with), reads the knocks once a second: only friends that play this game (`GetFriendGamePlayed`, `ISteamFriends014` index 8, app 339340) get a `GetFriendRichPresence` call (review finding 6: the scan used to read every friend's presence; its cost is logged once and whenever it takes over 2 ms). **The host's player decides** (review finding 8, `KnockGate`): a knock opens the Yes/No box "*<name> wants to join your game. Allow?*" (No first; the game freezes as for the guest's question, in room phase 1 only). **Yes** sends `InviteUserToLobby(lobby, friend)` (again at most every 10 s while that friend still knocks), and the guest's next try gets in. **No** sends nothing, and that friend's knocks are ignored for 2 minutes. No answer in 30 s (the friend stopped knocking) closes the question; a box closed by something else asks again on a later knock (5 s). One question at a time, at most 64 friends remembered; asked only while no box of ours or the game's is up (a status box that has closed by itself no longer counts). The knock is deleted once the guest is in or gives up. Pure logic: `GuestJoin` (`EnterResponse`, `Knocking`), `BuildKnock` / `KnockMatches` (`coop_invite_test`).

Logs: guest `not let in (a private lobby needs a lobby invite): knocking …`, `rich presence enhanced_knock = lobby #xxxx: SetRichPresence true`; host `friend #xxxx knocked on our lobby #yyyy: InviteUserToLobby true`.

Whether Steam really refuses a private lobby to someone without a lobby invite isn't known: the two-account test (14 Dec 2026) worked, but which way the guest got in wasn't recorded. Either way the guest gets in: at once, or after the knock.

#### Seen

* **One PC, UDP** (`lobby=local`, A and B bot-driven): the plain join is unchanged (live 0.3 s after the request). With `lobby_invite_only=1`: B refused (response 3), knock written, A's lobby invite 0.6 s later, B in on its next try, live **2.3 s** after the first refusal. The dialog asked for (bot CoopTest 13) showed *not with lobby=local* over the logos, and *You are already in a co-op game.* while connected (`box 13`).
* **Steam, one account** (instance A, with `invite_presence=0` so the user's own game's rich presence on the same account stays untouched): Steam up and logged on, private lobby open (data 4/4 read back), callbacks 333, 337 and 331 registered. `ActivateGameOverlayInviteDialog` opened Steam's **"Choose Friend to Invite"** dialog (`GameOverlayActivated_t` 31 ms later; nothing was picked or sent).
* Not seen: `connect_private` written by a real game and the friends list's *Invite to Play* (the user checks it), accepting it (337 / cold start), the knock against Steam. ~~Two accounts.~~ (done: the user's two-account test on 14 Dec 2026 worked, [checklist](#two-account-checklist-worked-14-dec-2026); which of these paths it took wasn't recorded)

### The guest at the title while linked

| What | How | Seen |
|---|---|---|
| New Game, Load Game refused | the title update hook (`0x5EBAD0`) sets the state back from `0x21` / `0x23` to `0x20` and plays `0x805` (`0x5EECC0`, `cdecl`) | both refused, logged; New Game works again once the link drops |
| No attract demo | `title +0x29C \|= 4` (the idle timer's pause bit) while linked in state 7; cleared in **any** state when the link drops (it can drop in the main menu) | timer flags 1 → 5 → 1 |
| A host in a game | the host sends its record at once (the join freeze below) | — |
| A host at the title | the guest follows its New Game (the opening by vote, both fresh) or, for a Load Game, the join freeze runs when the host's first room is playable | both seen; Load Game → Continue loaded tr04 on the host and the guest followed |
| A record that arrives during the logos or a title movie | `StartGuestLoad` waits for title state ≥ 6, pressing Esc through the story's injection every 800 ms | loads ~0.4 s after the record |

Greying the items out wasn't done (no "disabled" animation found).

### The join freeze

**Since 16 Dec 2026 (protocol 19) the host doesn't freeze for a mid-game join** ([Co-op, Open items day](Co-op.md#sessions-joins-and-the-network-the-host-plays-on-during-a-join-re-forms-at-splits-design-limits-branch-t3coop-session-2)). `JoinHold` carries `flags = kJoinLive` (1; `JoinSignal`'s last field, before always 0) and the host plays on while the guest loads. The guest's inboxes keep the host's later messages until its sessions start, so nothing the host does meanwhile is lost. The guest still settles frozen (~0.4 s) and sends `JoinReady`. The host answers `JoinResume` with delay 0 and ends the join. A save ask from the guest during that time is dropped, because it crossed the record. Measured before (`Join-FromGame`): the host was frozen 2.61 s, ~2.1 s of it the guest's load. After: 0 s, with the host walking, shooting, warping and playing a cutscene during the guest's load, and states agreeing afterwards. The steps below are the frozen join, which remains only for a hold that comes while a frozen one still waits.

Messages (protocol 7, unchanged through 10): `JoinHold 0x18D`, `JoinReady 0x18E`, `JoinResume 0x18F`, each `JoinSignal { u32 serial (≠ 0), u16 delayMs (≤ 1000), u16 0 }`.

1. The host freezes and sends `JoinHold` just before the save record (the join snapshot and the hard resync both).
2. The guest loads the record from its title. At its first playable frame it freezes too, waits until its frames have settled (5 frames under 50 ms in a row, at least 400 ms, 3 s at most: the first frames after a load stalled up to 190 ms) and sends `JoinReady` with `delayMs` = half its frame time.
3. The host sends `JoinResume` and resumes after RTT/2 + `delayMs` (500 ms at most); the guest resumes when `JoinResume` arrives.
4. Timeouts: host 90 s, guest 20 s after Ready. A disconnect unfreezes at once. A second `JoinHold` while the guest is frozen for the first record (review S7) waits for its own record: no `JoinReady` goes out until that one loaded and settled, a `JoinResume` counts only for the serial loaded, and the wait uses the host's 90 s.
5. After the resume the host drops asks for its game for 3 s (`SyncSession::HoldSaveRequests`): a guest on its title asks for the host's game as soon as it sees the host's room, and that ask can cross the join record (seen: the guest loaded the host's game a second time; with the fix the ask at `42.188` before the hold at `42.266` was dropped).

The freeze (`FreezeGame` / `UnfreezeGame`):

| What | How |
|---|---|
| All units but the dialog | the game-state flags pointer from `0xA885B0(sGameState *0xDCBE9C)` (`sGameState +0x50`): `\|= 0x8000 \| 0x10` (only the bits that weren't set are cleared again), and `setPauseMode` `0x652CE0` on `sGameUnit *0xE2D434` with `(3, 1)` in the same frame |
| Room scripts, triggers, timers | the two `0x402550` call sites `0x610C1E` and `0x65DC0A` go to a hook that returns true while frozen |
| The pause menu | its open call `0x600FF0` at `0x6017E1` and `0x601815` is skipped while frozen |

These hooks go in at the first freeze, not at start.

**Seen in game** (bot CoopTest 12 freezes by itself; `AudioPeak` is the process's Windows session meter, `ScreenMotion` diffs two PrintWindow frames):

| | Picture | Sound |
|---|---|---|
| In a room (tr07) | stops (Rebecca's idle animation: 0.001-0.003 → 0) | **goes on** (ambient 0.018 frozen vs 0.018 running), as in the game's own inventory pause |
| During a movie (the opening) | stops | **goes on** (0.11-0.30): the movie's sound isn't a unit, so picture and sound would come apart |

So the host never freezes during a movie (its join record is only sent on playable frames), and the guest's Yes/No only freezes in room phase 1. Play time stops (`sGameState +0x3C` held at 344.143 over 2 s); the players don't move.

**Timing** (one PC, UDP on 127.0.0.1): the host freezes 0.8-0.9 s after the invite. The guest's load is the game's own: ~10 s from the record to the first playable frame (9.4 s from `room load` to `room=`, the same as the host's own Continue). Four joins in a row resumed 15-16 ms apart, the guest first: one `GetTickCount64` tick.

### The guest already in its own game

`openYesNo(0x11, id, defaultNo = 1, 0, 1)`: *Leave your game and join <host>? Progress since your last save will be lost.* While it is open the game is frozen (room phase 1 only). **No**: unfreezes, member state `declined`, the host gets *<name> didn't join*. **Yes**: `SyncGoToTitle`, then the record load and the join freeze as above. Both seen with bot CoopTest 10.

**The title's save step** (16 Dec 2026). The record load waits while the title is in a save step (states 0xF, 0x13 *Loading content*, 0x14, 0x17) or the save manager runs an op, and closes a box that the title or a save screen left open before the area changes; `SyncGoToTitle` also waits for an idle save manager. Before, a record that came in during state 0x14 (the read done, the box's minimum time not) left *Loading content* open in the game for good. After 45 s of waiting the guest backs out: `coop: join: backed out: ...`, the network stops, *Couldn't join <host>.*, and the host's join hold ends when the guest leaves. Details: [Co-op, session fixes](Co-op.md#sessions-re-formed-sessions-keep-the-hosts-character-and-places-joining-from-a-game-the-guests-typewriter-save-branch-t3coop-session).

A second invite while connected: *You are already in a co-op game.*, the session isn't touched (seen).

### The boxes and their text

The status box is `sDialog::open(0x11, id, 1, seconds, 0, 1)` (`0x5A77F0`); the text goes into group `0x11` (`hd_saveload`): `sGUIMessage *0xE2DAA4`, its resource for the group at `+0x158 + 0x11*4` (loaded when `+0x1A4 + 0x11*4` ≠ 0), the `char*[]` table at resource `+0x98` (count `+0x88`). The ids rotate through 6-11 and 23-26 (`HARDUMMY` in all eight languages). The dialog text caches (group, id): `uGUIDialog (sDialog +0x20) +0x29C → +0x260 → +0x1A8 = -1` makes it read again. Every language shows the English text (never garbage: an id beyond a table's count isn't used).

A box that can't open yet (`+connect_lobby` is handled at start, before the dialog and group `0x11` exist) waits up to a minute and opens when they do. Seen: *Couldn't join your friend.* over the Capcom logo.

| Box | Text |
|---|---|
| Joining (guest, until resumed) | Joining game... |
| Host joining (until resumed) | <name> is joining... |
| Question | Leave your game and join <name>? / Progress since your last save will be lost. |
| Mismatch / host | Can't join <name>: your Enhanced is a different version. / <name> can't join: their Enhanced is a different version. |
| Full | Can't join <name>: someone else has joined already. |
| Failed | Couldn't join <name>. |
| Busy | You are already in a co-op game. |
| Waiting (guest at the title, 6 s after linking) | Joined <name>. Waiting for them to start a game. |
| Joined (host at the title) | <name> joined. Start or load a game to play together. |
| Declined | <name> didn't join. |
| Knock (host, Yes/No, No first) | <name> wants to join your game. / Allow? |
| Left | <name> left the game. (M19: then the session ends: see [M19](#m19-closing-the-game-the-sessions-end-load-game-in-step-the-start-caption)) |
| The invite dialog (bot `CoopTest` 13) as a guest | Steam invite: you are in a friend's game. / You can invite once it ends. |

Names are Steam persona names cut to printable ASCII, `<` `>` → `(` `)`, at most 24 characters; without one, "your friend".

### Privacy

SteamIDs are logged as `#xxxx` (an FNV hash), Steam names not at all (`<name>`), in the invite logs, `steam_link` and the endpoint's connect logs. `steam: ready …; our SteamID is #xxxx`: the full id is on the player's own Steam profile page.

### Debug and tests

| | |
|---|---|
| Bot `CoopTest` 9 | a join request exactly as callback 333 delivers it: lobby = `i1 \| i2 << 32`, friend = `i3` |
| 10 | answer the open Yes/No (`i1` 1 Yes, 2 No) |
| 11 | a New Game at once from an idle title, difficulty `i1` |
| 12 | the join freeze by itself (`i1` 1 on, 0 off) |
| 13 | Steam's invite dialog for our lobby (opens it or shows why not); no key or menu opens it |
| `EnhancedDebugState` v2 (0x100 bytes) | `+0xE0` invite stage, `+0xE4` runtime session (0 none, 1 armed, 2 live), `+0xE8` frozen, `+0xEC` freeze serial, `+0xF0` u64 own lobby, `+0xF8` invites on, `+0xFC` box; `re0-inspect coop` shows them |
| `lobby=local` | lobby `lobby-<id>.ini` (data, `pid`) and members `lobby-<id>-member-<id>.ini` in `lobby_dir`; a dead pid's files are ignored; lobby id `0x0186000000000000 \| pid`, self id `0x0110000100000000 \| pid` |
| `lobby_invite_only=1` | a local lobby that needs a lobby invite: `lobby-<id>-knock-<player>.ini` (the guest's knock), `lobby-<id>-invited-<player>.ini` (the host's lobby invite) |
| `tools/coop-test.ps1` | `Set-InviteInis [-Extra "lobby_invite_only=1"]` / `Restore-InviteInis`, `InviteDialog`, `Start-Dormant`, `Invite`, `Answer`, `InviteState`, `Solo-NewGame2`, `TitlePick`, `Title-Continue`, `TitleTimer`, `Rejoin-B`, `JoinSkew`, `AudioPeak`, `ScreenMotion`, `TestFreeze`; M19: `Close-Check`, `Wait-Titles -Insts`, `Link`, `Link-BA`, `SessionLeft`, `Wait-SessionEnd`, `Host-NewGame`, `Start-DormantI`, `Caption-Times [-Votes]`, `CaptionState`, `CaptionSkew`, `StatusOf`; review fixes: `Knock-Ask`, `Rejoin-BKnock [-NoWait]`, `SlotHash`, `Quit-HostMidLoad`, `Suspend-I` / `Resume-I`, `Set-DebugLine` / `Restore-DebugIni`, `Test-OpeningSkip` |

Cycle times: mid-game join 51.5 s → 33.7 s (a New Game by CoopTest 11 instead of the menu keys); both players in their own games 32 s → 20 s (`Solo-NewGame2`); another join with the host playing on 19 s (`Rejoin-B`).

### One-account Steam check

The test instance started Steam (`Steam is up (app 339340, overlay enabled …)`) but Steam reported **not logged on** in that process, and `CreateLobby` failed with `EResult 3` both times; the lobby now waits for the logon. So the lobby's creation and read-back on Steam's servers are untested. A cold start with `+connect_lobby <a made-up id>` parsed it (`#d9ac`), tried to enter (`response 5`) and showed *Couldn't join your friend.* once the dialog existed.

### Two-account checklist (worked, 14 Dec 2026)

**Done by the user** on the night of 14 Dec 2026: two PCs, two Steam accounts (the user and a friend). The user reported that it worked. Which steps below were tried and which log lines were seen wasn't recorded, so the open questions they would settle (whether Steam enforces the private lobby, the cold start with `+connect_lobby`, the knock against Steam) stay open.

Two Steam accounts that are friends, both with this loader (`t3/coop-remove-ini` or later) and no `--host` / `--join` on the command line (invites are on by default; no file is needed). Check each log for `invite:` lines.

1. Both start: each log shows `our private lobby #xxxx is open: data 4/4 set; read back: marker 1, host us, loader ours, protocol 8; owner us, members 1 of 2`, then `rich presence connect_private = +connect_lobby #xxxx …: SetRichPresence true; read back: the same`.
2. Host: Steam friends list → right-click the friend (in RE0) → ***Invite to Play***. It should be there now; the friend should **not** see *Join Game* on the host. (The F6 key and the F5 menu's invite entry, which opened Steam's *Choose Friend to Invite*, were removed on 15 Dec 2026.)
2a. After *Invite to Play* the guest's log shows `join request from Steam (callback 337, Invite to Play)` (game running) or `started by an accepted invite` (cold start), then either `entered lobby #xxxx: ok (response 1)` or `failed (response 3)` → `knocking` → host `friend #xxxx knocked … InviteUserToLobby true` → guest `entered … ok`. Note which one: it settles whether Steam enforces private lobbies.
3. **Friend's game closed**: accept. Does Steam start RE0 with `+connect_lobby` (log: `started by an accepted invite`), and does a launch-options warning appear? The friend should see *Joining game...*, then follow the host.
4. **Friend at the title**: accept. Live at once; New Game / Load Game refused with the fail sound; no attract demo; the host's New Game or Load Game is followed.
5. **Friend in a game**: accept. The Yes/No; No → the host sees *<name> didn't join*; invite again, Yes → the friend's game goes to the title and loads the host's; both resume together.
6. **A second invite while connected**: the friend sees *You are already in a co-op game.*; the game goes on.
7. **Loader mismatch**: one player with another loader build. The guest sees *Can't join … different version*, the host *… can't join …*; nothing connects.
8. Either quits: the other sees *<name> left the game.*; at the title New Game works again.
9. Privacy: no SteamID or name in either log (only `#xxxx` and `<name>`).

### M19: closing the game, the session's end, Load Game in step, the start caption

The first two-PC test (#176) found four problems. Branch `t3/coop-invite-feedback`, protocol 8. All checked on one PC with two instances, `lobby=local` and `invite_presence=0`.

#### 1. A crash when the game closes (the window's X)

**Cause.** WER showed `BEX` `0xC0000005` at address 0, twice. The dumps' return address was `dinput8+0x3F5D8`, right after `call [eax+0xA4]` on `[esi+0x1B0]`. That is `ISteamNetworkingSockets::RunCallbacks` (vtable slot 41), called on the loader's Steam network thread after the game's `SteamAPI_Shutdown` had freed the interface. The logs of sessions that closed live all lacked the loader's "unloading" line. It's a use-after-free whose crash depends on what reuses the heap: the old DLL closed cleanly in my own run.

**Fix.** The loader hooks `SteamAPI_Shutdown` (IAT `0xCB145C`). Before Steam shuts down it does this, once:
1. Stops the network. A connected peer gets the Disconnect, three times, with a new "leaving" byte, so it knows at once.
2. Joins the network thread.
3. Deletes the rich presence (`connect_private`, the knock).
4. Leaves the lobbies.
5. Unregisters its callbacks (333, 337, 331) and the Steam link's.

After that, nothing touches Steam. The log shows `shutdown: …: co-op stops (session …, network …, lobby …)`, `shutdown: co-op stopped in N ms`, `shutdown: Steam shut down; the game exits`.

**Seen** (WM_CLOSE through `CloseMainWindow`, `Close-Check`): no crash dump in any state, the game's own exit codes, and all three shutdown lines each time.

| State | Time to exit |
|---|---|
| No session (Steam transport) | 0.48 s |
| Lobby open | 0.57 s |
| Connected at the title, host closed | 0.58 s (the guest logged "the other player left" at once) |
| In tr07, guest closed | 1.15 s (the host saw it leave) |
| Then the host | 1.02 s |

A close in the first ~2 s of the boot is ignored by the game itself, with no loader at all too.

#### 2. The host leaves: the guest stayed a guest

**Cause.** A live invite session never ended: the runtime config, the session's patches (zap block), the locked title and the guest role all stayed until a restart.

**Fix.** `invite::SessionEnd` (pure, `coop_invite_test`) ends a live session when its connection is gone for good:
* at once when the other player left (the "leaving" Disconnect) or timed out (10 s);
* after a 5 s grace for a plain drop, since a reset reconnects in ~2.3 s.

The network stops and *<name> left the game.* shows. Once this PC's co-op code has handed the characters back (the partner is the AI again, a spectator has its own character back; at most 20 s), `EndRuntimeSession` does this:
* The config goes back to the file's: vanilla options with no role.
* The zap patches (`0x60935F`, `0x609527`, `0x5E6000`) are reverted.
* The status line is cleared.
* The title's New Game, Load Game and attract demo come back.
* The next session's role is free.

The guest leaves the host's lobby and reopens its own private lobby; the host's lobby takes the next guest. Log: `coop: invite: the session as host/guest ended (…): no session again`.

**A guest mid-game becomes a solo player.** The dropped guest plays the host's game on as single-player with its own character: Billy, or Rebecca if Billy isn't in the story yet. The other character is the AI partner, and zapping and saving work as in single-player. ~~The host always plays Rebecca, so a solo Billy player who hosts again is switched to Rebecca, as any host is.~~ Since protocol 16 (16 Dec 2026) the host keeps the character it controls and the joiner gets the other one (`HelloReply.character`). If the other player left while in another room, this game first reloads itself with the other character in its own room, where it was, as the AI partner (~3 s through the title, the start caption closed): no character turns up in this player's room. Details: [Co-op, session fixes](Co-op.md#sessions-re-formed-sessions-keep-the-hosts-character-and-places-joining-from-a-game-the-guests-typewriter-save-branch-t3coop-session).

**Seen**:
* At the title, the guest's session ended 47 ms after the host closed: its lobby reopened, the idle timer came back (5 → 1), the status cleared and the zap byte went `0x90` → `0x0F`. The roles then swapped without a restart (A joined B).
* In tr07 (Billy not in the story yet), the host closed. B played on as Rebecca, ended within the frame. A restarted, joined B mid-game (skew −16 ms), closed again, and rejoined. Both closed cleanly.
* With Billy joined, the host closed. B kept Billy, with Rebecca as the AI partner (collision restored) and the zap patch out. A then joined B (B hosts as Rebecca, A plays Billy), B closed, and A played on solo as Billy with an AI Rebecca.

#### 3. Load Game in step

**Before.** The host played its caption and its first room alone. It froze at its first playable frame, sent its record, and waited for the guest's whole load, the guest's own caption included.

Measured on A/B with the old build (`Caption-Times`):

| | Caption opens | Room plays |
|---|---|---|
| Host | 0.08 s | 9.25 s, then frozen 10.75 s |
| Guest | 10.28 s | 19.43 s |

The two captions opened **10.2 s apart**, and they played together ~19.9 s after the host's caption.

**Fix** (`caption_sync.h`, pure, `coop_sync_test`):
* **LoadFollow.** The host's Load Game (`aInGameStart` mode 1) is offered to a linked guest (`LoadGame` / `LoadGameAck`).
  * A guest that follows gets the record being loaded at once: the save mirror slot at `sSaveManager +0x24`. It loads it the usual way (spare slot borrowed in memory, then restored).
  * Both sessions then start at their first playable frame with no join freeze and no second record.
  * The record isn't captured: the save function crashed (`0x522AF0`) when called from the room start.
  * A guest that can't follow gets the record at the first playable frame, as before.
* **CaptionSync.** A followed New Game or Load Game holds the room start just before the caption opens (`0x60EA10` state 0: the call at `0x60EA2F`) until both games are there.
  * The guest sends `CaptionReady`. The host answers `CaptionGo` and opens its caption half a round trip plus the guest's take-in time later; the guest opens it as `CaptionGo` arrives. This is the join freeze's handshake.
  * The status line shows "waiting for the other player's game" while held.
  * The host holds at most 60 s, the guest 20 s. A host that opens alone (the guest never came) sends the record at the first playable frame.

**After.**
* Load Game: the captions opened **16 ms** apart (release ticks). The guest's load of the same record took 0.9 s, the flags hashes matched, and there was no freeze.
* New Game: the captions opened **31 ms** apart.
* The mid-game join is unchanged (`Rejoin-B`: skew 0 ms; the guest's caption isn't held, the host waits frozen as before).
* Solo is unchanged.

#### 4. The start caption, skippable by vote

**What the text is.** It's the start caption: a `uGUIInGameMessage` (`*(sGUIMessage +0x3B0)`), opened by the room start (`0x60F760` → `openTimed 0x5D5080` at `0x60F8E0`).
* Its id is `sRoomControl +0x138`, set by `0x611090`: `0x58` "The door to safety is shut…" for a New Game, `0x59 + area` for a Load Game.
* It types out letter by letter (phase 0, ~7.2 s for 54 letters), is held 2 s (phase 5), then closes; the room plays ~0.2 s later.
* Esc does nothing to it in the game.

Addresses: [Executable](Executable.md#co-op-176-m19-closing-the-sessions-end-load-game-in-step-the-start-caption-checked-in-game-jan-28-2025).

**Fix.** While both captions show (CaptionSync), Esc or the pad's skip buttons is this player's skip vote (`CaptionVote`). It goes through the story glue's input filter, ahead of the opening's vote.
* It skips only when both players voted: the host decides and sends `CaptionSkip`. Unlike the cutscene vote, there is no host-alone timeout.
* Feedback is the cutscene vote's status line: "start text together, Esc: skip vote", then ", skip voted" on the voter and ", Esc: skip too" on the other.
* The skip ends the caption the way its own end does: phase 5, no hold time left, `+0x2AF` = 0. Esc while held is ignored (logged).

**Seen.**
* Load: B voted at +1.0 s ("start text together, Esc: skip vote"), and A showed ", Esc: skip too". A voted at +1.8 s and both rooms played at +2.0 s, 16 ms apart.
* New Game: A voted first (", skip voted"), B second; both rooms played 2.4 s after the captions opened.
* Solo Load Game: the caption played its full 9.1 s and the skip input did nothing, as before.

**Mid-game join (follow-up, `t3/coop-join-caption` 2a506b0).** A guest joining a game in progress (it loads the host's record while the host is frozen for it, `JoinHold` pending) closes its start caption as soon as the room start opens it (hook at `0x60EA2F`), with no vote (`SkipJoinCaption`, `caption_sync.h`). The host's freeze went from 11.53 / 11.55 s to 3.56 / 3.52 s (`Join-Freeze`). A New Game together still skips only by both votes, and solo is unchanged.

#### Cycle times

| Cycle | Time | Note |
|---|---|---|
| Items 1 and 2: close and session-end round | 115 s | `Wait-Titles` waited 30 s for an instance in a game; now `-Insts` |
| Items 3 and 4, cycle 1 (Load Game, the capture version) | 76 s | The capture crashed; host not held |
| Cycle 2 (Load Game, the slot record, votes) | 39 s | Both 9 s captions skipped by the vote |
| Cycle 4 (New Game follow, votes) | 17 s | |
| Cycle 5 (mid-game rejoin) | 20 s | |
| Cycle 6 (Load Game skew) | 38 s | |
| Cycle 7 (solo) | 43 s | |

`Title-Continue` (23.5 s: the boot notices and the save screen) is the slowest step left. There's no direct Load Game action, and the bot's LoadSlot isn't used.

#### Untested

* ~~Two PCs and Steam (only `lobby=local` on one PC).~~ (done: the user's two-account Steam test on two PCs, 14 Dec 2026, worked: [checklist](#two-account-checklist-worked-14-dec-2026); whether these four fixes were each looked at wasn't recorded)
* A disconnect while a caption is held (covered by the unit tests: the hold is dropped).
* A guest that refuses a load (`LoadGameAck` 0).
* A guest already in its own game when the host loads.
* The pad's skip buttons on the caption (the keyboard's Esc and the bot's skip input were used).

### Co-op review fixes (`t3/coop-review-fixes`)

Checked in game on the Jan 28 2025 `re0hd.exe` with two instances (`F:\re0-coop\A` host, `B` guest, `lobby=local`, `lobby_invite_only=1`, `invite_presence=0`), loader at `1cdfe81`.

| Finding | Fix | Seen |
|---|---|---|
| 8: a knock let anyone in | the Yes/No above (`KnockGate`, `coop_invite_test` `TestKnockGate`) | B knocked; A asked 0.3-0.9 s later and froze (`freeze: on (the knock's question …)`). **No**: unfrozen, B kept knocking every 2 s and A didn't ask again; B gave up after 30 s. **Yes** (a new B): `lobby invite written`, B in and joined mid-game 14.1 s after its start, host frozen 3.5 s, resume skew 31 ms. |
| Found while testing 8 | a timed status box of ours (*<name> left*, 5 s) stayed recorded after it closed and kept every later knock unasked (`BoxBlocks`) | after a session ended on *left*, the next knock was asked 0.5 s later |
| 6: `menu=0`, the knock scan | `menu=0` in `enhanced-debug.ini` keeps the debug menu and its invincibility off with co-op on (the input hooks stay for co-op's Esc); the cheap scan above | `debug menu: off (menu=0)`; F5 opened nothing. The Steam scan's cost needs Steam (the log line reports it) |
| 2: a session that ends while the guest loads the host's record left that record in the borrowed slot's mirror (the next save wrote it) | the borrowed slot goes back by itself every frame once the load is over, whatever the session (`BorrowedSlotReturns`, `SyncSlotTick`) | B suspended as its load started, A closed, B resumed (`Quit-HostMidLoad`): `session as guest ended` at 11.44 s, `borrowed save slot 20 restored` at 12.45 s; slot 20's mirror hash the same before and after (`SlotHash`) |
| 5: a session that ended on the 20 s settle timeout left the partner parked below the floor (or this player's own character, spectating) and not solid | the session end marks a hand-back; the next playable frame unparks it in a camera zone (`unpark::Choose`), or in its own room, and makes it solid (`HandBackAfterSession`) | A in the inventory while B (in another room) closed: `the characters weren't handed back within 20 s: the session ends anyway`, `the session ended with the partner parked: handed back on the next playable frame`; inventory closed: `puppet shown in tr21 at (6907.8, 250.0, 27.9)`, `the partner is solid again` |
| S7: a second `JoinHold` while the guest still settles the first record | readiness and the resume are per serial: no `JoinReady` while a newer hold waits for its record, a resume only for the serial loaded; the guest's wait for that record uses the host's 90 s | `coop_invite_test` `TestFreezeSecondHold` |
| S4: the host skipped the join freeze for a followed Load Game once the record was sent, even if the guest never loaded it | it needs the guest's `CaptionReady` for that serial (sent at the guest's caption, after its load) | `coop_sync_test` `TestLoadFollow` |
| S9: the guest opens its caption as `CaptionGo` arrives, the host `delayMs` later; a guest vote from that gap was lost | the host takes a vote once its `CaptionGo` is out; its own vote can only come once it shows | `TestCaptionSync` |
| O1: the opening's one skip could fall into the movie's fade-in and not take; the host had left the opening, so the guest's Esc only voted and it sat through the whole opening | after a passed vote, Esc again once a second (10 times at most) while this game is still in `aInGameStart`, and this player's own Esc then skips directly (`OpeningSkipRetry`, both PCs) | `Test-OpeningSkip` (both vote 0.2 s into `aInGameStart`): both games pressed again twice and left the opening 2.1-2.3 s after the decision; both in tr07 12.7 s after the New Game, without the harness's direct skip (`Setup-Tr07` no longer needs it) |

Normal join (`Join-Fast2`): 25.9 s and 27.0 s, Billy joined on both. Real `RoomNodes` (2) and a bag passed the new checks; no remote motion or weapon was refused.

Cycle times: launch → O1 → both in tr07 13.6 s; finding 2 runs 45 s each (`Solo-NewGame` 17 s dominates); `Quit-HostMidLoad`'s first two versions missed the ~1 s load window (WM_CLOSE → Disconnect takes ~1.1 s), the third suspends the guest instead.

### Known limits

* ~~Once live, the role is fixed until the game restarts~~ (M19: a live invite session ends when the other player is gone; either player can host or join again, at the title or in a game, without a restart). A session from the command line (`--host` / `--join`) keeps its role, as before.
* A guest whose title or save screen stays busy for 45 s backs out of the join (*Couldn't join*). Tried through the invite path with `lobby=local` (the host was never frozen and ended the session cleanly, [Co-op, Open items day](Co-op.md#sessions-joins-and-the-network-the-host-plays-on-during-a-join-re-forms-at-splits-design-limits-branch-t3coop-session-2)); not over Steam.
* The menu items aren't greyed out.
* The sound goes on during the freeze (as in the inventory). Since protocol 19 that is only the guest's ~0.4 s settle and the knock's question.
* The knock's Yes/No needs `lobby_invite_only=1` locally; with Steam it needs a private lobby that refuses friends without a lobby invite (not known: the two-account test worked, but whether a knock happened wasn't recorded).
* ~~A **mid-game** join still waits for the guest's load (the game's own ~10 s, its start caption included) with the host frozen.~~ (the host plays on since protocol 19; the guest settles frozen ~0.4 s, [Co-op, Open items day](Co-op.md#sessions-joins-and-the-network-the-host-plays-on-during-a-join-re-forms-at-splits-design-limits-branch-t3coop-session-2)) A Load Game or New Game from the title is in step (M19).
* Not tested: the friends list's *Invite to Play* from `connect_private` (Steam's code says it should show), accepting it, the knock against Steam, languages other than English. ~~Two accounts.~~ (done 14 Dec 2026 by the user: [checklist](#two-account-checklist-worked-14-dec-2026)) The overlay invite dialog opens (seen on one account).
* The friends list offers *Invite to Play*, not *Join Game*, by design: a friend can't join without being invited.

## 1. The status box (`sDialog` / `uGUIDialog`)

### Objects

| Object | Address | Notes |
|---|---|---|
| `sDialog` | instance `*0xDCBEA0`, DTI `0xDD01BC`, vtable `0xCDA2E8` (base `0xCDA2BC`) | `+0x04` critical section (taken when `+0x1C` or `*0xE2D698` is set), `+0x20 uGUIDialog*`, `+0x24..+0x34` a deque of queued requests (24 bytes each). `0x5A7680` creates the `uGUIDialog` on move line `0x1E` (30) |
| `uGUIDialog` | DTI `0xDD01E8` (`"uGUIDialog"`), vtable `0xCDA380`, size `0x2D0`, ctor `0x5A7D00` | Layout `ui\14_dialog\dialog` (loaded by `0x5A8860`). Update (vtable `+0x20`) `0x5A82C0` |
| `uGUIDialogMessage` | DTI `0xDD020C`, vtable `0xCDA4F8`, size `0x2B0`, ctor `0x5A88F0` | The text part, `uGUIDialog +0x29C`. Layout `ui\14_dialog\dialog_mes`. Its text object is `+0x260` |

`uGUIDialog` fields:

| Offset | What |
|---|---|
| `+0x260` | State: 0 closed, 1 opening, 2 shown (input), 3 answered, 4 answer = first button, 5 answer = second button, 6 closing |
| `+0x264` | Yes/No cursor: 0 Yes (left), 1 No |
| `+0x270` | Auto-close countdown in seconds (`+0x282` = it was > 0) |
| `+0x274`, `+0x278` | Time since opening, and the minimum before input counts (0.5 s) |
| `+0x27C` | Priority of the open request (0 when closed) |
| `+0x280` (u8) | Open |
| `+0x286` (u8) | Type 3 closes itself after the answer (0 for type 4) |
| `+0x287` (u8) | A Yes/No was replaced by another request (result 3) |
| `+0x28C` | Type |
| `+0x290`, `+0x294` | Message group, message id |

### API (Jan 28 2025, static analysis)

All are `__thiscall` on `sDialog` (`ecx = *0xDCBEA0`). Every caller passes `priority = 0` and `flag = 1` (the profile error uses priority 10).

| Function | Address | Notes |
|---|---|---|
| `open(int group, int msgId, int type, float seconds, int priority, u8 flag)` | `0x5A77F0`, `ret 0x18` | Returns `al` = 1 if shown. A request with a lower priority than the open one is queued *(inferred from `0x5A7AC0`)*. A request at or above it replaces the open box at once; this is how the title goes from *Create save data?* straight to *Saving content*. For type 3 and 4 `seconds` is forced to 0. Calls `uGUIDialog::open` `0x5A8680` (same arguments, `ret 0x18`) |
| `openYesNo(int group, int msgId, u8 defaultNo, int priority, u8 flag)` | `0x5A78F0`, `ret 0x14` | Type 2. `defaultNo` 0 puts the cursor on Yes, 1 on No (`0x5A8820`). The save screen uses 1, the title's create prompt 0 |
| `open2(int priority, u8 flag)` | `0x5A7730`, `ret 8` | A fixed two-message box (group `0x12`, messages `0x10` and `0x13`: the save icon notice), used by `0x5EB300` |
| `close()` | `0x5A7130` | `uGUIDialog` `0x5A7E90`: if a request is queued it opens that one instead (`0x5A79D0`), else state 6 |
| `getResult()` | `0x5A74D0` → `0x5A7F50` | 0 open and unanswered (or closing), 1 first button (Yes / OK), 2 second button (No), 3 the Yes/No was replaced, 4 nothing open |
| `isOpen()` | `0x5A7670` | `uGUIDialog +0x280` |

Types (`uGUIDialog::update` `0x5A82C0`, state 2):

| Type | Behaviour |
|---|---|
| 1 | **Status box.** No buttons, reads no input. It stays until the caller closes it or opens the next box, or until `seconds` runs out |
| 2 | Yes/No (`0x5A7FB0`). Left/right move the cursor, decide (`sPad +0xB6C` mask) answers, cancel (`sPad +0xB70`) only moves the cursor to No, a mouse click on a button selects it and a second click answers. The answer stays (result 1 or 2) until the caller closes the box |
| 3 | OK: any decide key or a click answers (result 1), then it closes itself |
| 4 | Like 3 but stays open on the answer until closed |

Sounds: `0x5EECC0(id)` (cdecl): `0x800` decide, `0x801` cancel, `0x802` cursor.

### Where the text comes from

`uGUIDialog::open` → `0x5A8EB0` → `0x5F2270(text, group, msgId, force)` (`__thiscall` on the text object `uGUIDialogMessage +0x260`, `ret 0xC`). It reads the message from `sGUIMessage` (`*0xE2DAA4`): `+0x158 + group*4` is the group's `rGUIMessage*`, `+0x1A4 + group*4` its reference count. Then it calls `rGUIMessage::getMessage(index)` (`0x887090`, `__thiscall`, `ret 4`: `+0x88` count, `+0x98 char*[]`; an index out of range gives `""`). The UTF-8 string goes to `0x89AFD0(text, string, length)`, which lays it out with the message tags (`<CNTR>`, `<RGB …>`, …) and the language's font. **The text is cached:** `0x5F2270` only reads it again when the (group, id) pair changes or `force` is 1.

Group names: the table at `0xDA2BB0` (19 pointers); files `arc\message\msg_<lang>` (`0x5D6AF0` reloads them on a language change).

| Group | Name | | Group | Name |
|---|---|---|---|---|
| 0 | `message_commonmsg` | | 10 | `message\movie_mess%s_jpn` (movie) |
| 1 | `message_blend` | | 11 | `message\demo_d_%s%02x_jpn` (demo) |
| 2 | `message_item_name` | | 12 (`0xC`) | `hd_error` |
| 3 | `message_item_text` | | 13 | `hd_gallery` |
| 4 | `message_omake` | | 14 | `hd_result` |
| 5 | `message_option` | | 15 | `hd_wesker_mode` |
| 6 | `message_savepoint` | | 16 (`0x10`) | `win\hd_dlc` |
| 7 | `message_status_msg` | | 17 (`0x11`) | `win\hd_saveload` |
| 8 | `win\message_file_text` | | 18 (`0x12`) | `win\hd_title` |
| 9 | `message\scene_%s%02x_jpn` (room) | | | |

### Existing boxes (eng text)

| Group / id | Text | Type | Opened by |
|---|---|---|---|
| `0x10` / 4 | Checking downloadable content. Please don't turn off your PC. | 1 | title state 0xF (`0x5EA8A0`) |
| `0x12` / 4 | Loading content. Please don't turn off your PC. | 1 | title state 0x13 (`0x5EA940`), save screen row 10 |
| `0x11` / 5 | Saving content. Please don't turn off your PC. | 1 | title state 0x17 (`0x5EAA40`, creating the file), save screen row 0, `0x5C7C30` |
| `0x11` / 1 | No saved data exists. … Create new saved data? … | Yes/No | title state 0x15 (`0x5EAB80`) |
| `0x11` / `0xF` | Return to title screen without saving? … | Yes/No | save screen page 9 (`0x5D3010`) |
| `0x11` / `0xC`, `0x12` | Cancel save? / Cancel loading? | Yes/No | save screen rows 7, 15 |
| `0x11` / `0xE`, `0xD` | Save successful. / Failed to save game. Returning to title screen. | 3 | title state 0x18 (`0x5EC110`) |
| `0x12` / 9, `0xA` | Failed to load saved data. / Load successful. | 3 | save screen rows 14, 13 |
| `0x0C` / 3 | The profile has been changed. Returning to the title screen. | 3 | `sAccountManager` (`0x4021E0`) |
| `0x10` / 6–`0xB` | DLC errors | 3 | title, `0x5A2A00`, `0x5A3150`, `0x5A3580` |

The save screen's rows are a local table in `0x5D2150(row, kind, seconds)` (kind 0 = type 1 with `seconds`, 1 = type 3, 2 = Yes/No with No as the default). Rows: 0 `0x11/5`, 1 `0x11/0x10`, 2 `0x11/0x14`, 3 `0x12/7`, 4 `0x11/0x13`, 5 `0x11/0x15`, 6 `0x11/0x16`, 7 `0x11/0xC`, 8 `0x11/0xE`, 9 `0x11/0x11`, 10 `0x12/4`, 11 `0x12/5`, 12 `0x12/6`, 13 `0x12/0xA`, 14 `0x12/9`, 15 `0x11/0x12`.

**Free ids:** `HARDUMMY` placeholders, the same in all eight languages: group `0x11` ids 6–11 and 23–26 (`hd_saveload` has 29 messages). Group `0x12` ids 1, 2, 12–14, 17, 20, 21, 23, 24 (`chS`/`chT` lack 3 and 18). No caller found opens them.

### In gameplay

* The save screen (`uGUISave`, room phase 6) opens every row above in game.
* Script op `0x12E mes_dialog` (`0x5757A0`, signature `S4U4U4F4`: group, msgId, type, seconds) opens the box from a room script. Unless the room is in phase 7 (up-cut) it pushes room phase 2 (message), waits while `isOpen()`, pops the phase (`0x610DF0`) and writes `getResult()` to thread `+0x30` as a float. A byte search of the 152 vanilla `.bes2` scripts found no use of it, so it's a ready-made in-game box that no script uses.
* The box's move line 30 is outside the masks of pause mode 3 (`0xBFFFFFFF`) and pause mode 6 (`0x9FEFFF7E`), so it keeps animating and taking input under both.

### Input and pausing

The box doesn't pause anything: `sDialog` and `uGUIDialog` don't touch pause modes, room phases or game-state flags. It reads the shared pad state (`sPad +0xB6C` decide, `+0xB70` cancel, the cursor helpers `0x5EF340`/`0x5EF420`) without consuming it, so *(inferred)* anything else that reads the pad in the same frame also sees the key. The game's callers make it modal themselves. `mes_dialog` pushes the message phase (pause modes 7 and 12: characters and some other lines stop, `cRoomPhaseMain` doesn't run). The profile error freezes everything (see [Freezing](#2-freezing-the-game)). A type-1 status box reads no input at all.

### Our own text

* **Hook `rGUIMessage::getMessage` (`0x887090`)** *(recommended, inferred)*: when `this == *(sGUIMessage +0x158 + 0x11*4)` and the index is one of our ids (for example 23 *Guest joining game*, 24 *Joining game*, 25 *Leave your game and join?*), return our UTF-8 string. Everything else goes to the original. The text must use glyphs the current language's font has; ASCII is safe for the Latin fonts, and `\r\n` breaks lines as in the vanilla messages. Use one id per text, or call `0x5F2270(text, 0x11, id, 1)` to make the box read a changed text again (`force` = 1).
* **Or patch `hd_saveload` in `msg_<lang>.arc`**, as the item box does for `commonmsg` ([Item Box](Item-Box.md#messages-commonmsg-in-msg_langarc)). This gives translations, but the co-op texts would then depend on the seed's archives.
* Arbitrary text without a message id would need the text object (`0x89AFD0`) directly. The cache and language reloads would overwrite it, so this isn't recommended.

## 2. Freezing the game

### What the game does for a system error

`sAccountManager` (`*0xDCBEC0`, DTI `0xDCBE78`, vtable `0xCB4F04`; move `0x402570`) shows *The profile has been changed* and goes to the title. While its state `+0x28` is 2, `0x4021E0` runs on step `+0x2C`:

1. `gameState->flags (sGameState +0x50, getter 0xA885B0) |= 0x8000`, `0x661090` on `*0xDCBEAC` (not decoded; *(inferred)* pad vibration), `open(0x0C, 3, 3, 0, 10, 1)`.
2. Wait until `getResult() != 0`.
3. If the pause menu is open, close it (`0x600F10`), `0x5FCB30`, `flags &= ~0x8000`, `0x5A9FB0`, `*0xDCC130 = 1`, `sArea->changeArea(0xDCC140)` (vtable `+0x28`, the title `aTitle`).

Two systems react to it:

* **`sGamePause` move `0x601610`** (vtable `0xCE5DBC`, slot `0xCE5DD4`, instance `*0xDCBEA8`): each frame, pause mode 3 follows flag `0x8000`. It calls `sGameUnit::setPauseMode(3, on)` (`0x652CE0`, `__thiscall` on `*0xE2D434`, `ret 8`). Mode 3's mask `0xBFFFFFFF` stops **every move line except 30**, the dialog's line. So characters, enemies and the other units stop. (This corrects the old note that mode 3 is the pause menu.)
* **`sRoomControl::move` `0x610BB0`** (vtable `0xCE75D8 +0x18`) returns at once when `sMain +0x60 == 0 && sMain +0x64 != 0` (the unfocused pause), when the pause menu is open (`0x6014B0`: pause mode 6), or when `sAccountManager::isBusy()` (`0x402550`: `+0x28 == 2`) is true. Otherwise it runs the room phase manager (`0x60A230` on `+0xB8`). So room scripts, triggers, phase changes and the TimeAttack countdown (cond 18 `0x5653C0`, which only runs in `cRoomPhaseMain` and also skips while pause mode 0 is on) all stop. The up-cut panel's countdown (`0x65D3E0`) also checks `0x402550` (`0x65DC0A`).

**The pause menu is pause mode 6**, not 3: `sGamePause` opens it in `0x600FF0` (`setPauseMode(6, 1)` and its other effects) and closes it in `0x600F10` / `0x601130`. Mode 6 (`0x9FEFFF7E`) doesn't stop lines 0, 7, 20, 29 and 30.

**Play time** (`sGameState +0x3C`, f32 in 1/30 s, capped at 99:59:59; shown by `0x5F11C0`) counts in `0x59D540` (from `0x404F10`). It skips when `sGameState +0x50` bit `0x10` is set (op `0xFF OmakeStart` sets it, `0xED OmakeEnd` clears it), when the pause menu is open, or in the unfocused pause. The system-error freeze doesn't stop it (flag `0x8000` isn't checked).

### Does the save screen freeze things?

Partly. A typewriter pushes room phase 6. `cRoomPhaseSave` (DTI `0xDD18D0`, vtable `0xCE7198`; enter `0x60B8C0`, update `0x60BA30`) turns pause modes 7 and 8 on (characters stop) and creates `uGUISave` on line `0x16`. While it is the room phase, `cRoomPhaseMain` doesn't run (no scripts, triggers or cond 18). The enter also counts the save (`sGameState +0x38`, the count is undone on cancel). Play time doesn't check the save phase, so *(inferred)* it keeps counting there. The status boxes the save screen opens add no freezing of their own.

### Recipe for the join freeze *(inferred)*

On each PC, while the host's game is being captured, sent and loaded:

| What | How |
|---|---|
| All units except the dialog | `sGameState +0x50 \|= 0x8000`, plus `setPauseMode(3, 1)` in the same frame so the freeze doesn't wait for `sGamePause`'s next move (it would set the same thing) |
| Room scripts, triggers, phase changes, the TimeAttack timer, the up-cut timer | Make `0x402550` return true while frozen: patch its two call sites `0x610C1E` (`sRoomControl::move`) and `0x65DC0A` (`PatchCall`). Don't set `sAccountManager +0x28 = 2` itself: its move would run `0x4021E0` and go to the title |
| Play time | `sGameState +0x50 \|= 0x10` |
| The box | `sDialog::open(0x11, 23 or 24, 1, 0, 0, 1)` with our text; `close()` at the end |
| The pause menu | `sGamePause`'s move (`0x601700`) still opens it on its key while frozen; hold that key back as co-op already does for a spectator's Esc. The inventory and the map are opened by `cRoomPhaseMain`, which is stopped |

Resume: the host sends "resume at T", and each PC clears all of the above on its first frame at or after T. Not checked: sound and BGM, effects and the camera (whether all of them are units on move lines), and a movie or event demo that is already playing (the movie player `*0xDCBEB0` isn't a unit). So a join should wait until the host is in room phase 1 (main) with no event, as the M6 join does.

## 3. The title menu

Title object: vtable `0xCE2A08`, update `0x5EBAD0` (slot `0xCE2A28`, already hooked by co-op), state `+0x27C`.

| State | Handler | What |
|---|---|---|
| 0 / 1 | `0x5EA9E0` / `0x5EC080` | Intro movie `0x2E` (`0x5FC820` on the movie player `*0xDCBEB0`), wait (`0x5FC740`); skipped → `0x5EDA00` (state 6), else state 2 |
| 2 / 3 | `0x5EAE70` / `0x5EC680` | Attract movie `0x2D`, wait; skipped → state 6, else 4 |
| 4 / 5 | inline / `0x5ECDE0` | After the fade, movie `0x2C`, wait → `0x5EDA00` → state 6 |
| 6 | `0x5EB3A0` | Title screen setup; arms the idle timer (`title +0x290` = `+0x294` = 15.0, `+0x29C` = 1) → 7 |
| 7 | `0x5ECEC0` | *Press any key*; when the idle timer runs out: state 2 (attract), or 0 when `0x544C20() == 1` |
| 0x20 | `0x5ED690` | Main menu |
| 0x21 → 0x22 | `0x5EB040`, `0x5EC810` | New Game: difficulty |
| 0x23 → 0x24 → 0x25 | inline, `0x5EDEB0` | Load Game: fade, then the save screen in load mode (`sSaveManager +0x28 = 0`, `0x5D4AD0(1)`) |
| 0x26, 0x29, 0x2B | `0x5EB350`, `0x5EB580`, inline | Options, Extras, Store |

### Main menu (`0x5ED690`)

Cursor `title +0x288`: 0 Load Game, 1 New Game, 2 Options, 3 Extras, and 4 Store only when `title +0x27A == 1` (state 0x2B: `ISteamUtils::IsOverlayEnabled`, then `ISteamFriends::ActivateGameOverlayToStore(GetAppID(), 0)`). Up/down and the mouse move the cursor (item instances at `title +0x304 + i*8`); decide or a click on the selected item picks it (sound `0x800`) and sets the state: 0 → 0x23, 1 → 0x21, 2 → 0x26, 3 → 0x29, 4 → 0x2B. Cancel goes back to *Press any key* (state 6).

**Refusing New Game / Load Game** *(inferred)*: in the existing title-update hook, remember the state before the original runs. If it was 0x20 and is now 0x21 or 0x23 while the guest's link is live, set it back to 0x20 and play `0x805` (the fail sound the item box uses). Nothing else has happened yet at that point: the switch only stores the next state, and the decide sound has already played. This covers keyboard, pad and mouse. The New Game the guest follows doesn't go through this menu (`StartFollowedNewGame` sets up state 0x31's work itself), so it isn't affected.

**Greying the items out: not solved.** Each item is a GUI instance whose look is an animation sequence. `0x5F0620(item, seq, restart)` → `0x881860(seq, 0)` plays 0 normal, 1 cursor arrives, 2 selected, 3 cursor leaves *(inferred from use)*. Whether the title layout has a "disabled" sequence wasn't checked (it needs the title `.gui`). Alternatives: tint the instance (colour objects such as `cGUIObjColorAdjust` exist, untested), or keep the cursor off items 0 and 1.

### The attract demo

Only state 7 has an idle timer; the main menu (0x20) has none. The timer is a cTimer at `title +0x28C` (`0x65E600` advances it): `+0x04` reset value (`title +0x290`), `+0x08` time left (`title +0x294`), `+0x10` flags (`title +0x29C`: 1 running, 2 expired, **4 paused**). To suppress the attract demo while the link is live, set `title +0x29C |= 4` in state 7 (the timer's own pause). Alternatively, put the state back to 7 when it goes 7 → 2 or 7 → 0 (no movie has started yet at that point). The intro movies of states 0–5 still play once at boot; co-op already presses Esc past them.

## 4. Steam

### `steam_api.dll` (FileVersion `02.19.34.93`)

Exports: `SteamAPI_Init`, `SteamAPI_InitSafe`, `SteamAPI_Shutdown`, `SteamAPI_RunCallbacks`, `SteamAPI_RegisterCallback`, `SteamAPI_UnregisterCallback`, `SteamAPI_RegisterCallResult`, `SteamAPI_UnregisterCallResult`, `SteamAPI_GetHSteamUser`, `SteamAPI_GetHSteamPipe`, `SteamAPI_IsSteamRunning`, `SteamAPI_RestartAppIfNecessary`, `SteamClient`, `SteamUser`, `SteamFriends`, `SteamUtils`, `SteamMatchmaking`, `SteamMatchmakingServers`, `SteamNetworking`, `SteamUserStats`, `SteamApps`, `SteamRemoteStorage`, `SteamScreenshots`, `SteamHTTP`, `SteamUGC`, `SteamAppList`, `SteamMusic`, `SteamController`, `SteamUnifiedMessages`, the `SteamGameServer*` set and a few others. There's no flat API (`SteamAPI_ISteam*`).

Interface strings: `SteamClient014`, `SteamUser017`, `SteamFriends014`, `SteamUtils007`, `SteamMatchMaking009`, `SteamMatchMakingServers002`, `SteamNetworking005`, `SteamGameServer012`, `SteamGameServerStats001`, `STEAMAPPS_INTERFACE_VERSION006`, `STEAMUSERSTATS_INTERFACE_VERSION011`, `STEAMREMOTESTORAGE_INTERFACE_VERSION012`, `STEAMUGC_INTERFACE_VERSION002`, `STEAMHTTP_INTERFACE_VERSION002`, `STEAMSCREENSHOTS_INTERFACE_VERSION002`, `STEAMMUSIC_INTERFACE_VERSION001`, `STEAMAPPLIST_INTERFACE_VERSION001`, `STEAMUNIFIEDMESSAGES_INTERFACE_VERSION001`. That set is **Steamworks SDK 1.29** (1.30 has `SteamClient015`). `SteamFriends014`, `SteamMatchMaking009` and `SteamUtils007` are the same from 1.29 to 1.31. `ISteamApps006` has no `GetLaunchCommandLine` (added later), so the loader reads the command line with `GetCommandLineW`.

### Vtable indices (SDK 1.29 headers; no overloads in these classes)

`ISteamFriends014`:

| # | Method | | # | Method |
|---|---|---|---|---|
| 0 | `GetPersonaName()` → `const char*` | | 27 | `ActivateGameOverlayInviteDialog(CSteamID lobby)` (used: bot `CoopTest` 13) |
| 3 | `GetFriendCount(int flags)` | | 37 | `SetRichPresence(const char* key, const char* value)` → bool |
| 4 | `GetFriendByIndex(int i, int flags)` → CSteamID | | 38 | `ClearRichPresence()` |
| 5 | `GetFriendRelationship(CSteamID)` | | 39 | `GetFriendRichPresence(CSteamID, const char* key)` → `const char*` |
| 6 | `GetFriendPersonaState(CSteamID)` | | 40 | `GetFriendRichPresenceKeyCount(CSteamID)` |
| 7 | `GetFriendPersonaName(CSteamID)` → `const char*` | | 42 | `RequestFriendRichPresence(CSteamID)` |
| 8 | `GetFriendGamePlayed(CSteamID, FriendGameInfo_t*)` → bool | | 43 | `InviteUserToGame(CSteamID, const char* connect)` → bool |
| 22 | `ActivateGameOverlay(const char* dialog)` | | 25 | `ActivateGameOverlayToStore(AppId_t, EOverlayToStoreFlag)` |
| 23 | `ActivateGameOverlayToUser(const char*, CSteamID)` | | | |

Checked again against the SDK 1.29a header (rlabrecque mirror, commit `279af318`): `ISteamFriends` has no `#if` and no overloads; 3 `GetFriendCount`, 4 `GetFriendByIndex` (hidden return pointer), 27 `ActivateGameOverlayInviteDialog`, 37 `SetRichPresence`, 39 `GetFriendRichPresence`, 43 `InviteUserToGame`; `ISteamMatchmaking` 16 `InviteUserToLobby`. `GameOverlayActivated_t` = `{u8 m_bActive}`, `GameRichPresenceJoinRequested_t` = `{CSteamID; char[256]}`. The loader uses 3, 4, 7, 27, 37, 39 and Matchmaking 13-25, 28, 31-35.

`ISteamMatchmaking009`:

| # | Method | | # | Method |
|---|---|---|---|---|
| 13 | `CreateLobby(ELobbyType, int maxMembers)` → `SteamAPICall_t` (`LobbyCreated_t`, 513) | | 20 | `SetLobbyData(CSteamID, const char* key, const char* value)` → bool |
| 14 | `JoinLobby(CSteamID)` → `SteamAPICall_t` (`LobbyEnter_t`, 504) | | 28 | `RequestLobbyData(CSteamID)` → bool |
| 15 | `LeaveLobby(CSteamID)` | | 33 | `SetLobbyType(CSteamID, ELobbyType)` |
| 16 | `InviteUserToLobby(CSteamID lobby, CSteamID user)` → bool | | 34 | `SetLobbyJoinable(CSteamID, bool)` → bool |
| 17 | `GetNumLobbyMembers(CSteamID)` | | 35 | `GetLobbyOwner(CSteamID)` → CSteamID |
| 18 | `GetLobbyMemberByIndex(CSteamID, int)` → CSteamID | | 31 / 32 | `SetLobbyMemberLimit` / `GetLobbyMemberLimit` |
| 19 | `GetLobbyData(CSteamID, const char* key)` → `const char*` | | | |

`ISteamUtils007`: 9 `GetAppID`, 11 `IsAPICallCompleted(SteamAPICall_t, bool* failed)`, 12 `GetAPICallFailureReason`, 13 `GetAPICallResult(SteamAPICall_t, void* result, int size, int expectedCallback, bool* failed)`, 17 `IsOverlayEnabled`. `ISteamUser017`: 2 `GetSteamID` (already in `steam_abi.h`).

Calling notes (MSVC x86, as in `steam_abi.h`): `CSteamID` arguments go by value (8 bytes on the stack). Methods that **return** a `CSteamID` (`GetFriendByIndex`, `GetLobbyMemberByIndex`, `GetLobbyOwner`) use a hidden return pointer, like `GetSteamID`. `SteamAPICall_t` (u64) comes back in `edx:eax`. The game's own calls match these indices: Friends `+0x1C` (7), `+0x0C` (3), `+0x64` (25); Utils `+0x10` (4 `GetIPCountry`), `+0x24` (9), `+0x44` (17); Matchmaking `+0x44` (17), `+0x4C` (19), `+0x70` (28), `+0x80` (32).

`ELobbyType`: 0 Private, 1 FriendsOnly, 2 Public, 3 Invisible. Callback ids: friends base 300, matchmaking base 500. `GameOverlayActivated_t` 331, `GameLobbyJoinRequested_t` 333 (`CSteamID lobby, friend`: 16 bytes), `GameRichPresenceJoinRequested_t` 337 (`CSteamID friend; char connect[256]`: 264 bytes), `LobbyInvite_t` 503, `LobbyEnter_t` 504 (24 bytes with the Windows pack 8), `LobbyDataUpdate_t` 505, `LobbyCreated_t` 513 (`EResult`, `u64 lobby`: 16 bytes). The SDK 1.29 limits are 20 rich presence keys, 64-byte keys and 256-byte values.

### Callbacks and call results in the old DLL

The game's own objects match `steam_abi.h`'s `CallbackBase`:

* **Callback** (game vtables `0xCF87E4` / `0xCF87F0`): `[0]` `Run(void* param, bool ioFailure, SteamAPICall_t)` (`0x682840`, `ret 0x10`), `[1]` `Run(void* param)` (`0x67BD70`), `[2]` `GetCallbackSizeBytes()` (`0x682610` returns 16 for callback 333). Fields: `+0x04 u8 flags`, `+0x08 int id`, then the game's `+0x0C` object and `+0x10` member function. Registered with `SteamAPI_RegisterCallback(cb, id)` (cdecl).
* **Call result** (`0x7121B0`, the game's `CCallResult::Set`): the same base with `+0x10 u64 hAPICall`, `+0x18` object, `+0x20` member. `SteamAPI_UnregisterCallResult(cb, old)` if one is set, then **`SteamAPI_RegisterCallResult(cb, hAPICall)`** (cdecl, the u64 as two dwords). The SDK's constructor sets `id` (`+0x08`) to the result's callback id (513 for `LobbyCreated_t`, 504 for `LobbyEnter_t`); `GetCallbackSizeBytes` returns that struct's size. `SteamAPI_RunCallbacks` calls `[0]` on the game thread *(inferred: the SDK's `CCallResult::Run` clears its own handle, so the DLL drops the registration after it fires)*.

So call results work like `SteamGameThreadTick`'s callbacks: register on the game thread (the DLL's tables aren't locked) and run inside the game's `SteamAPI_RunCallbacks`. Polling `ISteamUtils007::IsAPICallCompleted` / `GetAPICallResult` from the network thread needs no registration at all *(inferred to be thread-safe like the other interface calls the link makes)*.

### What `re0hd.exe` does with Steam

Callbacks the game registers (all sites of `SteamAPI_RegisterCallback`):

| Id | Struct | Handler | Where |
|---|---|---|---|
| 304 | `PersonaStateChange_t` | `0x682750` (counts changes with flag `0x200`) | `0x682240`: an MT Framework Steam lobby helper (vtable `0xCF87FC`, instance `*0xDDCC44`, created by `0x708AF0`) |
| 1101 | `UserStatsReceived_t` | `0x682770` | `0x682240` |
| **505** | `LobbyDataUpdate_t` | `0x682700`: for the lobby saved by 333, parses the MT keys (`0x708D40`: `SlotPublicMax`, …) into `+0x248`, sets `+0x3D8`, `+0x3D9` = parse result | `0x682240` |
| **333** | `GameLobbyJoinRequested_t` | `0x682680`: saves the lobby id (`+0x240`, `+0x3C0`), sets `+0x3D0 = 1`, calls `RequestLobbyData(lobby)` | `0x682240` |
| 1102, 1103 | `UserStatsStored_t`, `UserAchievementStored_t` | `0x7143E0` | `0x7142D0` (achievements) |

An MT network session (`0x715FA0`, vtable entry `0xCFB888`) reads the lobby helper's join data (`0x682A90`, `0x682D10`) and joins through MT code (`0x7189F0`), or reports error `0x80000052`. Whether any such session exists in RE0 (no online mode) wasn't determined. *(inferred)* It's probably inert, but **a lobby invite accepted in a running game also reaches the game's own handler**, which requests the lobby's data. Our lobby has none of the MT keys.

ISteamFriends calls in the exe: `GetFriendPersonaName` (`0x711E0F`, MT network), `GetFriendCount` (near `0x716158`), `ActivateGameOverlayToStore` (title Store item). **No rich presence calls, no `GameOverlayActivated_t` handler, no `GameRichPresenceJoinRequested_t` handler.** The game doesn't pause for the overlay. The only "pause" it has is the unfocused pause (`sMain +0x64`, checked with `+0x60` by room control and play time), and *(inferred)* the overlay doesn't take window focus. So nothing in the game clashes with our rich presence or callback 337.

### Invites: connect string or lobby?

**Documented** ([ISteamFriends](https://partner.steamgames.com/doc/api/ISteamFriends), [ISteamMatchmaking](https://partner.steamgames.com/doc/api/ISteamMatchmaking), [Matchmaking & Lobbies](https://partner.steamgames.com/doc/features/multiplayer/matchmaking)):

* `SetRichPresence("connect", s)`: "contains the command-line for how a friend can connect to a game. This enables the 'join game' button in the 'view game info' dialog, in the steam friends list right click menu, and on the players Steam community profile." Rich presence "is automatically shared to all friends playing the same game". So `connect` makes the game joinable by **every** friend who sees it.
* `InviteUserToGame(friend, connectString)`: "Invites a friend … to the current game using a special invite string. If the target user accepts the invite then the pchConnectString gets added to the command-line when launching the game. If the game is already running for that user, then they will receive a `GameRichPresenceJoinRequested_t` callback with the connect string." It fails only for an invalid id, a non-friend or a too-long string. **No lobby and no `connect` key are needed.**
* `GameRichPresenceJoinRequested_t` (337) is "Called when the user tries to join a game from their friends list or after a user accepts an invite by a friend with InviteUserToGame". `GameLobbyJoinRequested_t` (333) is for lobbies: the game "will be automatically launched with the command line parameter `+connect_lobby <64-bit lobby Steam ID>`" if it isn't running.
* `ActivateGameOverlayInviteDialog(lobby)` "Activates the Steam Overlay to open the invite dialog. Invitations sent from this dialog will be for the provided lobby": the overlay's friend picker needs a lobby.
* `k_ELobbyTypePrivate`: "The only way to join the lobby is from an invite." `k_ELobbyTypeFriendsOnly`: "Joinable by friends and invitees".
* "Be sure your app implements `ISteamApps::GetLaunchCommandLine` so you can disable the popup warning when launched via a command line." That setting is the app's (Capcom's) partner configuration, not something a mod can change. *(inferred)* A guest whose game is launched by an invite may see Steam's launch-options warning first.

**Not documented** (in the pages read): what makes the friends list's own right-click invite entry appear. **Answered from Steam's client code** ([Inviting](#inviting-the-friends-list-and-the-invite-dialog)): a lobby Steam puts in the persona (not a private one), `connect_private` or `connect`. The old inference (any lobby) was wrong for private lobbies.

**Recommendation** *(inferred)*:

* **Option A1, no lobby:** a host-side friend picker (`GetFriendCount(k_EFriendFlagImmediate = 4)`, `GetFriendByIndex`, `GetFriendPersonaName`, `GetFriendGamePlayed` for "in RE0"), drawn by the loader. Then `InviteUserToGame(friend, "+biorand_join <host id64> <loader hash>")`, and never set `connect`. This is invite-only: only the invited friend gets the string. Steam doesn't stop someone from typing the string by hand, but the host's link already accepts only the expected SteamID (`peer_steamid`, set from the invite). The guest gets the string in `GetCommandLineW` or callback 337, which nothing in the game handles. The cost: our own picker UI.
* **Option A2, private lobby:** `CreateLobby(k_ELobbyTypePrivate, 2)`, `SetLobbyData("enhanced_coop", "<protocol>/<hash>")`, `ActivateGameOverlayInviteDialog(lobby)` (Steam's own friend picker). The guest gets `+connect_lobby <id>` or callback 333, `JoinLobby`, checks the data and uses `GetLobbyOwner`. The cost: the game's own 333/505 handlers also react (request lobby data, set its join flags; see above). That is harmless only if no MT session reads them, which isn't verified.
* Either way, put the loader hash in the connect string or the lobby data, so a mismatched guest is refused before it connects (the handshake checks it again).

## Open questions (need the game)

Answered in game (see [Implementation](#implementation-176)): the box draws during gameplay (also while flag `0x8000` is set) and over the logos; under the freeze the picture, the players and play time stop, the sound goes on, and a movie keeps its sound. Gone through on 16 Dec 2026 with the Steamworks docs ([ISteamMatchmaking](https://partner.steamgames.com/doc/api/ISteamMatchmaking), [ISteamFriends](https://partner.steamgames.com/doc/api/ISteamFriends), [steam_api](https://partner.steamgames.com/doc/api/steam_api), [Matchmaking](https://partner.steamgames.com/doc/features/multiplayer/matchmaking), [ISteamApps](https://partner.steamgames.com/doc/api/ISteamApps)) and the code:

* Does a type-1 box opened during gameplay (room phase 1) draw above the HUD and fade, and does it animate while flag `0x8000` is set? **Needs the game** (a look, one PC; no Steam needed). Less pressing now: since protocol 19 only the guest's ~0.4 s settle and the knock's question freeze.
* Under flag `0x8000` + the room-control stop + flag `0x10`: do BGM, sound effects, effects and the camera stop? Does anything still advance? **Partly answered** (above): the sound goes on, the picture, the players and play time stop. The enemies are units and stop with them. BGM against sound effects and the results' timer weren't told apart. Moot for the host since protocol 19.
* ~~Does the friends list show *Invite to Game* with only a private lobby?~~ No (seen); `connect_private` gives *Invite to Play* ([Inviting](#inviting-the-friends-list-and-the-invite-dialog)). `connect_private` isn't in the docs (they list `status`, `connect`, `steam_display`, `steam_player_group`, `steam_player_group_size`); it comes from Steam's client code.
  * **Does accepting it launch RE0 with the string?** The docs say yes for `InviteUserToGame`: "If the target user accepts the invite then the pchConnectString gets added to the command-line when launching the game", and callback 337 if the game runs. *Invite to Play* sends `InviteToGame(friend, that string)` (Steam's client code), so the same is expected. **Needs a real two-account test** (checklist 3).
  * **The launch-options warning:** the docs say "Be sure your app implements ISteamApps::GetLaunchCommandLine so you can disable the popup warning when launched via a command line". That is the app's own setting (*Use launch command line*, Capcom's), so a mod can't change it. A warning is likely on a cold start; **needs the test** to see it.
  * **Does Steam refuse a private lobby without a lobby invite?** The docs say `k_ELobbyTypePrivate`: "The only way to join the lobby is from an invite". They don't say which `EChatRoomEnterResponse` a refused join gets: 2 *DoesntExist*, 3 *NotAllowed* or 5 *Error*. The knock (`not let in (a private lobby needs a lobby invite): knocking …`) runs on any response but 1 (success) and 4 (full), so the guest gets in either way. **Needs the test** to record the number (checklist 2a).
* ~~Does the game's MT lobby helper (`*0xDDCC44`) ever start a session that acts on `GameLobbyJoinRequested_t` (`0x715FA0`)?~~ **Moot (code):** the loader replaces the game's 333 handler (`0x682680`) with a jump to its own (`lobby::HookGameJoinHandler`, checked against the original bytes `56 8B 74 24 08`). So the game never saves the lobby id, sets `+0x3D0` or requests the lobby data, and the MT session has nothing to join. The start-up line says whether the hook went in: `The game's lobby-join handler (0x682680): replaced`.
* Does the title layout have a disabled animation for the main menu items? **Needs the title `.gui`** (not a Steam question). Until then the items stay as they are, refused with the fail sound.
* **New: does the connection use `SteamNetworkingMessages002`?** The log says which interface it uses (`steam: ready (<interface>, channel …)`). **Needs the test** (checklist 1).

## Checklist for the next two-account session (Ted and Emily)

Two PCs, two Steam accounts that are friends, both with the same loader build (from `coop` once `t3/coop-session-2` is merged, protocol 19). No `--host` / `--join` on the command line and no `[coop]` lines in `enhanced-debug.ini`. After each step, copy the `invite:`, `join:` and `steam:` lines of both `enhanced.log` files (`Select-String 'coop: (invite|join)|steam:' enhanced.log`) into the notes. Each log shows a friend as `#xxxx`, never a SteamID or a name.

1. **Start both.** Look for `our private lobby #xxxx is open: data 4/4 set; read back: …`, `rich presence connect_private = +connect_lobby #xxxx …: SetRichPresence true`, `The game's lobby-join handler (0x682680): replaced`, and `steam: ready (<interface>, …)`. Note the interface.
2. **Ted's game in a room, Emily's at the title.** Ted: friends list → Emily → *Invite to Play*. Emily accepts.
   * 2a. Emily's log shows `join request from Steam (callback 337, Invite to Play)`, then either `entered lobby #xxxx: ok (response 1)`, or a refusal (note the **response number**) followed by `knocking` → Ted's `friend #xxxx knocked on our lobby … InviteUserToLobby true` → Emily's `entered … ok`. The number settles whether Steam enforces the private lobby.
   * 2b. **The live join:** Ted keeps walking (and fights, opens a door) while Emily loads. Ted's game must not stop. Ted's log shows `the guest joins: this game plays on while it loads`, then `the guest is in (this game played on): resume sent`. Emily's shows `the host sends its save record for our join (it plays on meanwhile)`. Afterwards both should see the same room, items and enemies. Watch for `resync` lines in the first 30 s: a few `room … applied (…, reason 2)` right after the join are expected, but repeats aren't.
3. **Emily's game closed.** Ted invites again; Emily accepts from the Steam notification. Does Steam start RE0? Note any **launch-options warning** (its text). Emily's log should show `started by an accepted invite (+connect_lobby #xxxx)`.
4. **Emily in her own game.** Ted invites; Emily gets the Yes/No. No → Ted sees *Emily didn't join*. Invite again, Yes → Emily's game goes to the title and loads Ted's, and Ted keeps playing throughout.
5. **A drop.** Emily quits mid-game (the window's X). Ted sees *… left the game.* and plays on alone. Then Ted invites again: the re-formed session should give each the character they had (`this game plays …: it keeps that one` if Ted was alone in a split).
6. **Roles swapped.** Emily hosts and invites Ted; repeat 2b once.
7. **Latency.** Over the internet (not the same network), note `rtt` in the `coop: net connected rtt … ms` lines every 5 s, and whether the partner's movement or the enemies stutter.
8. **Things to report** (with the log lines): any *Couldn't join* box (and `backed out` or `failed` lines), a join that took longer than ~15 s, anything that differs between the two screens after a join, and any `ASSERT` or `CRASH` line.
