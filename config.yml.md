## General

The general settings which will be used throughout the plugin.

    general:
      server_identifier: server
      use_folders: true
      update_interval: 60
      use_creator_tips: true
      use_tab_complete: true
      use_multipliers: true
      global_multiplier: 1.0
      op_global_perms: false

* **server_identifier** - The unique string identifier used for the server. This is critically important if you are syncing data with one database over multiple servers.
* **use_folders** - A boolean value defining whether or not to use the folder based system for Quests, Menus, NPCs, and more. If set to false all of these will be grouped in one universal file.
* **update_interval** - The interval in seconds which determines how often the plugin will run its update event. This is used for a number of internal functions such as autosaving data every interval. It is recommended to keep this value above (30) and less than (300) seconds to keep performance optimal.
* **use_creator_tips** - A toggle defining whether or not you want creator tips to be displayed through the action bar when using any in-game creators. You can modify the tips to be displayed in the locale.yml
* **use_tab_complete** - A toggle which either enables (true) or disables (false) tab completing commands throughout the plugin. If this is set to true you will also need the tab complete permission (proquests.tab.complete) to have the ability to use this feature.
* **use_multipliers** - A boolean value determining if you want to use the built in multiplier system for quest points. This needs to be set to true if you plan on using personal or global multipliers.
* **global_multiplier** - A double value defining the global multiplier which all players will receive when they are awarded any quest points. If the player has a personal multiplier it will be added on top of the existing one (ex. Personal = 1.5, Global = 0.75 the total multiplier would be 2.25).
* **op_global_perms** - A boolean value determining whether or not players with the OP status will have permissions for every ProQuests permission (will even override negate nodes).

## Database

The database settings/credentials for your chosen database method.

    database:
      use_mysql: false
      host: localhost
      port: '3306'
      database: database
      username: username
      password: password
      join_delay: 5

* **use_mysql** - A boolean value defining whether or not you want to use MySQL (true) or the built in SQLite (false).
* **host** - The host address to connect to the MySQL server
* **port** - The host port to connect to the MySQL server (by default its '3306')
* **database** - The database name on the MySQL server.
* **username** - The username credential used to connect to the MySQL server.
* **password** - The password credential used to connect to the MySQL server.
* **join_delay** - The total duration in seconds to give the database for a response after requesting data. This means that after joining a player will have to wait this long before using the plugin features (while it loads their data). It is highly recommended you leave this value above (2) seconds.

## Menu Settings

The generalized settings to be used throughout the menus in the plugin.

    menu_settings:
      update_menus: true
      update_delay: 5
      default_menu: default

* **update_menus** - A toggle value defining whether or not you want items in menus to be updated while kept open for a duration of time. This will update all the placeholder values used in item names, and lores.
* **update_delay** - If you have the 'update_menus' toggle set to true this is the delay between updates in seconds, meaning that items will be updated every X seconds (if they have placeholder values).
* **default_menu** - The string identifier of the menu that will be opened if no specific identifier is specified while using the command. For example if the player simply entered the command /proquests if would open the menu with the linked identifier.

## Quest Settings

The generalized quest settings which are more player specific relating to the starting/finishing of quests

    quest_settings:
      max_active: 10
      invite_timeout: 300
      allow_creative: true
      allow_op: true
      obtain_command: qfinish

* **max_active** - An integer value defining the max amount of quests that the player can have active at a single time. To override this value for a specific player you can give them the following permission (proquests.active.{amount}) replacing the amount with the max amount you want the player to have the ability to have active at a time (the active permission only increases the maximum active providing a permission with a smaller value will be overridden by the max active defined in the config.yml).
* **invite_timeout** - The duration in seconds before a quest invite request will no longer be valid. If this time duration passes a player can always be re-invited.
* **allow_creative** - Whether or not you want to allow players to start a quest in creative mode. If set to true, you will not be able to start/join quests in this game mode.
* **allow_op** - Whether or not you want to allow players to start a quest while an operator. If set to true, you will not be able to start/join quests.
* **obtain_command** - The string command that must be executed for a player to complete any obtain quest. Once a player retrieves all of the items for the quest they would need to enter the following command or it WILL NOT check for completion at any point.

## Progress Bar

The settings to be used for the progress bar placeholders which can be used throughout total numerical based quests. These are more of formatting options for the progress bar placeholders.

    progress_bar:
      bar_start: '&f┃'
      bar_unfinished: '&7░'
      bar_finished: '&f░'
      bar_end: '&f┃'

## Confirmation Menus

For specific options throughout the plugin there is the added option to define whether or not you must confirm your selection through a confirmation menu. By setting any of the following to true, it will require that you complete the confirmation for the specific function.

    confirmation_menus:
      cancel_creation: true
      join_quest: true
      kick_quest: true
      delete_quest: true
      delete_menu: true
      delete_npc: true
      player_delete: true