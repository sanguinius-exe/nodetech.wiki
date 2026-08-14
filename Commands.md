# Commands

Full command reference. If you're new, [[Getting Started]] walks through these in a sensible order; this page is the exhaustive list.

Commands are parsed with shell-style quoting, so multi-word arguments (like a country name) need quotes: `setcountry tile_1 "Fedran Republic"`.

## General

| Command         | Description                       |
| --------------- | --------------------------------- |
| `help`          | Show a short pointer to this list |
| `quit` / `exit` | Exit the game                     |

## Save/load

Start here: create a new world, or load one you already have. See [[Save System]] for the file format and folder layout.

| Command                                          | Description                                                                                                                                               |
| ------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `new-world <name> <width> <height> [start_year]` | Create a fresh world with a `<width> x <height>` grid, save it as `<name>.json`, optionally starting at a given year (defaults to 0) — see [[World Grid]] |
| `open <name or path>`                            | Load a world from a save file, replacing the current one                                                                                                  |
| `list-worlds`                                    | List all saved worlds                                                                                                                                     |
| `rename-world <old_name> <new_name>`             | Rename a saved world                                                                                                                                      |
| `save [name or path]`                            | Save the world to a file; reuses the last opened/saved path if omitted                                                                                    |

## Countries

Once you have a world loaded, start a country.

| Command                                | Description                                                                                              |
| -------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `create-country <name> [government]`   | Create a new country                                                                                     |
| `view-country <name>`                  | View a country's GDP, population, and growth rates (live, summed from its nodes), and its division count |
| `list-countries`                       | List all countries                                                                                       |
| `setgovernment <country> <government>` | Set a country's government type                                                                          |
| `country-status <country>`             | Show a country's GDP, population, and other stats                                                        |

## Nodes

Nodes are the map tiles a country controls, and where its economy, population, and military live. See [[World Grid]] for how positions, auto-connecting neighbors, and the `map` command work.

| Command                           | Description                                                                                           |
| --------------------------------- | ----------------------------------------------------------------------------------------------------- |
| `create <id> <x> <y>`             | Create a new node at a grid position                                                                  |
| `list`                            | List all nodes, with their positions                                                                  |
| `map`                             | Generate an interactive HTML map of the grid (colored by owning country) and open it in your browser  |
| `view <id>`                       | View details of a node, including its position, economic growth rate, and projected population growth |
| `connect <id1> <id2>`             | Connect two nodes                                                                                     |
| `disconnect <id1> <id2>`          | Remove the connection between two nodes                                                               |
| `setcountry <id> <country>`       | Set a node's controlling country                                                                      |
| `setterrain <id> <terrain>`       | Set terrain type                                                                                      |
| `setpopulation <id> <population>` | Set a node's population                                                                               |
| `setpopgrowth <id> <rate>`        | Set a node's population growth rate                                                                   |
| `seteconomy <id> <output>`        | Set a node's economic output                                                                          |
| `build <id> <building>`           | Enable a building                                                                                     |
| `unbuild <id> <building>`         | Disable a building                                                                                    |
| `addresource <id> <resource>`     | Add a resource to a node                                                                              |
| `removeresource <id> <resource>`  | Remove a resource from a node                                                                         |
| `build-extraction <id> <site>`    | Build an extraction site — only allowed if the node has the resource that site requires               |
| `unbuild-extraction <id> <site>`  | Remove an extraction site                                                                             |

A node's position is **required at creation and can't be changed afterward**; `create` rejects an out-of-bounds or already-occupied position. Creating a node **automatically connects it** to any existing node in an orthogonally adjacent slot — see [[World Grid]].

A node's **economic growth rate isn't set manually** — see [[Growth and Projections]] for how it's calculated live from GDP per capita, buildings, and extraction sites.

**Resources** (`BASIC_MATERIALS`, `RARE_EARTH_METALS`, `OIL_GAS`) represent what a node has naturally. **Extraction sites** (`BASIC_MATERIALS_MINE`, `RARE_EARTH_MINE`, `OIL_RIG`) are structures you build to exploit a resource — each requires its matching resource to already be present on the node — and once built, give a much larger economic growth boost than an ordinary building.

## Military

See [[Divisions and Military]] for a deeper explanation of names vs. IDs, the reserve system, and air force divisions.

| Command                                                                                                                     | Description                                                             |
| --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `deploy <id> <country> <name> <div_type> <manpower> <supply>`                                                               | Create a named division and deploy it directly to a node                |
| `create-division <country> <name> <div_type> <manpower> <supply>`                                                           | Create a named division in a country's reserve (unassigned to any node) |
| `create-airforce-division <country> <name> <manpower> <supply> <aircraft_type> <equipment_rating> <aircraft_count> <range>` | Create a named air force division in reserve                            |
| `deploy-airforce <id> <country> <name> <manpower> <supply> <aircraft_type> <equipment_rating> <aircraft_count> <range>`     | Create a named air force division and deploy it directly to a node      |
| `deploy-reserve <country> <name> <id>`                                                                                      | Deploy an existing reserve division (by name) to a node                 |
| `country-divisions <country>`                                                                                               | List all of a country's divisions, deployed and in reserve              |

## World & simulation

See [[Growth and Projections]] for how the growth math and projections actually work.

| Command           | Description                                                                                                                                   |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------- |
| `world status`    | List every country with its GDP and population                                                                                                |
| `world divisions` | List every country's divisions (deployed and in reserve), grouped by country                                                                  |
| `projections`     | List every country's economic growth rate and projected population growth rate (calculated live)                                              |
| `advance-year`    | Advance the game by one year                                                                                                                  |
| `year`            | Show the current year and how many years have passed since the world started                                                                  |
| `forceupdate`     | Recalculate every country's GDP and population from its nodes, without advancing the year (growth rates are already live and don't need this) |

## Reference lists

Lookup tables for valid values used by the commands above.

| Command            | Description                          |
| ------------------ | ------------------------------------ |
| `buildings`        | List available building types        |
| `resources`        | List available resource types        |
| `extraction-sites` | List available extraction site types |
| `terrains`         | List available terrain types         |
| `division-types`   | List available division types        |
| `governments`      | List available government types      |
