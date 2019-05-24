ProQuests is a unique plugin designed to give players objectives and reward them for completing them accordingly. There is a large list of quests within the plugin and it is always growing. If you have any suggestions for new quests (could hook into other plugins as well) be sure to open an issue with a description of the quest you want added while following the [suggestion guidelines](https://github.com/JCulley/ProQuests-Documentation/wiki/Suggestion-Guidelines).

***

**type: \<[quest type](https://github.com/JCulley/ProQuests-Documentation/wiki/Internal-Quest-Types)\>** - The specific quest type

**duration: \<seconds\>** - The time the player has to complete it

**repeat_delay: \<seconds\>** - The duration before the quest can be repeated

**author: \<uuid string\>** - The UUID of the player who created the quest (pre-populated if created in-game)

**auto_start: \<true/false\>** - Whether or not the quest can be auto started

**repeatable: \<true/false\>** - Whether or not players can repeat the quest

**cancelable: \<true/false\>** - Whether or not players can cancel the quest

**command_start: \<true/false\>** - Whether or not players can start the quest via command

**command_join: \<true/false\>** - Whether or not players can join the quest via command

**check_all: \<true/false\>** - Whether or not checks need to be run for all players joining the quest or just the initial player(s)

**cancel_after_timer: \<true/false\>** - Whether or not to execute the end actions or complete actions when the timer ends

**editable: \<true/false\>** - Whether or not you want the plugin to be editable in game

**disabled: \<true/false\>** - Whether or not you want the quest to be used or not

**join_active: \<true/false\>** - Whether or not players can join quests that have already started

**require_invite: \<true/false\>** - Whether or not players need to receive an invite before they can join a quest

**start_npc: \<npc id\>** - The NPC which the quest can be started from

**end_npc: \<npc id\>** - The NPC the player must return to, to complete the quest

**start_balance: [<[balance type](https://github.com/JCulley/ProQuests-Documentation/wiki/Balance-Types)>]** - A list of required balances to start the quest

**start_cost: [<[balance type](https://github.com/JCulley/ProQuests-Documentation/wiki/Balance-Types)>]** - A list of required costs to start the quest

**complete_balance: [<[balance type](https://github.com/JCulley/ProQuests-Documentation/wiki/Balance-Types)>]** - A list of required balances to complete the quest

**complete_cost: [<[balance type](https://github.com/JCulley/ProQuests-Documentation/wiki/Balance-Types)>]** - A list of required costs to complete the quest

**required_quests: [<quest id>]** - A list of required quests before this can be started

**blacklisted_quests: [<quest_id>]** - A list of quests which cannot be active when starting

**allowed_worlds: [<world name>]** - A list of allowed worlds for progressing in the quest

**blacklisted_worlds: [<world name>]** - A list of blacklisted worlds for progressing in the quest

**allowed_regions: [<region name>]** - A list of regions which progress can be made (requires [World Guard](https://dev.bukkit.org/projects/worldguard))

**blacklisted_regions: [<region name>]** - A list of regions which progress cannot be made (requires [World Guard](https://dev.bukkit.org/projects/worldguard))

**complete_permissions: [<permission>]** - A list of permissions required to complete the quest

**start_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed upon starting the quest

**progress_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed when a player requests their progress

**return_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed once a player has completed a quest and they are required to return to an end npc

**invite_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed for a player who was invited to a quest

**kick_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed for a player who was kicked from a quest

**cancel_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed upon canceling the quest

**complete_actions: [<[action](https://github.com/JCulley/ProQuests-Documentation/wiki/Actions)>]** - A list of actions to be executed upon completion of the quest

***

**in_hand:** - An item the player must have in their hand to contribute to the quest

  **material: \<[material](https://github.com/JCulley/ProQuests-Documentation/wiki/Materials-and-Data-Values)\>** - The material of the item

  **data: \<[data value](https://github.com/JCulley/ProQuests-Documentation/wiki/Materials-and-Data-Values)\>** - The data value of the item

  **name: \<string\>** - The name of the item

  **effects: []** - Specific potion effects of the item (Format: \<PotionType\>;\<Amplifier\>;\<Duration\>)

  **lore: []** - The lore of the item

  **enchants: []** - The enchants of the item (Format: \<Enchant\>;\<Level\>)