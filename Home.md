# nodetech

**nodetech** is a terminal-based, in-memory prototype for **proppunk** — a node/tile-based strategy game where players manage countries, territory, population, economy, and military divisions entirely from a text interface. This wiki documents how to run it, what every command does, and how the underlying simulation actually works.

This is a proof-of-concept for the underlying data model and simulation rules, not a finished game — there's no combat resolution, no AI, and no multiplayer. The `map` command and the [[Web Terminal]] are the only graphical pieces; everything else is still driven from a text command interface. See [[Known Limitations]] for the full list of what it deliberately doesn't do yet.

## Where to start

- **[[Getting Started]]** — install it, run it, and play through your first few minutes: create a world, found a country, claim some territory, and advance a year.
- **[[Web Terminal]]** — run the whole game in your browser instead, via Pyodide, with the map rendered inline.
- **[[Commands]]** — the full command reference, grouped by category.
- **[[World Grid]]** — how the map's grid works: positions, auto-connecting neighbors, and the interactive HTML `map` command.
- **[[Divisions and Military]]** — how military divisions work: names vs. IDs, the reserve system, and the air force subtype.
- **[[Growth and Projections]]** — how population and economic growth are simulated live from GDP per capita, buildings, and resource extraction sites.
- **[[Save System]]** — the JSON save format, where save files live, and how loading/saving actually works under the hood.
- **[[Architecture]]** — the module layout, data model, and design decisions, for anyone extending the code.
- **[[Known Limitations]]** — an honest list of what's modeled as data but not yet wired into any gameplay logic.

## The mental model, in one paragraph

The world is a fixed-size **grid** of **Nodes** (map tiles), one node per `(x, y)` slot — each with terrain, population, an economy, optional buildings, and resources you can build extraction sites on for a big economic boost. Placing a node next to an existing one automatically connects them. A **Country** doesn't own tiles directly so much as it *claims* a list of them, and its GDP/population are simply the sum of what its nodes are producing. **Divisions** (regular or air force) are military units that either sit in a country's reserve (unassigned) or are stationed on a specific node. Time moves forward one `advance-year` at a time, compounding every node's economy and population; growth rates themselves are always calculated live, no advancing required. Everything lives in memory for one session and is only written to disk when you explicitly `save`.

## Repository

Source: [github.com/sanguinius-exe/nodetech](https://github.com/sanguinius-exe/nodetech)
