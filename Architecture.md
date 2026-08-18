# Architecture

An overview of how the code is put together, for anyone extending it. The repository also keeps [ARCHITECTURE.md](https://github.com/sanguinius-exe/nodetech/blob/main/ARCHITECTURE.md) alongside the source, which goes into more line-level detail — this page is the wiki-friendly version.

## Module layout

```
main.py         terminal loop, command parsing/dispatch, the World container, HTML map generation, combat/war, supply
node.py         Node, MilitaryDeployment, Terrain, BuildingType, ResourceType, ExtractionSiteType
country.py      Country, GovernmentType
division.py     Division, AirForceDivision, DivisionType, ID generation
database.py     JSON (de)serialization, save-file location/naming
web/index.html  browser terminal (Pyodide) - runs the same Python modules client-side
discord_bot/    Discord bot frontend - one World per guild, own README - see [[Discord Bot]]
```

The dependency graph is strictly one-way and acyclic: `division.py` depends on nothing else in the project; `node.py` depends on `division.py`; `country.py` depends on `division.py` and `node.py`; `database.py` depends on all three model modules; `main.py` depends on `database.py` and all three model modules. Nothing imports `main.py`.

## The data model, briefly

- **`Division`** — the smallest military unit: name, ID, type, manpower/max manpower, supply requirement, morale, equipment rating/cap, and an optional location. `AirForceDivision` is a genuine subclass adding aircraft-specific fields — see [[Divisions and Military]]. Equipment and supply feed directly into [[Combat and Diplomacy]] and [[Supply and Logistics]].
- **`MilitaryDeployment`** — a country's divisions on one specific node. A node can hold several (one per country present).
- **`Node`** — a map tile: an `(x, y)` grid position, terrain, controlling country (or none), connections *and railroad links* to other nodes, enabled buildings, resources, extraction sites, economic/population figures and their growth rates, and the deployments stationed there. See [[Growth and Projections]] for the simulation math, [[World Grid]] for positioning, and [[Supply and Logistics]] for what railroads are for.
- **`Country`** — a name, a list of node IDs it controls, a government type, and two *cached* fields (GDP and population) that are recalculated from its nodes rather than tracked independently. Growth rates are **not** cached on `Country` — `projections`/`view-country` compute them live from its nodes every time. See [[Growth and Projections]] for why GDP/population are snapshots but growth rates aren't.
- **`World`** (in `main.py`) — the single in-memory container for one session: a dict of nodes, a dict of countries, the current year (and the year the world started at), the grid's `width`/`height`, the last save path used, and which countries are at war with each other (a set of country-name pairs — see [[Combat and Diplomacy]]).

All of these are plain `@dataclass`es with public fields, plus `get_*` accessor methods that exist by convention rather than for real encapsulation — code throughout the project reads/writes fields directly just as often as it calls the getters.

## Command dispatch

`main.py`'s `run_command(world, raw)` is one long `if/elif` chain keyed on the first token of the input (parsed with `shlex.split`, so quoted arguments like `"Fedran Republic"` work as single tokens). Each branch either handles something trivial inline or delegates to a dedicated `cmd_*` function that validates its own argument count and prints a `Usage: ...` message on mismatch — there's no shared argparse-style layer. `world status` and `world divisions` are the two multi-word commands, dispatched by matching `command == "world"` and then checking the next token.

**Tab-completion** wraps the stdlib `readline` module in the CLI — a pure enhancement, never a dependency (the import is defensive, and every use is guarded so the game runs identically without it; piped/non-interactive input never triggers it either). A completer closure resolves what's being typed against a hardcoded list of command names for the first word, or a per-command/per-argument-position table for later words — some positions resolve dynamically against the live `World` (node IDs, country names), some against a fixed vocabulary (enum names), some against saved-world names on disk. One platform-specific fix was needed: the default `readline` word-break characters include `-` on at least one tested platform, which would otherwise break completing hyphenated commands like `build-extraction`. The exact same `COMMAND_NAMES`/`ARG_COMPLETIONS` tables are exposed to the web terminal through `get_completions()`, which has no `readline` to lean on but reimplements the same lookup logic directly in JS — see [[Web Terminal]].

## Combat, diplomacy, and supply

Two systems layer on top of the base node/country/division model: **combat** (a country attacks another it's at war with by moving or group-attacking into its territory; casualties split proportionally to relative strength, factoring in manpower, morale, equipment, and terrain) and **supply** (every node generates its own supply from its population/economy; railroads pool it across a country's rail-connected network, and a division that comes up short loses morale and equipment). Both are big enough to have their own pages — see [[Combat and Diplomacy]] and [[Supply and Logistics]] — and both live in `main.py` alongside everything else, with no new model classes of their own beyond a `wars: set[frozenset[str]]` field on `World`.

## Persistence

`database.py` knows nothing about the `World` class itself — its functions are written against duck-typed objects with `.nodes`/`.countries`/`.year` attributes, specifically so it doesn't need to import `main.py`. `save_world()` serializes and overwrites; `load_into_world()` reads a file and repopulates an existing world object *in place* (clearing it first), which is what lets `open` immediately reflect the loaded file in the running session. See [[Save System]] for the actual JSON format.

## Packaging

A flat module layout (no `src/` package directory), declared via `pyproject.toml`'s `[tool.setuptools] py-modules`. `[project.scripts] nodetech = "main:main"` is what gives `pip install -e .` a `nodetech` console command. Targets Python 3.9+; every module opens with `from __future__ import annotations` so modern type-hint syntax (`str | None`, `list[str]`) works without requiring 3.10.

## Web terminal

`web/index.html` runs the exact same `main.py`/`node.py`/`country.py`/`division.py`/`database.py` client-side via [Pyodide](https://pyodide.org/) (CPython compiled to WebAssembly) — it fetches the source files, writes them into Pyodide's virtual filesystem, and imports them normally, no reimplementation involved. Commands typed into the page go straight to `run_command()`; `print()` output is redirected into the page's terminal pane via `pyodide.setStdout`. Since there's no real browser to shell out to inside the sandbox, `webbrowser.open()` is monkeypatched to splice the map's generated HTML directly into a panel on the page instead of opening a new tab — which only works because the map's CSS is scoped to an embeddable `.map-page` class rather than a bare `body` selector. The map pane itself supports pan/zoom and an optional railroad overlay, both pure client-side JS layered on top of the spliced-in markup. See [[Web Terminal]] for what this looks like to a player, and the repository's ARCHITECTURE.md for the full implementation detail.

## Discord bot

`discord_bot/` is a third frontend, importing the same core modules but structured very differently: **one `World` per Discord guild** (not a single global session), auto-saved to disk after every command, with almost every CLI command exposed as its own slash command instead of a free-text line. It's the one place in the project with external dependencies (`discord.py`, `Pillow`, ...), kept isolated in its own `requirements.txt` so the core engine stays stdlib-only. See [[Discord Bot]] for the player-facing summary, and `discord_bot/README.md` in the repository for the full command list and setup.

## Design decisions worth knowing about

- **IDs vs. names are deliberately two different things.** Names are player-facing and the primary way to reference an object in commands; IDs exist purely so the system has a collision-safe internal key even when names collide (e.g. two countries with a "1st Infantry"). See [[Divisions and Military]].
- **GDP/population are cached snapshots, recalculated on `advance-year` or `forceupdate`**, not live-computed on every read — a deliberate simplicity trade-off with the consequence that they can go stale between updates. **Growth rates went the other direction**: they used to follow the same cached pattern but were changed to compute live on every read instead, specifically so `view`/`projections` always reflect current node state without needing a manual refresh. See [[Growth and Projections]] for the full reasoning on both.
- **`AirForceDivision` is real inheritance**, not a type flag with unused fields, specifically so every existing division-handling code path (deployment, reserve, listings, save/load) works on it without modification. See [[Divisions and Military]].
- **Extraction sites are gated by a fixed resource requirement, not a general prerequisite system.** `EXTRACTION_SITE_RESOURCE_REQUIREMENTS` is a simple 1:1 dict from site type to resource type — building one is refused outright if the node lacks the resource, with no partial states or research/tech-tree layer.
- **The grid decides adjacency once, at creation, and never again.** Creating a node auto-connects it to its orthogonal neighbors through the same helper manual `connect` uses, but nothing re-derives `connected_tiles` afterward — disconnecting a grid-adjacent pair, or moving (which isn't even possible — position is immutable), doesn't get automatically undone or reconciled. See [[World Grid]].
- **A railroad can't outlive the connection it runs along.** `build-railroad` refuses a pair that isn't already `connect`ed, and `disconnect` tears down any railroad on that link at the same time — `rail_connected_tiles` is enforced to always be a subset of `connected_tiles`, not tracked as a fully independent graph.

For the full field-by-field breakdown, exact formulas, and a documented list of known limitations, see the repository's [ARCHITECTURE.md](https://github.com/sanguinius-exe/nodetech/blob/main/ARCHITECTURE.md) — or [[Known Limitations]] on this wiki for the condensed version.
