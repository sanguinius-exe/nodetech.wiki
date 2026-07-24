# Divisions and Military

## The two kinds of division

`division-types` lists eight: `INFANTRY`, `ARMOR`, `ARTILLERY`, `CAVALRY`, `AIRBORNE`, `ENGINEER`, `LOGISTICS`, `AIR_FORCE`. The first seven are plain divisions with the same fields; `AIR_FORCE` is different enough (aircraft type, equipment rating, aircraft count, range) that it's implemented as its own class with its own creation commands. Both kinds behave identically everywhere *except* creation — see [[Commands]] for exact syntax.

| Field | Applies to | Meaning |
| --- | --- | --- |
| `name` | all | Player-given, and the **primary way you refer to a division** in commands |
| `id` | all | Internal identifier, auto-generated — see below |
| `manpower` | all | Number of men in the division |
| `supply_requirement` | all | Modeled but not yet consumed by any game logic |
| `morale` | all | Defaults to `100.0` |
| `location` | all | The node it's stationed on, or nothing if it's in reserve |
| `aircraft_type` | air force only | e.g. `"F-16"` — free text |
| `equipment_rating` | air force only | A number you define the scale for |
| `aircraft_count` | air force only | Number of aircraft in the division |
| `range` | air force only | Operational range |

## Names vs. IDs

Every division needs a **name** at creation time — this is what you type into `deploy-reserve` and what shows up first in every listing. Names must be **unique within their own country**, but *not* globally: `"Fedran Republic"` and `"Astoria"` can each have a division called `"1st Infantry"` with no conflict, because the game always knows which country's divisions it's searching when it does a name lookup.

Every division also gets an **ID** you never type yourself, like `Fedran Republic_div_3` — the deploying country's name baked right into the string, with its own independent counter per country (so `"Astoria"`'s divisions start their own count at `_div_1`, completely separate from `"Fedran Republic"`'s). You'll see it in brackets next to the name in listings (`1st Infantry [Fedran Republic_div_1]`), purely for disambiguation — it's not something you need to reference.

## The reserve

A division doesn't have to be sitting on a node. `create-division`/`create-airforce-division` create a division directly into its country's **reserve** — fully real, with a name and an ID, just not assigned anywhere yet. `deploy-reserve <country> <name> <id>` moves it out of reserve and onto a specific node (creating that node's `MilitaryDeployment` for the country if one doesn't already exist there). It's the same division object the whole time — deploying it doesn't create a new one.

If you don't need the two-step flow, `deploy`/`deploy-airforce` create and place a division on a node in a single command, skipping the reserve entirely.

`country-divisions <country>` and `world divisions` both show a country's full roster — deployed divisions (with their node) and reserve divisions (labeled `location reserve`) together.

## A note on ownership vs. deployment

A `MilitaryDeployment`'s `country` field is the country that deployed those divisions — it does **not** have to match the node's own `country` (its owner). A country can deploy divisions onto territory it doesn't control (an invasion force, for instance). `country-divisions`/`world divisions` follow the deploying country, not node ownership, when listing where a country's forces are.

## What's *not* modeled

There's no combat. Two countries can have divisions sitting on the exact same node and nothing resolves the conflict — it's purely a data/logistics layer right now, not a battle system. `supply_requirement` is tracked per division but nothing currently consumes or checks it. See [[Known Limitations]] for the full list.
