ProQuests is a unique plugin designed to give players objectives and reward them for completing them accordingly. There is a large list of quests within the plugin and it is always growing. If you have any suggestions for new quests (could hook into other plugins as well) be sure to open an issue with a description of the quest you want added while following the [suggestion guidelines](https://github.com/JCulley/ProQuests-Documentation/wiki/Suggestion-Guidelines).

***

**type: BREAK_QUEST** - The specific quest type

**duration: \<int\>** - The time the player has to complete it

**repeat_delay: \<int\>** - The duration before the quest can be repeated

**repeatable: \<boolean\>** - Whether or not players can repeat the quest

**cancelable: \<boolean\>** - Whether or not players can cancel the quest

**command_start: \<boolean\>** - Whether or not players can start the quest via command

**cancel_after_timer: \<boolean\>** - Whether or not to execute the end actions or complete actions when the timer ends

**start_npc: \<npc id\>** - The NPC which the quest can be started from

**end_npc: \<npc id\>** - The NPC the player must return to, to complete the quest

**start_balance: []** - A list of required balances to start the quest

**start_cost: []** - A list of required costs to start the quest

**complete_balance: []** - A list of required balances to complete the quest

**complete_cost: []** - A list of required costs to complete the quest

**complete_permissions: []** - A list of permissions required to complete the quest

**required_quests: []** - A list of required quests before this can be started

**blacklisted_quests: []** - A list of quests which cannot be active when starting

**allowed_worlds: []** - A list of allowed worlds for progressing in the quest

**blacklisted_worlds: []** - A list of blacklisted worlds for progressing in the quest

**allowed_regions: []** - A list of regions which progress can be made (requires World Guard)

**blacklisted_regions: []** - A list of regions which progress cannot be made (requires World Guard)

**start_actions: []** - A list of actions to be executed upon starting the quest

**progress_actions: []** - A list of actions to be executed when a player requests their progress

**cancel_actions: []** - A list of actions to be executed upon canceling the quest

**complete_actions: []** - A list of actions to be executed upon completion

***

**in_hand:** - An item the player must have in their hand to contribute to the quest

  **material: \<material\>** - The material of the item

  **data: \<int\>** - The data value of the item

  **name: \<string\>** - The name of the item

  **effects: []** - Specific potion effects of the item (Format: <PotionType>;<Amplifier>;<Duration>

  **lore: []** - The lore of the item

  **enchants: []** - The enchants of the item (Format: \<Enchant\>;\<Level\>)