# Supply and Logistics

## Every node generates its own supply

A node's **local supply** is calculated from what's already there — you don't set it directly:

```
local_supply = 5.0 (base) + population × 0.005 + economic_output × 0.01 + (5.0 if BARRACKS is built)
```

Population and economic output dominate at any realistic scale — a rich, populous tile can generate enormous local supply on its own, while a poor rural one might only produce a few dozen. This means supply roughly tracks how developed a node is, not just whether you've built a barracks there (`BARRACKS` adds a flat `+5.0` on top, useful for a garrison on land that otherwise wouldn't support one).

## Railroads pool supply across a network

Supply isn't checked tile-by-tile in isolation. `build-railroad <id1> <id2>` (after `connect`ing the two nodes, if they aren't already) links them into a shared **rail cluster** — every node reachable from a given one by following only railroad links, staying within the same country's territory. A node with no railroad at all is its own cluster of exactly one.

Once a year (as part of `advance-year`), or on demand with **`apply-supply`** (see below), every rail cluster settles its own books:

1. Each node in the cluster first covers its own deployed divisions' `supply_requirement` from its own local supply.
2. Whatever's left over — a node with no divisions gives up all of it — gets pooled together.
3. That pool is split across whichever nodes in the cluster are still short, proportional to how much of the *cluster's total* shortfall each one represents.

So a rich interior node can backstop a poor or heavily-garrisoned frontier one, but only if a railroad actually connects them — a division stationed somewhere with no rail link is limited to whatever that one tile produces on its own, no matter how wealthy the rest of the country is.

## What happens to a division that comes up short

- **Fully covered** (by its own node or the pool): equipment climbs toward its `equipment_cap` by `5.0`.
- **Partially or fully unmet**: both morale (up to `15.0`) and equipment (up to `10.0`) take damage, scaled by how much of that division's own demand went unmet — a division that got half its supply loses about half the maximum penalty, not the full hit.

This matters beyond the numbers on a division's status line: both morale and equipment feed directly into combat strength (see [[Combat and Diplomacy]]), so a poorly-supplied army isn't just cosmetically weaker — it will actually lose fights it should win.

## `apply-supply`: checking the effect without advancing the year

`advance-year` runs a supply iteration automatically as part of everything else it does (growing every node's economy/population, refreshing country totals). If you just want to see what a new deployment, a freshly-built railroad, or a change in garrison size does to supply *right now* — without also advancing every node's economy — run **`apply-supply`** on its own. It reports how many divisions ended up fully supplied versus short, so you can tell at a glance whether a change actually fixed a shortfall.

## Where to look

- `view <id>` shows a node's local supply, current demand from anything deployed there, and the shortfall (if any) — see [[Commands]].
- `set-equipment <country> <name> <rating>` raises a division's equipment *cap* (the recovery ceiling) — it doesn't instantly refit it; that still takes a supplied year or a `recover`.
- `recover <country> <name>` instantly restores a division to full manpower, 100 morale, and its equipment cap, bypassing supply entirely.
