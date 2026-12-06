# Graph design

The map schema (`src/BioRand.RE0/data/map.json`) and how it becomes a BioRand.Common routing graph. It is based on classic `staging`'s `meta/re1/rdt.json`, with RE0 additions for Rebecca and Billy.

Code: `src/BioRand.RE0/Mapping` (schema, validator) and `src/BioRand.RE0/Randomization` (`KeyGraph`, `KeyRandomizer`, `ItemRandomizer`). A worked example is the invented test map `test/BioRand.RE0.Tests/data/sample-map.json`. The real map stays empty until the room, item and door research is done.

## Schema

```jsonc
{
  "items": {                       // game item ID -> definition
    "2":  { "name": "Handgun", "kind": "weapon/handgun", "max": 15, "ammo": [11] },
    "11": { "name": "Handgun Bullets", "kind": "ammo/handgun", "max": 60 },
    "21": { "name": "Green Herb", "kind": "health/green" },
    "30": { "name": "Ink Ribbon", "kind": "ink", "max": 5 },
    "40": { "name": "Brass Key", "kind": "key/reusable" }
  },
  "characters": {                  // where each character becomes available
    "rebecca": { "join": "platform", "inventory": [{ "item": 2, "count": 15 }] },
    "billy":   { "join": "waiting-room" }
  },
  "splits": {                      // forced partner splits (story events)
    "cave-in": {
      "from": "control-room",      // together room where the split event happens
      "requires": ["flag(power)"],
      "sides": {
        "rebecca": { "begin": "lower-lab", "end": "lab-lift" },
        "billy":   { "begin": "sewer",     "end": "sewer-exit" }
      }
    }
  },
  "rooms": {
    "concourse": {                 // key: unique graph node name
      "id": "...",                 // game room ID (defaults to the key)
      "name": "Concourse",
      "tags": ["save"],
      "character": "rebecca",      // optional: only this character can be in this node
      "split": "cave-in",          // optional: node is one side of a split (needs "character")
      "doors": [
        { "target": "ticket-office", "kind": null, "id": 3, "requires": ["item(40)"] }
      ],
      "items": [
        { "id": 0, "item": 21, "count": 1, "requires": ["character(billy)"], "group": 0, "optional": false }
      ],
      "flags": [{ "name": "power", "requires": ["item(42)"] }]
    }
  }
}
```

### Items

| `kind` | Use |
|--------|-----|
| `weapon/<group>[/<variant>]` | One weapon per `<group>` is placed. `ammo` lists the ammo item IDs it fires. |
| `ammo/*`, `health/*`, `ink` | Item pool, weighted by `items/distribution/{kind}`. |
| `key/reusable`, `key/consumable`, `key/removable` | Placed by the route finder (`KeyKind`). `amount` sets the stack placed. |

`max` is the stack or magazine size. `group` is a key group (bits 0–7, as in classic). A key fits a location only if the location's `group` has all the key's bits. Bits 8 and above are reserved for split sides (see below).

### Rooms

* A room key is a graph node, not necessarily a whole game room. A game room visited alone during a split and again together afterwards is two nodes with the same `id`.
* **Tags**: `begin` (exactly one), `end` (exactly one), `save` (typewriter), `safe`, `box` (kept for parity; RE0 has no item box), `segment-end` (for door rando).
* **Item location ID** is `{room key}/{id}`. `id` is unique within the room. `item`/`count` are the vanilla contents. `optional` locations never hold keys and are filled last.
* **Flags** are world-state nodes set from a room (switches, puzzles, cutscenes). Graph: `BlockedDoor(room, flag, requires)`. A flag node can not be walked back out of. With a two-way `Door` (as classic does), two rooms that set the same flag would be connected through the flag node, and the route finder could skip the locked doors between them and place a key behind the door it opens.

### Doors

`kind` as in classic:

| `kind` | Graph edge |
|--------|------------|
| (none) | `Door` (two-way, requirements usable from either side) |
| `unblock`, `unlock` | `BlockedDoor` (opened from this side only) |
| `locked` | ignored from this side (the other side lists `unlock`) |
| `blocked` | ignored |
| `oneway` | `OneWay` (there is another way back) |
| `noreturn` | `NoReturn` (new segment) |

Doors are listed on both sides with the same requirements. `id` is the game exit ID, for door rando later.

### Requirements

| Syntax | Meaning | Graph |
|--------|---------|-------|
| `item(n)` | key item `n` | `Requirement(Key)` |
| `flag(name)` | a room flag is set | flag node |
| `room(key)` | a node has been visited (e.g. unlocked from the other side) | room node |
| `character(rebecca\|billy)` | only that character can do this (Billy pushes, Rebecca mixes, crawl spaces) | character node |
| `together(split)` | the partners have met again after a split | together node |

## Characters and splits

For the verified Normal-campaign split/rejoin timeline, character-only actions, co-op gates, same-room barriers, and lift allowlists, see [[Billy and Rebecca Splits]].

### Characters

