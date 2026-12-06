# Graph design

Draft. Final design is tracked in the graph design issue.

## Base: classic `rdt.json` style

Based on `biorand/classic` `staging`, file `meta/re1/rdt.json`:

* Top level: `beginEndRooms`, `items` (id → `kind`: `weapon/*`, `ammo/*`, `health/*`, `key/consumable|reusuable|removable`), `enemies`, `characters`, `rooms`.
* Room: `name`, `tags` (`save`, `box`, `safe`, `begin`, `end`, `segment-end`, `connect-out`, `connect-back`, `lock-priority`), `doors[]`, `items[]`, `enemies[]`, `flags[]`.
* Door: `target "ROOM:door"`, `kind` (`blocked`, `unblock`, `locked`, `unlock`, `oneway`, `noreturn`), `lockId`/`lockKey`, `requires2`, `randomize`, `noUnlock`, `allowedLocks`.
* Requirements: `item(n)`, `flag(NAME)`, `room(key)`.
* Filters: `player`, `scenario`, `doorRando`.

The map is converted to a graph with BioRand.Common `GraphBuilder` (`.Key`, `.Room`, `.Item`, `.Door`, `.OneWay`, `.NoReturn`, `.BlockedDoor`) and solved with `graph.GenerateRoute(seed)`.

## RE0 additions

* **`character(rebecca|billy)`**: an edge or item location that only that character can traverse or collect. This covers Billy-only pushes, Rebecca-only mixing, and crawl spaces.
* **Together flags**: the story beats where the pair split and rejoin become flag nodes. Items in one character's possession can only satisfy the other character's requirements while a "together" flag is in effect.
* **Typewriter**: the `save` tag. Door rando guarantees one reachable from each segment start.
* **Solo / coop**: filter `doorRando` plus a room tag meaning "needs both characters". Solo excludes those rooms from door rando.
