# Architecture

An overview of how the code is put together, for anyone extending it. The repository also keeps [ARCHITECTURE.md](https://github.com/sanguinius-exe/nodetech/blob/main/ARCHITECTURE.md) alongside the source, which goes into more line-level detail — this page is the wiki-friendly version.

## Module layout

```
main.py        terminal loop, command parsing/dispatch, the World container
node.py        Node, MilitaryDeployment, Terrain, BuildingType, ResourceType, ExtractionSiteType
country.py     Country, GovernmentType
division.py    Division, AirForceDivision, DivisionType, ID generation
database.py    JSON (de)serialization, save-file location/naming
```

The dependency graph is strictly one-way and acyclic: `division.py` depends on nothing else in the project; `node.py` depends on `division.py`; `country.py` depends on `division.py` and `node.py`; `database.py` depends on all three model modules; `main.py` depends on `database.py` and all three model modules. Nothing imports `main.py`.

## The data model, briefly

- **`Division`** — the smallest military unit: name, ID, type, manpower, supply requirement, morale, and an optional location. `AirForceDivision` is a genuine subclass adding aircraft-specific fields — see [[Divisions and Military]].
- **`MilitaryDeployment`** — a country's divisions on one specific node. A node can hold several (one per country present).
- **`Node`** — a map tile: terrain, controlling country (or none), connections to other nodes, enabled buildings, resources, extraction sites, economic/population figures and their growth rates, and the deployments stationed there. See [[Growth and Projections]] for the simulation math.
- **`Country`** — a name, a list of node IDs it controls, a government type, and two *cached* fields (GDP and population) that are recalculated from its nodes rather than tracked independently. Growth rates are **not** cached on `Country` — `projections`/`view-country` compute them live from its nodes every time. See [[Growth and Projections]] for why GDP/population are snapshots but growth rates aren't.
- **`World`** (in `main.py`) — the single in-memory container for one session: a dict of nodes, a dict of countries, the current year, and the last save path used.

All of these are plain `@dataclass`es with public fields, plus `get_*` accessor methods that exist by convention rather than for real encapsulation — code throughout the project reads/writes fields directly just as often as it calls the getters.

## Command dispatch

`main.py`'s `run_command(world, raw)` is one long `if/elif` chain keyed on the first token of the input (parsed with `shlex.split`, so quoted arguments like `"Fedran Republic"` work as single tokens). Each branch either handles something trivial inline or delegates to a dedicated `cmd_*` function that validates its own argument count and prints a `Usage: ...` message on mismatch — there's no shared argparse-style layer. `world status` and `world divisions` are the two multi-word commands, dispatched by matching `command == "world"` and then checking the next token.

## Persistence

`database.py` knows nothing about the `World` class itself — its functions are written against duck-typed objects with `.nodes`/`.countries`/`.year` attributes, specifically so it doesn't need to import `main.py`. `save_world()` serializes and overwrites; `load_into_world()` reads a file and repopulates an existing world object *in place* (clearing it first), which is what lets `open` immediately reflect the loaded file in the running session. See [[Save System]] for the actual JSON format.

## Packaging

A flat module layout (no `src/` package directory), declared via `pyproject.toml`'s `[tool.setuptools] py-modules`. `[project.scripts] nodetech = "main:main"` is what gives `pip install -e .` a `nodetech` console command. Targets Python 3.9+; every module opens with `from __future__ import annotations` so modern type-hint syntax (`str | None`, `list[str]`) works without requiring 3.10.

## Design decisions worth knowing about

- **IDs vs. names are deliberately two different things.** Names are player-facing and the primary way to reference an object in commands; IDs exist purely so the system has a collision-safe internal key even when names collide (e.g. two countries with a "1st Infantry"). See [[Divisions and Military]].
- **GDP/population are cached snapshots, recalculated on `advance-year` or `forceupdate`**, not live-computed on every read — a deliberate simplicity trade-off with the consequence that they can go stale between updates. **Growth rates went the other direction**: they used to follow the same cached pattern but were changed to compute live on every read instead, specifically so `view`/`projections` always reflect current node state without needing a manual refresh. See [[Growth and Projections]] for the full reasoning on both.
- **`AirForceDivision` is real inheritance**, not a type flag with unused fields, specifically so every existing division-handling code path (deployment, reserve, listings, save/load) works on it without modification. See [[Divisions and Military]].
- **Extraction sites are gated by a fixed resource requirement, not a general prerequisite system.** `EXTRACTION_SITE_RESOURCE_REQUIREMENTS` is a simple 1:1 dict from site type to resource type — building one is refused outright if the node lacks the resource, with no partial states or research/tech-tree layer.

For the full field-by-field breakdown, exact formulas, and a documented list of known limitations, see the repository's [ARCHITECTURE.md](https://github.com/sanguinius-exe/nodetech/blob/main/ARCHITECTURE.md) — or [[Known Limitations]] on this wiki for the condensed version.
