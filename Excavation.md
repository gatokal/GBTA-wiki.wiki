# Description
Excavation is a skill in NekoMMO that is based on gathering blocks typically broken with a shovel. At high levels of excavation, the player can uncover additional treasures within blocks broken with a shovel.

# Leveling Up
Excavation levels up through digging specific blocks with a shovel. You do not gain xp if you use anything other than a shovel. The max level is 1000. The amount of experience gained is configurable in `config/experiencebases.yml`.

## Default Experience Values
| Block              | Experience Gained |
| ------------------ | ----------------- |
| clay               | 40                |
| dirt               | 40                |
| grass              | 40                |
| retro grass        | 40                |
| gravel             | 40                |
| sand               | 40                |
| soul sand          | 40                |
| mud                | 80                |
| scorched dirt      | 40                |
| scorched grass     | 40                |
| rich scorched dirt | 100               |
| brimsand           | 40                |
| sulfur block       | 40                |

## Level Curve
Experience is hardcoded to be a linear curve. The formula for the experience cap for each level is:

$1000 + (20 \times \text{CurrentLevel})$

You can calculate the total experience required to reach a level from level 0 using the formula:
$(1000 \times \text{Level}) + (10 \times \text{Level}) \times (\text{Level} − 1)$

For example level 10:

$(1000 \times 10) + (10 \times 10) \times (10-1)$

$10,000 + 100 \times 9$

$10,000 + 900$

$10,900$

| Level | XP To Next Level | Total XP from 0 |
| ----- | ---------------- | --------------- |
| 0     | 1,000            | 0               |
| 1     | 1,020            | 1,000           |
| 2     | 1,040            | 2,020           |
| 3     | 1,060            | 3,060           |
| 10    | 1,060            | 10,900          |
| 50    | 1,200            | 74,500          |
| 100   | 3,000            | 199,000         |
| 200   | 5,000            | 598,000         |
| 300   | 7,000            | 1,197,000       |
| 500   | 11,000           | 2,995,000       |
| 999   | 20,980           | 10,969,020      |
|1000   | MAX              | 10,990,000      |

# Treasures
## Behavior
Treasure drops roll on breaking any block in its table. For each treasure the player meets the level requirements of, a roll is attempted on block break using the correct tool (a shovel). It drops in addition to the original block broken. You can roll multiple treasures at once, although the chances of this are exceedingly rare considering the low default values.

The chance to drop any treasure does not scale with level, it is fixed to the drop chance in its table. A player at level 50 Excavation has the same chance to drop glowstone dust from dirt as a player at level 1000 Excavation.

The minimum level describes the level at which the treasure can be rolled. For example, by default you cannot get glowstone dust from dirt before excavation level 50. The primary purpose of leveling up excavation is to unlock more treasures that can drop. Since it is possible to roll multiple treasures at once, and due to having access to more treasures to roll, you may still technically get "more" treasure than players with lower excavation levels despite the chances of each individual treasure remaining fixed.

## Default Treasures
These values are configurable in `/config/treasures.yml`

The defaults are configured as follows:
| Treasure       | Block Broken | Minimum Level | Chance | 
| -------------- | ------------ | ------------- | ------ |
| stick          | mud          | 10            | 2%     |
| sulfur         | brimsand, sulfur block, scorched dirt, scorched grass, rich scorched dirt | 25 | 4% |
| glowstone dust | dirt, grass, retro grass, sand | 50 | 5% | 
| feather        | mud          | 50            | 1%     |
| coal           | dirt, gravel, scorched dirt | 75 | 3% |
| gunpowder      | gravel       | 100           | 10%    |
| slime ball     | clay         | 150           | 5%     |
| bone           | gravel, mud  | 200           | 10%    |
| apple          | grass, retro grass | 250           | 0.1%   |
| egg            | grass, retro grass | 250           | 1%     |
| string         | clay         | 250           | 5%     |
| nethercoal     | scorched dirt, scorched grass, rich scorched dirt, brimsand | 300 | 2% |
| diamond        | dirt, grass, retro grass, sand, gravel, clay, soul sand, mud | 350           | 0.13%  |
| raw iron ore   | gravel, dirt | 400 | 0.3% |
| red mushroom   | dirt, grass, retro grass, mud | 500           | 0.5%   |
| brown mushroom | dirt, grass, retro grass, mud | 500           | 0.5%   |
| bucket         | clay         | 500           | 0.1%   |
| clock          | clay         | 500           | 0.1%   |
| raw gold ore   | gravel, sand, rich scorched dirt | 600 | 0.1% |
| soul sand      | sand         | 650           | 0.5%   |
| cake           | dirt, grass, retro grass, sand, gravel, clay, soul sand | 750           | 0.05%  |
| cobweb         | clay         | 750           | 5%     |
| quartz         | dirt, grass, retro grass, sand, gravel, soul sand | 850           | 0.5%   |
| netherrack     | gravel       | 850           | 0.5%   |

# Grinding
There is no anti-grind protection like traditional mcMMO, nor is it a planned feature. Blocks you break can be placed and mined again for more experience, and they will also roll treasure drops again. Theoretically, you could make a piston machine to grind scorched dirt or brimsand for nether coal and set up an autoclicker or a macro script to level up while AFK. The server owner is expected to change the config values to balance this. Some drops, like nether coal, for example, can prove to be extremely lucrative if farmed in this fashion, but it requires a high level of excavation.