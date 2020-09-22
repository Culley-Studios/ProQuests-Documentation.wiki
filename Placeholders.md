These placeholders can be used throughout the plugin. Some of which are limited to their use for example quest placeholders can only be used in situations which relate to a quest. These placeholders can be used in messages, menus, actions etc.

## Player Placeholders:
* **%player%** - players name
* **%player_displayname%** - players display name
* **%player_saturation%** - players saturation
* **%player_hunger%** - players hunger
* **%player_health%** - players health
* **%player_x%** - players X coordinate
* **%player_y%** - players Y coordinate
* **%player_z%** - players Z coordinate
* **%player_world%** - players world name
* **%player_level%** - players level
* **%player_exp%** - players experience
* **%player_multiplier%** - players points multiplier
* **%weekly_points%** - players monthly points
* **%monthly_points%** - players monthly points
* **%total_points%** - players total points
* **%total_active_quests%** - players active quest total
* **%total_completed_quests%** - players completed quests total
* **%active_quests%** - comma separated active quests
* **%max_active_quests%** - players maxed allowed quest total
* **%completed_quests%** - comma separated active quests

## Quest Placeholders:
* **%quest_identifier%** - the quest identifier
* **%quest_author%** - the uuid of the quest author
* **%quest_start_npc%** - the identifier of the start npc
* **%quest_end_npc%** - the identifier of the ed npc
* **%quest_remaining_duration%** - time remaining for completion
* **%quest_remaining_duration_seconds%** - seconds remaining for completion
* **%quest_remaining_duration_minutes%** - minutes remaining for completion
* **%quest_repeat_delay%** - time until the quest can be repeated
* **%quest_duration%** - amount of time to complete the quest
* **%quest_min_players%** - the minimum amount of players for the quest
* **%quest_max_players%** - the maximum amount of players for the quest
* **%quest_team_type%** - the team type for the quest
* **%quest_repeatable%** - true or false if it can be repeated
* **%quest_completed%** - true or false if it has been completed
* **%quest_cancelable%** - true or false if it can be canceled
* **%quest_command_start%** - true or false if it can be started via command
* **%quest_command_join%** - true or false if it can be joined via command
* **%quest_check_all%** - true or false if it checks all players for requirements
* **%quest_cancel_after_timer%** - true or false if it cancels after the duration
* **%quest_editable%** - true or false if it can be edited
* **%quest_disabled%** - true or false if it is disabled
* **%quest_join_active%** - true or false if it can be joined while active
* **%quest_require_invite%** - true or false if it requires an invitation
* **%quest_date_start%** - the date the quest was started
* **%quest_date_end%** - the date the quest ended
* **%quest_date_complete%** - the date the quest was completed
* **%quest_date_repeat%** - the date the quest can be repeated
* **%quest_required_quests%** - comma separated required quests
* **%quest_blacklisted_quests%** - comma separated blacklisted quests
* **%quest_allowed_worlds%** - comma separated allowed worlds
* **%quest_blacklisted_worlds%** - comma separated blacklisted worlds
* **%quest_allowed_regions%** - comma separated allowed regions
* **%quest_blacklisted_regions%** - comma separated blacklisted regions
* **%quest_complete_permissions%** - comma separated complete permissions
* **%quest_start_actions%** - comma separated start actions
* **%quest_progress_actions%** - comma separated progress actions
* **%quest_return_actions%** - comma separated return actions
* **%quest_invite_actions%** - comma separated invite actions
* **%quest_kick_actions%** - comma separated kick actions
* **%quest_cancel_actions%** - comma separated cancel actions
* **%quest_complete_actions%** - comma separated complete actions
* **%quest_total%** - total required to complete the quest*
* **%quest_total_formatted%** - total required to complete the quest formatted*
* **%quest_total_\<identifier\>%** - specific total of a required factor*
* **%quest_progress%** - current progress in the quest*
* **%quest_progress_formatted%** - current progress in the quest formatted*
* **%quest_progress_\<identifier\>%** - specific progress of a required factor*
* **%quest_progress_bar%** - a progress bar of your quest completion*

## Other Placeholders:
* **%server_motd%** - message of the day
* **%server_maxplayers%** - player maximum limit
* **%server_playercount%** - amount of online players
* **%global_multiplier%** - global points multiplier


Limited to certain quests*