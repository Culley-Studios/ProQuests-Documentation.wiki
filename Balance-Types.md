* **PLAYER_EXP** - Players EXP
* **PLAYER_LEVEL** - Players level
* **PLAYER_FOOD_LEVEL** - Players food level
* **PLAYER_HEALTH** - Players health
* **PLAYER_SATURATION** - Players saturation
* **VAULT** - Players Vault economy balance
* **WEEKLY_QUEST_POINTS** - Players weekly quest points
* **MONTHLY_QUEST_POINTS** - Players monthly quest points
* **TOTAL_QUEST_POINTS** - Players total quest points
* **PLAYER_POINTS** - Player Points economy balance
* **GANGS_PLUS_BANK** - Players gangs balance
* **TOKEN_ENCHANT** - Token Enchant token balance
* **TOKEN_MANAGER** - Token Manager token balance

## Balance Types (Not valid for cost requirements):
* **ACTIVE_QUESTS** - Players total active quests
* **COMPLETED_QUESTS** - Players total completed quests
* **ASKYBLOCK_LEVEL** - Players ASkyblock island level
* **USKYBLOCK_LEVEL** - Players USkyblock island level
* **PRO_VOTES_WEEKLY** - Players ProVotes weekly votes
* **PRO_VOTES_MONTHLY** - Players ProVotes monthly votes
* **PRO_VOTES_TOTAL** - Players ProVotes total votes
* **PLACEHOLDER** - Numeric value of a placeholder using PlaceholderAPI
* **PLAYER_STATISTIC** - Player specific in-game statistic
* **GANGS_PLUS_PLAYER_KDR** - Player Gangs+ KDR
* **GANGS_PLUS_PLAYER_KILLS** - Player Gangs+ kills
* **GANGS_PLUS_PLAYER_ASSISTS** - Player Gangs+ assists
* **EZ_BLOCKS_BROKEN** - Players EZBlocks broken blocks

## Statistic Balance Type
Statistic balance types allow you to specify specific Minecraft based statistic stats that are required to begin quests such as jumps. A list of valid statistics can be found in the link found in the general section at the top.

* **PLAYER_STATISTIC;{amount};{statistic type}**

The type itself works rather similarly to the placeholder type, however instead of a placeholder you specify a statistic type. Below is an example that would require the players jump stat to be above 500.

* **PLAYER_STATISTIC;500;JUMP**