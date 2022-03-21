## Volt Micro-Battery

This block can store small amounts of Volts, but it includes a small [Volt Bio-Generator](https://github.com/Beanzilla/volt_tech/wiki/Producers-List#volt-bio-generator) which produces a single percent of the batteries capacity.

The Volt Micro-Battery can be upgraded via Tiers.

| Tier | Volt Capacity | Self-Charging |
|------|---------------|---------------|
| 1    | 150 V         | 1 V/s         |
| 2    | 300 V         | 3 V/s         |
| 3    | 500 V         | 5 V/s         |

> Each upgrade for the Volt Micro-Battery costs `default:gold_ingot` or `mcl_core:gold_ingot` depending on game detected. (There is a secret Tier 4 for the Volt Micro-Battery which can not be craft/upgraded, holding 700 Volts and self-charges 7 Volts per second)

## Volt Capacitor

This block can store a large amount of Volts, but it consumes an amount based on total amount stored. (Great for if you are continuously producing Volts)

> The current max for a Volt Capacitor is 5000 Volts

| Capacity of Volts stored | Volts consumed in waste |
|--------------------------|-------------------------|
| 0-350 V                  | 1 V/s                   |
| 351-500 V                | 2 V/s                   |
| 501-750 V                | 3 V/s                   |
| 751-1000 V               | 4 V/s                   |
| 1001-1500 V              | 5 V/s                   |
| 1501-2000 V              | 6 V/s                   |
| 2001-2500 V              | 7 V/s                   |
| 2501-3000 V              | 8 V/s                   |
| 3001-3500 V              | 9 V/s                   |
| 3501-4000 V              | 10 V/s                  |
| 4001-4500 V              | 12 V/s                  |
| 4501-5000 V (Max)        | 14 V/s                  |

The Volt Capacitor can be upgraded via Tiers.

| Tier | Reduction to Volts consumed in waste\* |
|------|----------------------------------------|
| 1    | Reduces 0 V |
| 2    | Reduces 2 V |
| 3    | Reduces 4 V |

The Volt Capacitor upgrades consuming `default:diamond_block` or `mcl_core:diamond_block`, depending on game detected.

\* The reduction in Volts consumed in waste can not be 0 V or lower, As in there must be a waste of Volts. (I.E. -2 V/s can't occur, just like 0 V/s can't occur, but 1 V/s can)

> Since the reduction of Volts is displayed positive but will be negative within game and or in the API.

## Volt Battery

A standard block which stores vast amounts of Volts with little lost. (Batteries are inefficient regardless)

Volt Batteries can be upgraded via Tiers.

| Tier | Volt capacity | Volts consumed in waste |
|------|---------------|-------------------------|
| 1    | 750 V         | 1 V/s                   |
| 2    | 1500 V        | 2 V/s                   |
| 3    | 2250 V        | 3 V/s                   |
| 4    | 4000 V        | 3 V/s                   |
| 5    | 6500 V        | 4 V/s                   |

> Each upgrade costs `default:gold_block` or `mcl_core:gold_block`, depending on which game was detected. (There is a secret Tier 6 Volt Battery which can not be normally upgraded, It's capacity is 8000 Volts, with 4 Volts consumed per second in waste)
