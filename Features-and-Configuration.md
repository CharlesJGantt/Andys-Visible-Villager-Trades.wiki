# Features and Configuration

## Future trade tiers

The Resource Pack reveals the native generated collections for a villager's later levels. Minecraft retains control of purchase eligibility, prices, discounts, demand, stock, restocking, XP, and progression. Locked rows have no added purchase mapping. Native item renderers provide the available tooltip details in Classic and Pocket UI.

![Early locked librarian tiers](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/trades-visible-1.png)

![Later locked librarian tiers](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/trades-visible-2.png)

## Villager Details

Empty-hand crouch-interact supports villagers, zombie villagers, and Wandering Traders within eight blocks. It shows live type, name, profession when available, age, health, coordinates, and zombie-villager curing animation state. Carried inventory is read-only and is not trade stock.

![Villager status and tracking details](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/villager-details-1.png)

![Villager Details menu](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/villager-details-2.png)

![Read-only carried inventory](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/villager-carried-inventory.png)

Each entity can retain 32 observed events after tracking starts. A player's interaction list is filtered to that player. Observations can include player damage, a player killing a villager within 16 blocks, curing starting, and transformed spawns. Interaction does not establish purchase; transformation does not expose the prior entity. Records are never guessed or merged by proximity.

![Recorded player interactions](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/villager-player-interactions.png)

![Observed villager events](https://raw.githubusercontent.com/CharlesJGantt/Andys-Visible-Villager-Trades/main/images/observed-events.png)

## World settings

All four settings default to on:

| Setting | Effect |
|---|---|
| `enabled` | Allows the Villager Details gesture and recording |
| `inventory` | Shows carried inventory |
| `activity` | Records normal trading interactions |
| `observations` | Records supported damage, nearby death, curing-start, and transformation events |

As a current operator, interact with a block or entity using a stick renamed exactly `AdminTradeControll`, or use BDS commands. Changes save immediately for the world. Turning recording off preserves existing records. These settings do not hide the RP trade preview.
