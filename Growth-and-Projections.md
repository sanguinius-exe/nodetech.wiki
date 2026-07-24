# Growth and Projections

Every node tracks **two separate** growth-related things for both population and economic output: a manually-set rate that actually drives the simulation, and a simulation-derived *projection* that's purely informational. It's easy to conflate them, so this page keeps them clearly apart.

## The rate that actually grows things

`economic_growth_rate` and `population_growth_rate` are plain numbers you set yourself with `seteconomygrowth`/`setpopgrowth` (e.g. `0.05` for 5%). Each `advance-year`, every node compounds:

```
population       = max(0, round(population * (1 + population_growth_rate)))
economic_output   = max(0.0, economic_output * (1 + economic_growth_rate))
```

This is the entire simulation step for a node. It happens once per `advance-year` call — the rate itself doesn't drift on its own, you have full manual control over it.

## The projected rate (a forecast, not a driver)

`view <id>` also shows a **projected economic growth rate** and **projected population growth rate** for each node. These are calculated automatically from the node's current GDP per capita (`economic_output / population`) and don't feed back into the simulation — they're a forecast for the player, not something `advance-year` uses.

The model: richer nodes are projected to grow slower, poorer nodes faster, each bounded within its own floor and ceiling:

| | Floor | Ceiling |
| --- | --- | --- |
| Economic growth | 1.5% | 5% |
| Population growth | 0.5% | 3.5% |

The curve is an asymptotic saturation function:

```
saturation = gdp_per_capita / (gdp_per_capita + SCALE)
base_rate  = ceiling - (ceiling - floor) * saturation
```

As `gdp_per_capita` approaches 0, `saturation` approaches 0 and the base rate approaches the *ceiling* (a poor node has lots of theoretical room to grow). As it grows large, `saturation` approaches 1 and the base rate approaches the *floor* (a wealthy node's growth naturally plateaus). `SCALE` is a calibration constant (`0.1`) representing the GDP/capita at which the curve sits exactly halfway between floor and ceiling — a placeholder until the game settles on a real economic scale.

On top of the base rate, each enabled building nudges the projection up or down by a fixed amount (e.g. `FACTORY` boosts the economic projection but slightly dampens the population one, `HOSPITAL` boosts population growth). The result is re-clamped back into the floor/ceiling range afterward, so no combination of buildings can push a projection outside the intended band.

This projection is recalculated at the *end* of `advance_year()`, after that node's population/economy have already grown for the year — so it reflects a forecast for the *next* year, based on where the node just landed.

## Country-level aggregation

A country doesn't have its own population/economy — its `economic_output`/`population` are just the sum of whatever its owned nodes report (`calculate_economic_output`/`calculate_population`), and its `projected_economic_growth_rate`/`projected_population_growth_rate` are a **weighted average** of its nodes' own projections — weighted by each node's economic output (for the economic projection) or population (for the population projection). A country's tiny outpost doesn't drag down the forecast as much as its capital does.

These country-level numbers are **cached snapshots**, not live values. They're recalculated by two things:

- `advance-year` (automatically, right after every node has grown for the year)
- `forceupdate` (on demand, without advancing the year — the fix if you `seteconomy` a node or reassign it between countries and want `world status`/`country-status`/`projections` to reflect it immediately)

If you check a country's stats and they look stale, that's why — run `forceupdate`.

## Where to look

- `view <id>` — a node's current and projected rates
- `country-status <country>` — a country's cached GDP/population (not its projected growth — see `projections`)
- `projections` — every country's projected growth rates, aggregated
- `world status` — every country's cached GDP/population at a glance
