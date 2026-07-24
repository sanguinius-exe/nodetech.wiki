# Getting Started

## Requirements

- Python 3.9 or newer
- No external dependencies — standard library only

## Running it

Directly, no install needed:

```bash
python3 main.py
```

Or install it as a `nodetech` command (worth it if you'll run this often):

```bash
python3 -m venv .venv
.venv/bin/pip install -e .
.venv/bin/nodetech
```

Once installed, activate the virtual environment (`source .venv/bin/activate`) and you can just type `nodetech` from anywhere in the project.

## A first session

This walks through the natural order of things: start a world, found a country, claim territory, build it up, raise a military, and let time pass. See [[Commands]] for the full reference — this page is just a guided first pass.

### 1. Start or load a world

```
new-world alpha
```

This creates a fresh, empty world and saves it as `alpha.json` in `~/proppunk game files/` (see [[Save System]]). If you already have a world, use `open alpha` instead. `list-worlds` shows everything you've got saved.

### 2. Found a country

```
create-country "Fedran Republic" monarchy
```

The government type is optional (defaults to `REPUBLIC`); see `governments` for the full list of types.

### 3. Create some territory

```
create tile_1
create tile_2
connect tile_1 tile_2
setcountry tile_1 "Fedran Republic"
```

Nodes exist independently of countries until you assign one — `setcountry` is what actually gives a country a node (and keeps the country's node list and the node's `country` field in sync).

### 4. Give it an economy and population

```
seteconomy tile_1 500
setpopulation tile_1 10000
setpopgrowth tile_1 0.03
build tile_1 factory
```

A country's GDP/population aren't tracked directly — they're the sum of whatever its nodes report. There's no command to set a node's economic growth rate — it's calculated live from GDP per capita and buildings, and updates instantly every time you check (see [[Growth and Projections]]). `view tile_1` will show you the node's current stats, including that calculated economic growth rate and a separate population growth forecast.

### 5. Add a resource and an extraction site

```
addresource tile_1 oil_gas
build-extraction tile_1 oil_rig
```

Extraction sites need their matching resource present first — `build-extraction tile_1 oil_rig` would have been rejected before the `addresource` line. Once built, an extraction site gives a much bigger boost to economic growth than an ordinary building — see [[Growth and Projections]].

### 6. Raise a military

```
create-division "Fedran Republic" "1st Infantry" infantry 5000 12.5
deploy-reserve "Fedran Republic" "1st Infantry" tile_1
```

Or skip the reserve and deploy directly in one step:

```
deploy tile_1 "Fedran Republic" "2nd Artillery" artillery 300 10
```

See [[Divisions and Military]] for the reserve system and the air force subtype.

### 7. Let time pass

```
advance-year
world status
projections
```

`advance-year` grows every node's population/economy and refreshes every country's cached GDP/population totals. `world status` and `projections` give you a country-by-country overview afterward. Growth rates (`projections`) are always live and don't need this — but GDP/population totals (`world status`) do; if you change something mid-year (like `seteconomy`) and want those totals to reflect it *without* advancing the year, use `forceupdate`.

### 8. Save your progress

```
save
```

With no argument, this overwrites whichever file you last opened or saved to — in this case, `alpha.json`.

## Where to go next

- [[Commands]] for everything not covered above (buildings, terrain, air force divisions, renaming worlds, etc.)
- [[Growth and Projections]] to understand the economic/population simulation in depth
- [[Save System]] for the JSON format and where files are stored
