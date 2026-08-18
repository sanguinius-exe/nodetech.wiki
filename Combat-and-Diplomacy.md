# Combat and Diplomacy

## War is required before anything fights

Two countries have to be **at war** before either can attack the other. `declare-war <country_a> <country_b>` puts them at war; `make-peace <country_a> <country_b>` ends it; `wars` lists everything currently in progress. There's no other precondition — no casus belli, no cost, no cooldown. Moving or attacking into enemy territory you're *not* at war with is refused outright, pointing you at `declare-war`.

## Two ways to attack

- **`move-division <country> <name> <destination_id>`** normally just relocates one division. If `destination_id` happens to be enemy territory you're at war with, it attacks instead, with just that division. Moving onto your *own* or unclaimed territory (or territory you're not at war with) still just relocates, same as always.
- **`group-attack <country> <origin_id> <destination_id>`** attacks with **every** division `country` has deployed at `origin_id`, as one combined force. It's refused if `destination_id` isn't enemy territory at all (use `move-division` to relocate there instead) or if you're not at war with whoever holds it.

Both funnel into the same combat resolution — the difference is only how many divisions attack together.

## How a battle resolves

Combat is immediate — there's no siege, no multi-turn buildup, just one exchange per attack. Each division's own combat strength is:

```
strength = manpower × (morale / 100) × (equipment_rating / 100) × terrain_modifier × random(0.85, 1.15)
```

The random factor is rolled independently per division, so two otherwise-identical forces don't produce the exact same outcome twice. Every attacking division's strength is summed (using the *attacking* terrain modifier for the node it's attacking **from**) against every defending division's strength (using the *defending* terrain modifier for the node **under attack**) — terrain affects the two sides differently:

| Terrain | Attacking from it | Defending it |
| --- | --- | --- |
| Plains | 1.0× | 1.0× |
| Desert | 0.95× | 1.0× |
| Forest | 0.9× | 1.15× |
| Urban | 0.9× | 1.25× |
| Hills | 0.85× | 1.2× |
| Mountain | 0.75× | 1.35× |
| Water | 1.0× | 1.0× |

Rough terrain is harder to launch an attack from but rewards defending it — a mountain garrison is a much tougher nut to crack than the same force on open plains.

## Casualties are proportional, not all-or-nothing

Both sides take losses in the same exchange, scaled by *relative* strength:

```
attacker_loss_fraction = total_defender_strength / total_strength
defender_loss_fraction = total_attacker_strength / total_strength
```

Every division on a side loses that fraction of its manpower, evenly — the weaker side bleeds more, but neither side comes away unscathed even if it wins decisively. A division that hits `0` manpower is destroyed outright and removed from the map.

## Who ends up holding the node

- If **any** defending division survives, the attack is repelled — surviving attackers stay exactly where they started (they don't retreat elsewhere, they just didn't take the node), just with reduced manpower.
- If **every** defending division is destroyed **and** at least one attacker survives, the node changes hands: survivors move onto it, ownership transfers to the attacking country, and the node comes out of the old owner's territory.
- If the entire attacking force is wiped out too, nothing changes hands (unsurprisingly).

A node that survives an attack goes right back to being an ordinary node — there's no lingering "contested" state. The same attacker can `group-attack`/`move-division` into it again later for another exchange.

## What this doesn't model

- No occupation, siege, or multi-turn battles — see above.
- No war goals, peace terms, or AI — `declare-war`/`make-peace` are just a flag between two country names, entirely up to the players.
- No naval- or air-specific combat rules — an `AIR_FORCE` division fights using the exact same formula as everything else (its `equipment_rating` is just usually set explicitly at creation rather than defaulting to `50.0`).

See [[Known Limitations]] for the full list, and [[Supply and Logistics]] for how a division that's short on supply ends up weaker in a fight before it even starts (both morale and equipment take a hit).
