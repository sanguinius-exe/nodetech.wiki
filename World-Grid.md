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

## Railroads

A railroad always runs *along* an existing connection — `build-railroad <id1> <id2>` refuses if the two nodes aren't already `connect`ed, and `disconnect` removes any railroad on that link at the same time (a railroad can't outlive the connection it's on). Railroads aren't cosmetic: they're what lets a country pool supply across a wider network instead of every division being limited to its own tile's output — see [[Supply and Logistics]].

## Seeing the grid: `map`

```
map
```

Writes a colored, interactive HTML map to `~/proppunk game files/map.html` and opens it in your default browser — no ASCII art or single-letter legend to decode.

- Every tile is colored by its owning country, picked from a 30-color palette so that two countries whose territory actually touches somewhere on the grid never get the same color (a graph-coloring assignment, not a naive cycle-by-creation-order — see [[Architecture]]); unclaimed and empty slots are a neutral gray.
- Hover any tile to see its full stats — ID, position, country, terrain, population, economic output — in a side panel.
- When nothing's hovered, that same side panel shows every country's live GDP and population instead.
- A legend below the grid maps each color back to its country name.

If you're running the [[browser terminal|Web Terminal]] instead of the local CLI, `map` renders inline next to the terminal rather than opening a separate tab, with pan/zoom and a railroad overlay toggle — see [[Web Terminal]] for what that adds. `view <id>` and `list` still show a node's `(x, y)` in plain text if you just need one node's position without opening the map at all.

## What this doesn't do

- No diagonal adjacency — only the 4 orthogonal directions auto-connect.
- No moving a node once placed.
- A world loaded from a save file made before the grid existed defaults every node to `(0, 0)` (see [[Save System]]) — loading doesn't re-run the one-node-per-slot check that `create` does, so those nodes can end up stacked on the same slot. Nothing breaks, but `map` will only show one of them there.
