# Growth and Projections

Population and economic growth are handled differently from each other, deliberately. This page explains both, plus how the underlying growth-rate formula works.

## Economic growth: fully automatic

A node's `economic_growth_rate` is **not something you set**. Each `advance-year`, it's recalculated fresh from the node's current GDP per capita and its buildings, then immediately used to grow that node's `economic_output`. There's no manual override — the calculated rate *is* the growth rate, always.

## Population growth: still manual, plus a separate forecast

`population_growth_rate` is a plain number you set yourself with `setpopgrowth` (e.g. `0.05` for 5%), and that's what actually grows a node's population each `advance-year`:

```
population = max(0, round(population * (1 + population_growth_rate)))
```

`view <id>` additionally shows a **projected population growth rate** — calculated with the exact same formula used for economic growth (see below), but purely informational. It doesn't feed back into the simulation; it's a forecast for the player only.

## The growth-rate formula

Both economic growth and the population growth *forecast* are derived from a node's GDP per capita (`economic_output / population`), using the same model: richer nodes grow slower, poorer nodes faster, each bounded within its own floor and ceiling.

| | Floor | Ceiling |
| --- | --- | --- |
| Economic growth | 1.5% | 5% |
| Population growth (forecast only) | 0.5% | 3.5% |

The curve is an **S-curve** (a logistic function) in GDP per capita, transitioning mainly between **200** and **1500**:

```
sigmoid   = 1 / (1 + e^(-(gdp_per_capita - MIDPOINT) / STEEPNESS))
base_rate = ceiling - (ceiling - floor) * sigmoid
```

Below a GDP per capita of roughly 200, a node sits near the *ceiling* (lots of room to grow). Above roughly 1500, it sits near the *floor* (a wealthy node's growth has plateaued). In between, the rate slides smoothly along the S — steepest right around the midpoint (850, exactly halfway between floor and ceiling), gentler near the two ends. `MIDPOINT` (850) and `STEEPNESS` (325, a quarter of the 200–1500 span) are calibration constants, tunable alongside whatever scale `economic_output` ends up using.

On top of the base rate, each enabled building nudges the rate up or down by a fixed amount (e.g. `FACTORY` boosts economic growth but slightly dampens the population forecast, `HOSPITAL` boosts the population forecast). The result is re-clamped back into the floor/ceiling range afterward, so no combination of buildings can push a rate outside the intended band.

For economic growth, this is calculated at the **start** of `advance_year()`, using the node's GDP per capita from *before* this year's changes — then applied immediately. So `economic_growth_rate` after `advance_year()` finishes is the rate that was just used to grow that year's `economic_output`. The population forecast is calculated at the *end*, after that year's population/economy have already grown — so it's a forecast for the year after.

## Country-level aggregation

A country doesn't have its own population/economy — its `economic_output`/`population` are just the sum of whatever its owned nodes report, and its `economic_growth_rate`/`projected_population_growth_rate` are a **weighted average** of its nodes' own rates — weighted by each node's economic output (for economic growth) or population (for the population forecast). A country's tiny outpost doesn't drag down the aggregate as much as its capital does.

These country-level numbers are **cached snapshots**, not live values. They're recalculated by two things:

- `advance-year` (automatically, right after every node has grown for the year)
- `forceupdate` (on demand, without advancing the year — the fix if you `seteconomy` a node or reassign it between countries and want `world status`/`country-status`/`projections` to reflect it immediately)

If you check a country's stats and they look stale, that's why — run `forceupdate`.

## Where to look

- `view <id>` — a node's current economic growth rate and its population growth rate + forecast
- `country-status <country>` — a country's cached GDP/population (not its growth rates — see `projections`)
- `projections` — every country's economic growth rate and projected population growth rate, aggregated
- `world status` — every country's cached GDP/population at a glance
