# Growth and Projections

Population and economic growth are handled differently from each other, deliberately. This page explains both, plus how the underlying growth-rate formula works.

## Economic growth: fully automatic and live

A node's `economic_growth_rate` is **not something you set**. It's calculated from the node's current GDP per capita, buildings, and extraction sites (see below) — and it's *live*: `view <id>` and `projections` recalculate it fresh every single time you check, not just once a year. Change `seteconomy`, `setpopulation`, `build`, or `build-extraction` and the displayed rate updates instantly, with no need to `advance-year` or `forceupdate` first. Each `advance-year`, that same live-calculated rate is what actually grows the node's `economic_output` — there's no manual override anywhere in the chain.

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

Since growth is now calculated live rather than tied to a specific point in `advance_year()`, both the economic rate and the population forecast always reflect the node's *current* population/economic output/buildings/extraction sites — whatever those happen to be right now, not a snapshot from the last time the year advanced.

## Extraction sites: a much bigger economic boost

Extraction sites (`build-extraction`/`unbuild-extraction` — see the Nodes section of [[Commands]]) add their own modifier to economic growth, on top of whatever buildings contribute — and it's deliberately large: the *smallest* extraction site modifier is triple the *strongest* ordinary building modifier. A node with a resource and its matching extraction site built can push economic growth back up toward the ceiling even at a GDP per capita well past 1500, where an ordinary building couldn't. There's no equivalent extraction-site modifier for population growth — the boost is economic only. As with buildings, the combined total is re-clamped to the floor/ceiling, so stacking multiple sites can't exceed the ceiling.

## Country-level aggregation

A country doesn't have its own population/economy — its GDP/population are just the sum of whatever its owned nodes report, and its growth rates are a **weighted average** of its nodes' own live rates — weighted by each node's economic output (for economic growth) or population (for the population forecast). A country's tiny outpost doesn't drag down the aggregate as much as its capital does.

**GDP and population are cached snapshots; growth rates are not.** This is a deliberate split:

- `world status` and `country-status` show GDP/population — these are recalculated by `advance-year` (automatically, right after every node has grown for the year) or `forceupdate` (on demand, without advancing the year). If you `seteconomy` a node or reassign it between countries, these can look stale until one of those two runs.
- `projections` and `view-country` show growth rates — these are calculated **live**, straight from every owned node's current state, every time you run the command. They're never stale and never need `forceupdate`.

## Where to look

- `view <id>` — a node's live economic growth rate and its population growth rate + live forecast
- `country-status <country>` — a country's cached GDP/population (not growth rates — see `projections`)
- `view-country <country>` — a country's live GDP/population/growth rates, summed and aggregated from its nodes, plus its division count
- `projections` — every country's live economic growth rate and projected population growth rate
- `world status` — every country's cached GDP/population at a glance
