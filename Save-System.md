# Save System

## Where files live

```
DEFAULT_SAVE_DIR = ~/proppunk game files
```

`new-world`, `open`, `save`, `list-worlds`, and `rename-world` all accept a **bare name** (e.g. `alpha`) instead of a full path. A bare name is automatically resolved to `~/proppunk game files/alpha.json` — the folder is created automatically the first time it's needed, so every world you create ends up grouped together in one place.

If you pass something containing a path separator (or an absolute path) instead, it's used exactly as given — that's the escape hatch for saving/loading outside the managed folder, e.g. `save /tmp/backup.json`.

## The save/load flow

- `new-world <name> <width> <height> [start_year]` clears the currently running world back to empty (no nodes, no countries, year `0` unless you pass a different starting year), sets the grid size, and immediately writes it to `<name>.json` — so the file exists on disk right away, not just after your first manual `save`.
- `open <name or path>` reads a file and replaces everything in the currently running world with what's in it — nodes, countries, and the year. It also remembers the path, so a bare `save` afterward knows where to write.
- `save [name or path]` writes the current world's full state, overwriting whatever's already there. With no argument, it reuses whatever path `open`/`new-world`/the last `save` used.
- `list-worlds` lists every `.json` file's name (no extension) inside the save folder.
- `rename-world <old_name> <new_name>` renames the file on disk. If the world you're currently playing happens to be the one you renamed, it keeps tracking the new path automatically.

## The file format

A save file is one JSON object with these top-level keys: `year`, `start_year`, `width`, `height`, `nodes`, `countries`, and `wars`.

```jsonc
{
  "year": 2,
  "start_year": 0,
  "width": 10, "height": 10,
  "nodes": {
    "tile_1": {
      "id": "tile_1", "x": 5, "y": 5, "country": "Fedran Republic", "terrain": "HILLS",
      "connected_tiles": ["tile_2"],
      "rail_connected_tiles": ["tile_2"],
      "building_options": [true, false, false, false, false, false, false, false],
      "resources": [true, false, false],
      "extraction_sites": [false, false, true],
      "economic_output": 550.0, "economic_growth_rate": 0.038,
      "population": 10500, "population_growth_rate": 0.05,
      "projected_population_growth_rate": 0.025,
      "military_deployments": [
        {
          "country": "Fedran Republic",
          "divisions": [
            {
              "id": "Fedran Republic_div_1", "name": "1st Infantry", "division_type": "INFANTRY",
              "manpower": 5000, "max_manpower": 5000, "supply_requirement": 12.5, "morale": 100.0,
              "equipment_rating": 50.0, "equipment_cap": 50.0, "location": "tile_1"
            },
            {
              "id": "Fedran Republic_div_2", "name": "1st Air Wing", "division_type": "AIR_FORCE",
              "manpower": 400, "max_manpower": 400, "supply_requirement": 18.0, "morale": 100.0,
              "equipment_rating": 8.5, "equipment_cap": 8.5, "location": "tile_1",
              "aircraft_type": "F-16", "aircraft_count": 24, "range": 1200.0
            }
          ]
        }
      ]
    }
  },
  "countries": {
    "Fedran Republic": {
      "name": "Fedran Republic", "nodes": ["tile_1"], "government_type": "MONARCHY",
      "treasury": 0.0, "stability": 50.0,
      "economic_output": 550.0, "population": 10500,
      "reserve_divisions": []
    }
  },
  "wars": [["Fedran Republic", "Astoria"]]
}
```

A few things worth knowing if you're hand-editing a save file or writing tooling against it:

- **Enums are stored by name**, not number (`"HILLS"`, not `3`) — this survives reordering the enum definitions in code, but renaming a value (e.g. `HILLS` → `HIGHLANDS`) will break every save file that used the old name, since there's no migration layer.
- **`building_options`/`resources`/`extraction_sites` are all positional**, not sets of names — index `n` corresponds to the `n`th member of that type in declaration order. Adding/removing/reordering members of any of these shifts every existing save file's flags out of alignment.
- **`rail_connected_tiles` is always a subset of `connected_tiles`** — a railroad can't run somewhere the underlying connection doesn't exist, and `disconnect` tears down any railroad along that link too.
- **Every division has `equipment_rating`/`equipment_cap`/`max_manpower` now, not just air force ones** — those three moved from `AirForceDivision`-only to the base division shape. A save from before that change loads fine (`equipment_rating`/`equipment_cap` default to `50.0`, `max_manpower` defaults to whatever `manpower` already is).
- **An air force division's remaining extra fields (`aircraft_type`, `aircraft_count`, `range`) only appear when `division_type` is `"AIR_FORCE"`** — that field is what the loader branches on to decide whether to reconstruct a plain division or an air force one.
- **Newer fields degrade gracefully**: `name`, `resources`, `extraction_sites`, `projected_population_growth_rate`, `reserve_divisions`, `x`, `y`, `start_year`, `width`, `height`, `rail_connected_tiles`, `wars`, and the equipment/`max_manpower` fields above all have sensible defaults if missing, so a save file from before those existed will still load (missing `resources`/`extraction_sites` default to every flag `false`; missing `x`/`y` default to `(0, 0)`; missing `width`/`height` default to a generous `100 x 100`; missing `wars` defaults to no wars). Fields that were part of the format from the start don't have this safety net — a save missing one of those fails to load with a clear error rather than silently producing broken data. See [[World Grid]] for the practical consequence of every legacy node defaulting to `(0, 0)`.
- **A country's old `economic_growth_rate`/`projected_population_growth_rate` keys are just ignored, not errors**: `Country` no longer stores growth rates at all (see [[Growth and Projections]] — they're calculated live instead), so a save file from before that change still loads fine; those two keys just aren't read anymore.

See [[Architecture]] for the code-level details of how this is implemented (`database.py`).
