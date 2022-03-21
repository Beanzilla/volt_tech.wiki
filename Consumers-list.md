## Volt Furnace

Consumes Volts to smelt items. (It's an electric furnace)

The consumption is based on cook time of the item. (1 Volt for each second of cook time per second)

> I.E. An item with a cook time of 3 seconds will consume 3 Volts per second for 3 seconds.

## Volt Repairer

Consumes Volts to repair tools/armor.

The consumption is based on how fast the repairer is set for.

| Speed Setting | Volt Consumption | Durability Repaired |
|---------------|------------------|---------------------|
| Eco           | 1 V/s            | 1 %/s               |
| Slow          | 4 V/s            | 5 %/s               |
| Medium        | 7 V/s            | 10 %/s              |
| Fast          | 11 V/s           | 25 %/s              |
| Instant       | 20 V/s           | 100 %/s             |

> Note, Volts consumed also includes the amount of durability repaired (100 durability repaired is equal to 100 Volts)

## Volt Healer

Consumes Volts to heal players.

The consumption is based on how frequent the healing occurs. (It will always heal by 1 point, but depends on how fast it will occur)

| Speed Setting | Volt Consumption | Frequency of healing |
|---------------|------------------|----------------------|
| Eco           | 4 V/s            | 1 HP per 5 seconds   |
| Slow          | 8 V/s            | 1 HP per 4 seconds   |
| Medium        | 13 V/s           | 1 HP per 3 seconds   |
| Fast          | 20 V/s           | 1 HP per 2 seconds   |
| Instant       | 24 V/s           | 1 HP per second      |
