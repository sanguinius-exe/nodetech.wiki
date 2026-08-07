# World Grid

Every world is a fixed-size grid, and every node occupies exactly one slot on it.

## Setting it up

`new-world <name> <width> <height> [start_year]` — width and height are now required arguments. They define the valid range of node positions: `x` from `0` to `width - 1`, `y` from `0` to `height - 1`.

## Placing nodes

`create <id> <x> <y>` — position is required at creation and can't be changed afterward (there's no `move`/`setposition` command). Three things get checked before the node is created:

- **The position must be inside the grid.** `create tile_1 50 50` on a 10×10 world is rejected.
- **The slot must be empty.** Two nodes can never occupy the same `(x, y)` — `create` is rejected if another node is already there.
- **The ID must be unique**, same as before the grid existed.

## Auto-connecting neighbors

This is the part that changed how `connect` behaves: **creating a node automatically connects it to any existing node in an orthogonally adjacent slot** — up, down, left, right. No diagonals. So if you've already got a node at `(2, 2)` and you `create` one at `(3, 2)`, they're connected the moment the second one is created — you don't need to also run `connect`.

`connect`/`disconnect` still work exactly as before, and they're still the right tool for:
- Linking two nodes that *aren't* grid-adjacent (a bridge, a sea route, a tunnel — whatever your game's fiction calls for).
- Removing a connection that was auto-created, if you want two neighbors to *not* be linked (a mountain range blocking passage, say).

The grid only decides adjacency at the moment a node is created — it doesn't continuously enforce or recompute `connected_tiles` afterward, so nothing breaks if you manually disconnect two grid-adjacent nodes.

## Seeing the grid: `map`

```
map
```

Prints the whole grid as ASCII, row by row, with a legend underneath:

```
     0  1  2  3  4  5
  0  A  .  .  .  .  .
  1  .  A  B  .  .  .
  2  .  C  .  .  .  .
  3  .  .  .  .  .  .
  4  .  .  .  .  D  .

Legend:
  A = armory (0, 0) - unclaimed, PLAINS
  A = a (1, 1) - unclaimed, PLAINS
  B = b (2, 1) - unclaimed, PLAINS
  C = c (1, 2) - unclaimed, PLAINS
  D = d (4, 4) - unclaimed, PLAINS
```

Each occupied slot shows the **uppercase first letter of the node's ID**; empty slots show `.`. Since it's only one letter, two nodes that start with the same letter (like `armory` and `a` above) look identical on the grid itself — that's what the legend is for, it's not just decoration. Row/column numbers along the edges let you read off coordinates directly. `view <id>` and `list` also show each node's `(x, y)` if you just need one node's position rather than the whole picture.

## What this doesn't do

- No diagonal adjacency — only the 4 orthogonal directions auto-connect.
- No moving a node once placed.
- `map`'s cell only shows a single letter — for anything beyond "does this shape look right," use `view <id>` on the specific node(s) you care about.
- A world loaded from a save file made before the grid existed defaults every node to `(0, 0)` (see [[Save System]]) — loading doesn't re-run the one-node-per-slot check that `create` does, so those nodes can end up stacked on the same slot. Nothing breaks, but `map` will only show one of them there.
