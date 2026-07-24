# Known Limitations

An honest list of what nodetech doesn't do (yet), so you don't go looking for behavior that isn't there.

## Gameplay

- **No combat.** Divisions — including air force ones — can occupy the same node from opposing countries and nothing resolves the conflict. It's a logistics/data layer right now, not a battle system.
- **No AI opponents, diplomacy, or multiplayer/networking.** It's a single local session, one player driving every side.
- **No graphical map.** Text output only.
- **`Division.supply_requirement` and `Country.treasury`/`stability` are inert.** They're modeled fields you can set, and they persist across save/load, but nothing in the simulation currently reads or changes them based on gameplay.
- **Country-level stats are eventually-consistent, not live.** A country's GDP, population, and projected growth rates are cached snapshots, refreshed only by `advance-year` or `forceupdate` (see [[Growth and Projections]]). If you `seteconomy` a node or reassign it between countries, `world status`/`country-status`/`projections` can show stale numbers until one of those two commands runs.
- **No validation that a country's node list matches reality.** It's kept in sync by `setcountry` alone; nothing elsewhere double-checks it against each node's own `country` field.

## Save files

- **No migrations.** Adding, removing, or reordering `Enum` members — `BuildingType` especially, since `building_options` is a positional array — will break existing save files with no warning beyond an error at load time. Purely additive fields (like `name`, the projected growth rate fields, and `reserve_divisions` were when they were introduced) degrade gracefully instead; see [[Save System]].
- **Division names are only unique per-country, not globally.** This is intentional — two different countries can each have a "1st Infantry" — but it means a division name alone is never a safe lookup key without also knowing which country it belongs to.

## Architecture

- **Single global world.** The terminal manages exactly one game in memory at a time; `new-world`/`open` replace it rather than letting you juggle several loaded worlds simultaneously.

See [[Architecture]] for the technical reasoning behind several of these trade-offs.
