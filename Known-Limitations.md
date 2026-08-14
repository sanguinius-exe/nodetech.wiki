# Known Limitations

An honest list of what nodetech doesn't do (yet), so you don't go looking for behavior that isn't there.

## Gameplay

- **No combat.** Divisions — including air force ones — can occupy the same node from opposing countries and nothing resolves the conflict. It's a logistics/data layer right now, not a battle system.
- **No AI opponents, diplomacy, or multiplayer/networking.** It's a single local session, one player driving every side.
- **No moving a node once placed.** Position is set once at `create` and there's no `move`/`setposition` command. Grid-neighbor auto-connection also only happens at creation time — nothing re-derives connections afterward if you manually disconnect a pair, or would reconnect them if a node could move.
- **No diagonal adjacency.** Auto-connecting neighbors only checks the 4 orthogonal directions; diagonal neighbors need a manual `connect`.
- **`Division.supply_requirement` and `Country.treasury`/`stability` are inert.** They're modeled fields you can set, and they persist across save/load, but nothing in the simulation currently reads or changes them based on gameplay.
- **A country's GDP/population are eventually-consistent, not live.** They're cached snapshots, refreshed only by `advance-year` or `forceupdate` (see [[Growth and Projections]]). If you `seteconomy` a node or reassign it between countries, `world status`/`country-status` can show stale numbers until one of those two commands runs. Growth rates (`projections`, `view-country`) don't have this problem — they're always computed live.
- **No validation that a country's node list matches reality.** It's kept in sync by `setcountry` alone; nothing elsewhere double-checks it against each node's own `country` field.
- **Resources aren't tied to terrain or generated procedurally.** `addresource`/`removeresource` set them directly — a desert node can have `OIL_GAS` if you say so. There's no simulation linking resource placement to terrain type or any kind of world generation.

## Save files

- **No migrations.** Adding, removing, or reordering `Enum` members — `BuildingType`/`ResourceType`/`ExtractionSiteType` especially, since each has a positional boolean array — will break existing save files with no warning beyond an error at load time. Purely additive fields (like `name`, `resources`, `extraction_sites`, the projected growth rate fields, and `reserve_divisions` were when they were introduced) degrade gracefully instead; see [[Save System]].
- **Legacy saves can end up with overlapping node positions.** A save from before the grid existed defaults every node to `(0, 0)` on load — and loading doesn't re-run the one-node-per-slot check `create` normally enforces, so multiple legacy nodes can silently share a slot. Nothing crashes; `map` just only shows one of them there. See [[World Grid]].
- **Division names are only unique per-country, not globally.** This is intentional — two different countries can each have a "1st Infantry" — but it means a division name alone is never a safe lookup key without also knowing which country it belongs to.

## Architecture

- **Single global world.** The terminal manages exactly one game in memory at a time; `new-world`/`open` replace it rather than letting you juggle several loaded worlds simultaneously.
- **The [[Web Terminal]] has no persistent state.** Reloading the page restarts the whole session from scratch and any unsaved world is gone — there's no autosave, so downloading a save before closing the tab is the only way to keep one.

See [[Architecture]] for the technical reasoning behind several of these trade-offs.
