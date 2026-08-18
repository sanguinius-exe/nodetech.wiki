# nodetech

**nodetech** is a terminal-based, in-memory prototype for **proppunk** — a node/tile-based strategy game where players manage countries, territory, population, economy, and military divisions entirely from a text interface. This wiki documents how to run it, what every command does, and how the underlying simulation actually works.

This is a proof-of-concept for the underlying data model and simulation rules, not a finished game — there's no AI, and no siege/occupation state beyond a single combat exchange. Combat, diplomacy (declaring war), and a supply system *are* modeled — see [[Combat and Diplomacy]] and [[Supply and Logistics]]. The `map` command, the [[Web Terminal]], and the [[Discord Bot]] are the graphical/multi-player-capable pieces; the core simulation itself is still driven from a text command interface underneath all three. See [[Known Limitations]] for the full list of what it deliberately doesn't do yet.

## Where to start

- **[[Getting Started]]** — install it, run it, and play through your first few minutes: create a world, found a country, claim some territory, and advance a year.
- **[[Web Terminal]]** — run the whole game in your browser instead, via Pyodide, with the map rendered inline (pan/zoom, railroad overlay included).
- **[[Discord Bot]]** — run it as a shared Discord server bot instead, with one world per server and real multi-person play.
- **[[Commands]]** — the full command reference, grouped by category.
- **[[World Grid]]** — how the map's grid works: positions, auto-connecting neighbors, railroads, and the interactive HTML `map` command.
- **[[Divisions and Military]]** — how military divisions work: names vs. IDs, the reserve system, and the air force subtype.
- **[[Combat and Diplomacy]]** — declaring war, and how an attack actually resolves (terrain, strength, casualties).
- **[[Supply and Logistics]]** — where a node's supply comes from, how railroads pool it, and what happens when a division runs short.
- **[[Growth and Projections]]** — how population and economic growth are simulated live from GDP per capita, buildings, and resource extraction sites.
- **[[Save System]]** — the JSON save format, where save files live, and how loading/saving actually works under the hood.
- **[[Architecture]]** — the module layout, data model, and design decisions, for anyone extending the code.
- **[[Known Limitations]]** — an honest list of what's modeled as data but not yet wired into any gameplay logic.

## The mental model, in one paragraph

The world is a fixed-size **grid** of **Nodes** (map tiles), one node per `(x, y)` slot — each with terrain, population, an economy, optional buildings, and resources you can build extraction sites on for a big economic boost. Placing a node next to an existing one automatically connects them, and a railroad can be built along any connection to pool supply across a wider network. A **Country** doesn't own tiles directly so much as it *claims* a list of them, and its GDP/population are simply the sum of what its nodes are producing. **Divisions** (regular or air force) are military units that either sit in a country's reserve (unassigned) or are stationed on a specific node — and once two countries are at war, moving or group-attacking into each other's territory resolves a real fight. Time moves forward one `advance-year` at a time, compounding every node's economy and population and running a supply check; growth rates themselves are always calculated live, no advancing required. Everything lives in memory for one session (or, in the [[Discord Bot]], per server) and is only written to disk when you explicitly `save` (or automatically, for the Discord bot).

## Repository

Source: [github.com/sanguinius-exe/nodetech](https://github.com/sanguinius-exe/nodetech)
