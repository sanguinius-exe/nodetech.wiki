# Divisions and Military

## The two kinds of division

`division-types` lists eight: `INFANTRY`, `ARMOR`, `ARTILLERY`, `CAVALRY`, `AIRBORNE`, `ENGINEER`, `LOGISTICS`, `AIR_FORCE`. The first seven are plain divisions with the same fields; `AIR_FORCE` is different enough (aircraft type, equipment rating, aircraft count, range) that it's implemented as its own class with its own creation commands. Both kinds behave identically everywhere *except* creation — see [[Commands]] for exact syntax.

| Field | Applies to | Meaning |
| --- | --- | --- |
| `name` | all | Player-given, and the **primary way you refer to a division** in commands |
| `id` | all | Internal identifier, auto-generated — see below |
| `manpower` | all | Number of men currently in the division — reduced by combat losses, see [[Combat and Diplomacy]] |
| `max_manpower` | all | What it was raised at; what `recover` restores `manpower` to |
| `supply_requirement` | all | How much supply it needs each year — checked against the node it's on (pooled across its rail network) every `advance-year`/`apply-supply`; a shortfall dings morale and equipment, full coverage recovers equipment. See [[Supply and Logistics]] |
| `morale` | all | Defaults to `100.0`; reduced by combat losses and supply shortfalls |
| `equipment_rating` | all | Current gear condition, defaults to `50.0` for every division type including air force; feeds directly into combat strength |
| `equipment_cap` | all | The ceiling `equipment_rating` can recover toward (raise it with `set-equipment`), defaults to `50.0` |
| `location` | all | The node it's stationed on, or nothing if it's in reserve |
| `aircraft_type` | air force only | e.g. `"F-16"` — free text |
| `aircraft_count` | air force only | Number of aircraft in the division |
| `range` | air force only | Operational range |

Air force divisions are the one type where `equipment_rating` is a **required argument at creation** (`create-airforce-division`/`deploy-airforce`) rather than defaulting to `50.0` — the division starts right at its own cap, same as any other manually-set equipment rating.

## Names vs. IDs

Every division needs a **name** at creation time — this is what you type into `deploy-reserve` and what shows up first in every listing. Names must be **unique within their own country**, but *not* globally: `"Fedran Republic"` and `"Astoria"` can each have a division called `"1st Infantry"` with no conflict, because the game always knows which country's divisions it's searching when it does a name lookup.

Every division also gets an **ID** you never type yourself, like `Fedran Republic_div_3` — the deploying country's name baked right into the string, with its own independent counter per country (so `"Astoria"`'s divisions start their own count at `_div_1`, completely separate from `"Fedran Republic"`'s). You'll see it in brackets next to the name in listings (`1st Infantry [Fedran Republic_div_1]`), purely for disambiguation — it's not something you need to reference.

## The reserve

A division doesn't have to be sitting on a node. `create-division`/`create-airforce-division` create a division directly into its country's **reserve** — fully real, with a name and an ID, just not assigned anywhere yet. `deploy-reserve <country> <name> <id>` moves it out of reserve and onto a specific node (creating that node's `MilitaryDeployment` for the country if one doesn't already exist there). It's the same division object the whole time — deploying it doesn't create a new one.

If you don't need the two-step flow, `deploy`/`deploy-airforce` create and place a division on a node in a single command, skipping the reserve entirely.

`country-divisions <country>` and `world divisions` both show a country's full roster — deployed divisions (with their node) and reserve divisions (labeled `location reserve`) together.

## A note on ownership vs. deployment

A `MilitaryDeployment`'s `country` field is the country that deployed those divisions — it does **not** have to match the node's own `country` (its owner). A country can deploy divisions onto territory it doesn't control (an invasion force, for instance). `country-divisions`/`world divisions` follow the deploying country, not node ownership, when listing where a country's forces are.

## Fighting and supplying divisions

Two countries *can* still have divisions sitting on the exact same node with nothing happening — deployment alone doesn't force a fight. But `move-division`/`group-attack` will resolve one immediately if you move onto (or attack) enemy territory while at war with them, and every division's `supply_requirement` is checked against its node's supply once a year (or on demand). Both are big enough topics to get their own pages:

- [[Combat and Diplomacy]] — declaring war, how `move-division`/`group-attack` decide whether something's an attack, and exactly how `resolve_combat` turns manpower/morale/equipment/terrain into casualties.
- [[Supply and Logistics]] — where a node's supply comes from, how railroads pool it across a country's network, and what happens to a division that comes up short.

See [[Known Limitations]] for what's still genuinely unmodeled (there's no siege/occupation state, for instance — a fight resolves in one exchange, nothing tracks a node as "under siege" between turns).
