## Volt Hub

While this block by itself doesn't produce Volts it is needed for any Volt Tech power "Grid".

> There can be only 1 Volt Hub and all Volt Nodes (see below) must be connected to a Volt Hub to transfer Volts.

A Volt Hub includes who has access to the Volt Tech machines and Volt Tech devices. (I.E. It's the Security station/manager)

## Volt Node

This block also doesn't produce Volt energy, but it is used to extend the distance at which a Volt Tech power Grid is distributed.

> There can be any number of Volt Nodes connected to a single Volt Hub, Volt Nodes can connect to other Volt Nodes to make a chain of distributed Volt energy.

## Volt Xfer

This block is only available in the Minetest Game due to it's optional dependency of [Technic](https://content.minetest.net/packages/RealBadAngel/technic/).

This block converts either Volts to LV, MV or HV or converts LV, MV or HV into Volts. (There is no conversion cost)

> I.E. To convert 1000 Volts into LV it would simply convert into 1000 LV produced (Consuming 1000 Volts per second)

This block can consume, but can also produce.

## Volt Link

This block can transport Volts to another connected Volt Link, thus the crafting recipe gives you 2 Volt Links.

There is an additional draw to the Volt grid based on the distance involved via the Volt Link.

| Distance Range | Volts consumed when Volt Link active |
|----------------|--------------------------------------|
| 0-500 blocks   | 1 V per block |
| 501-2500 blocks | 2 V per block |
| 2501-5000 blocks | 3 V per block |
| 5001 and greater | 4 V per block |

> I.E. 2 Volt Links are exactly 240 blocks away (power draw of 240 V/s, using 1 V per block) / Another 2 Volt Links are exactly 1000 blocks away (power draw of 2000 V/s, using 2 V per block)

A Volt Link can support transferring power to, transferring power from, and a bi-directional transferring power.

## Volt Burner

This block produces Volts based on burnable items.

The rate at which it produces is double the burn time of the item, while the burn time is the length at which it produces per item.

> I.E. A item with a burn time of 5 would produce 10 Volts per second for 5 seconds.

This item is great for starting with the mod, but should be replaced with a more advanced producer or multiple of a equal level producer.

## Volt Bio-Processor

This block produces Volts based on plant like items.

It produces various Volts depending on the type of the plant. (Leaves and Saplings are the items it uses)

> I.E. A `default:leaves` (Apple Tree Leaves) would produce 8 Volts per second for 10 seconds. (Note, it can accept leaves and saplings which could be burnable, but more effective here)

## Volt Bio-Generator

This block produces a small amount of Volts but produces it indefinitely with no requirements. (Except needing to be on a Volt Tech power Grid)

This item is able to be upgraded via Tiers.

| Tier | Volts produced per second |
|------|---------------------------|
| 1\*  | 3 V/s |
| 2    | 5 V/s |
| 3    | 9 V/s |

\* The Bio Generator starts at Tier 1 and can be upgraded 2 times. (Each upgrade costs a Gold Block, Either `default:gold_block` or `mcl_core:gold_block` depending on what game Volt Tech detected)

> Bio Generators are more expensive, but supply infinite amounts of power, thus great mid to late game tools. (A special Tier 4 is available but uncraftable by normal means, it produces 11 Volts per second)

## Volt Panel

A advanced Solar panel which supports producing variable power. (This is one of the main producers of the mod that will be most used)

Volts produced varies based on time.

| Time | Volts produced per second |
|------|---------------------------|
| 7:00 AM (Morning/Dawn) | 1 V/s |
| 7:15 AM | 3 V/s |
| 7:30 AM | 4 V/s |
| 7:45 AM | 6 V/s |
| 8:00 AM | 7 V/s |
| 8:30 AM | 8 V/s |
| 9:00 AM | 9 V/s |
| 10:00 AM | 11 V/s |
| 11:00 AM | 12 V/s |
| 12:00 PM (Afternoon/Mid-Day) | 13 V/s |
| 1:00 PM | 15 V/s |
| 2:00 PM | 17 V/s |
| 3:00 PM | 20 V/s |
| 4:00 PM | 25 V/s |
| 4:30 PM (Power Dropoff) | 20 V/s |
| 5:00 PM | 17 V/s |
| 6:00 PM | 12 V/s |
| 7:00 PM | 9 V/s |
| 8:00 PM | 6 V/s |
| 8:30 PM | 3 V/s |
| 9:00 PM (No more power till 7AM) | 0 V/s |

Volt Panels can be upgraded via Tiers.

| Tier | Bonus Volts regardless of time (Excluding 9PM to 7AM) |
|------|-------------------------------------------------------|
| 1 \* | 0 (No bonus) |
| 2 | 1 |
| 3 | 3 |
| 4 | 5 |

\* Volt Panels start at Tier 1 getting no bonuses to Volts produced. (Each upgrade costs only a Gold Ingot, Either `default:gold_ingot` or `mcl_core:gold_ingot`, based on what game was detected by Volt Tech)

## Volt Reactor

This block has option features based on what mods are present. (If [Technic](https://content.minetest.net/packages/RealBadAngel/technic/) is installed it uses actual Uranium Fuel)

The Volt Reactor is a late-game block, but it produces steady amount of Volts and can be somewhat renewable (unlike the Volt Burner unless your using wood).

The Volt Reactor consumes 1 fuel each Minetest game day. (1 day in Minetest is approximately 24 minutes (real time), where each minute is 1 second (real time))

Fuel can be anything from:

- `default:mese`
- `mesecons:redstone` (If MineClone is the detected game)
- `technic:uranium_fuel` (If Minetest Game is the detected game and Technic was also detected)

The Volt Reactor produces considerable amount of Volts per second. (Approximately 25 Volts per Tier)

Volt Reactors can be upgraded via Tiers.

| Tier | Volts produced per second |
| 1 \* | 25 V/s |
| 2 | 30 V/s |
| 3 | 40 V/s |
| 4 | 45 V/s |
| 5 | 55 V/s |

\* Volt Reactors start at Tier 1 and can be upgraded with a Diamond Block. (Either `default:diamond_block` or `mcl_core:diamond_block`, depending on what game was detected by Volt Tech)

> A secret 6th Tier is added to Volt Reactors (but no normal crafting upgrade to upgrade to it), the 6th Tier produces 88 Volts per second.
