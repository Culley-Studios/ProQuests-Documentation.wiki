**{} = Required value, [] = Optional value**

**Main command:** /proquests

**Aliases:** [quest, quests, pquest, pquests, proquest]

An important thing to note is that if you have "op_global_perms" set to true in the config.yml anyone who is assigned the operator status will have every ProQuests permission and it will override any negate nodes. [Click here to read more about the config.yml](https://github.com/JCulley/ProQuests-Documentation/wiki/config.yml)

## Player Commands
* **/proquests help** - proquests.help
* **/proquests points** - proquests.points
* **/proquests menu** - proquests.menu
* **/proquests menu {identifier}** - proquests.menu.open.{identifier}
* **/proquests start {identifier}** - proquests.quest.start.{identifier}
* **/proquests join {player} {identifier}** - proquests.quest.join.{identifier}
* **/proquests invite {player} {identifier}** - proquests.quest.invite.{identifier}
* **/proquests kick {player} {identifier}** - proquests.quest.kick.{identifier}
* **/proquests progress {identifier}** - proquests.quest.progress.{identifier}
* **/proquests cancel {identifier}** - proquests.quest.cancel.{identifier}
* **/proquests leaderboard** - proquests.leaderboard
* **/proquests leaderboard {type}** - proquests.leaderboard

## Administrative Commands:
* **/proquests reload** - proquests.reload
* **/proquests create {identifier}** - proquests.quest.create
* **/proquests delete {identifier}** - proquests.quest.delete
* **/proquests edit {identifier}** - proquests.quest.edit
* **/proquests list {type}** - proquests.quest.list
* **/proquests multiplier {amount}** - proquests.multiplier.set
* **/proquests update leaderboard** - proquests.update.leaderboard
* **/proquests update week** - proquests.update.week
* **/proquests update month** - proquests.update.month
* **/proquests reset all** - proquests.reset.all _**(console only)**_
* **/proquests github {error/feature} {title}** - proquests.github
* **/proquests menu create {identifier}** - proquests.menu.create
* **/proquests menu delete {identifier}** - proquests.menu.delete
* **/proquests menu edit {identifier}** - proquests.menu.edit
* **/proquests npc create {identifier}** - proquests.npc.create
* **/proquests npc delete {identifier}** - proquests.npc.delete
* **/proquests npc edit {identifier}** - proquests.npc.edit
* **/proquests player delete {player}** - proquests.player.delete
* **/proquests player info {player}** - proquests.player.info
* **/proquests player multiplier {player} {amount}** - proquests.multiplier.set
* **/proquests player points {player} add {amount}** - proquests.points.add
* **/proquests player points {player} subtract {amount}** - proquests.points.subtract
* **/proquests player quest {player} start {identifier}** - proquests.admin.start
* **/proquests player quest {player} cancel {identifier}** - proquests.admin.cancel
* **/proquests player totalquest {player} add {identifier} {amount}** - proquests.totalquest.add
* **/proquests player totalquest {player} set {identifier} {amount}** - proquests.totalquest.set

# Other Permissions
* **proquests.active.{amount}** - The amount of quests a player can have active (this permission can only be used to increase the maximum active for a player. Smaller values will be overridden by the max active defined in the config.yml)
* **proquests.tab.complete** - Allows tab completion of commands
* **proquests.quest.autostart** - Allows for auto starting quests on login
* **proquests.quest.autostart.{identifier}** - The specific quest it will attempt to auto start