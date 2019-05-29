**{} = Required value**

Actions are functions that can be run after certain conditions are met, they can be commands, items, sounds, etc. There is an extensive list of actions that can be performed.

## Actions
* **[Chance={percentage}] [{action}]** - Chance out of 100% that this action will be performed
* **[Delay={time}] [{action}]** - Delays the action to be performed after the delay period in seconds
* **[SyncTask][{action}]** - Performs the action in sync with the server tick
* **[PlayerCommand] {command}** - Executes the command as a player
* **[ConsoleCommand] {command}** - Executes the command as the console
* **[OperatorCommand] {command}** - Executes the command as an operator
* **[Broadcast] {message}** - Broadcasts the following message to the server
* **[Message] {message}** - Sends the following message to the player
* **[JSONBroadcast] {message}** - Sends the JSON message to the server
* **[JSONMessage] {message}** - Sends the JSON message to the player
* **[Sound] {sound value}** - Plays the sound for the player
* **[VaultGive] {amount}** - Adds the amount to the players Vault economy balance
* **[VaultTake] {amount}** - Takes the amount from the players Vault economy balance
* **[Teleport] {world name};{x};{y};{z}** - Teleports the player to the specified coordinates
* **[Teleport] {world name};{x};{y};{z};{yaw};{pitch}** - Teleports the player to the specified coordinates
* **[GiveItem] {material};{amount}** - Gives the player the specified item
* **[GiveItem] {material};{amount};{data}** - Gives the player the specified item
* **[GiveItem] {material};{amount};{data};{name}** - Gives the player the specified item
* **[TitleBroadcast] {title}** - Displays the title for the server
* **[TitleBroadcast] {title};{subtitle}** - Displays the title & subtitle  for the server
* **[Title] {title}** - Displays the title for the player
* **[Title] {title};{subtitle}** - Displays the title & subtitle  for the player
* **[ActionBarBroadcast] {message}** - Displays the action bar message for the server
* **[ActionBar] {message}** - Displays the action bar message for the player
* **[StartQuest] {quest identifier}** - Starts the specified quest for the player
* **[CancelQuest] {quest identifier}** - Cancels the specified quest for the player
* **[Bungee] {server}** - Sends the player to the specified bungee server
* **[AddPoints] {amount}** - Adds X points to the players points
* **[SubtractPoints] {amount}** - Takes X points from the players points

## JavaScript Actions:
You can also use JavaScript in your actions to further enhance what you can do with your rewards and other parts of the plugin.

_Example_
> [ConsoleCommand] eco give %player% [JavaScript=%quest_remaining_duration% * 20]

_Objects:_
* **BukkitPlayer** - The player who the action is being executed for
* **ProQuests** - The instance of the plugin
* **Quest** - The quest object the action is being executed for

## Example Configurations
Below are some basic examples of required formats and the proper values to define an action.

**Give a player $5000 using a Vault economy plugin**

_[VaultGive] {amount}_ = '[VaultGive] 5000'

**Send the player a title stating 'You did it!' with a 'Congrats' subtitle in red**

_[Title] {title};{subtitle}_ = '[Title] &4You did it!;&4Congrats'

**Have a 25% chance to give a player 64 diamonds**

_[Chance=\<percentage\>][GiveItem] {material};{amount}_ = '[Chance=25][GiveItem] DIAMOND;64'

**Display the players current progress of a numeric quest using an action bar ([Click to view all of the placeholders](https://github.com/JCulley/ProQuests-Documentation/wiki/Placeholders))**

_[ActionBar] {message}_ = '[ActionBar] &bCurrent prrogress: &7(%quest_progress_formatted%/%quest_total_formatted%)'