`characters.<name>.join` is the room where the character becomes available. RE0 starts with Rebecca alone, so a Billy-only item in a room Rebecca can reach first (`"requires": ["character(billy)"]`) is only collected after Billy joins.

Graph: `BlockedDoor(joinRoom, character(name))`. A `character(x)` requirement becomes a requirement on that node, except in rooms that can only be reached once `x` has joined. Those are found with a reachability search from `begin` that avoids the join room, edges requiring `x`, and splits. This matters because the route finder forgets visited nodes after a no-return edge.

A room with `character` but no `split` is a **voluntary solo area**, such as a crawl space or a lift only one character fits in. The character can walk back, so items can be handed over at any time and no extra constraint is needed. The validator rejects a `character(y)` requirement in a room that only `x` can be in.

### Forced splits

A split is a story event that sends the partners to different areas until they meet again. While apart, **items held by one character cannot satisfy the other's requirements**.

Graph encoding, without changing BioRand.Common:

1. **Split hub**: `NoReturn(from, split(name), requires + character(rebecca) + character(billy))`, then `Door(split(name), side.begin)` for each side. Both sides are in one route-finder subgraph. The no-return edge means items left behind before the split are not counted.
2. **Rejoin**: `BlockedDoor(rebeccaEnd, together(name), Requirement(billyEnd))`. The `together(name)` node is reached only when both end rooms are reached.
3. **Boundary rule** (validator): every door from a split-side node to any node outside that side, or into a side from outside, must require `together(name)`. Each side is therefore closed until the partners rejoin.
4. **Side key groups**: each side gets its own group bit, `1 << (8 + 2·splitIndex + characterIndex)` with rebecca = 0 and billy = 1. Locations in a side carry that side's bit. A key required on any edge in a side gets that side's bit. `FindAvailableSlots` only places a key at a location with all its bits, so **a key needed by Billy during the split can only be placed on Billy's side of that split**, and the same for Rebecca.
5. **Same key on two sides** (validator): a key item needed on both sides of one split, or on sides of two different splits, is a map error. Its group would need two side bits, and no location has both. If the game really needs that, use two key items.

#### Why this is sound

* World state (`flag`, `room`, `together`) is shared, so it is fine that the hub connects both sides in the route finder. Billy draining the water can open Rebecca's lift.
* Keys are the only per-character state. By (4), any key one side needs is found on that side, so it never has to cross while the partners are apart.
* Keys found on a side can be used together after the rejoin, since the together area is only reachable through `together(name)` by (3).
* Keys found before the split are never relied on during it. Bits (4) keep split keys out of pre-split locations, and the no-return edge (1) drops non-guaranteed keys. So the player is never required to have handed the right item to the right partner before a split they could not foresee.

The tests check this with an independent playthrough checker, which keeps a separate key pool per split side, over 1000 seeds of the sample map. They also check that a map is reported unsolvable when Billy's side has no location for his key.

#### Limitations

* `flag(x)` and `room(x)` requirements are not carried across a no-return edge or split by the route finder (as in classic). Set and use them in the same segment, or put them on the path to the no-return edge.
* Keys from before a split never count for the split, even if the player could hand them over. A per-split `"handover": true` option could relax this later.
* A key needed on a split side can not also be needed before that split (it has to be found on the side). The route finder reports such a map as unsolvable.
* At most 11 splits (group bits 8–31).

## Pipeline

`Re0Randomizer` → `Re0Generator.Generate(map, config, seed)`:

1. **Key randomizer**: `KeyGraph.Build(map)` (validates the map first), then `graph.GenerateRoute(seed, RouteFinderOptions)`. It fails with `RandomizerUserException` after 1000 dead ends, if not all nodes are visited, or if `RouteSolver` reports a possible softlock. Output: key placements in route order.
2. **Item randomizer** (classic `ItemRandomizer`): one weapon per enabled weapon group, skipping groups already in a starting inventory. The rest is ammo, health and ink by distribution weight, with ammo only for weapons that are placed or in an inventory, stack sizes from config, and anything left empty. Optional locations come last.
3. Output: placements (`location → item ID, count`) and a spoiler log (`biorand/log.txt` in the zip). Writing placements into game files is separate work that depends on the item format research.

Seeds are derived per stage (`key`, `item`) with a stable hash, so changing item options does not move keys.

### Config keys

Generated from the map's item definitions:

| Key | Default |
|-----|---------|
| `items/weapon/enabled/{kind}` | `true` |
| `items/weapon/initial/min/{kind}`, `.../max/{kind}` | `0`, `max` (a min above the max is used as both) |
| `items/stack/min/{kind}`, `items/stack/max/{kind}` (ammo, ink) | `1`, `min(15, max)` |
| `items/distribution/{kind}` (ammo, health, ink) | `0.5` (ink `0.2`) |

Starting inventory stays vanilla.

## Door randomization (later)

The schema already carries door `id`, `kind`, `segment-end` and `save`. Solo/coop door rando filters rooms by `character`: solo keeps only rooms Rebecca can do alone.
