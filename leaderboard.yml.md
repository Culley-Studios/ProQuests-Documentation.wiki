## Settings

The general settings that can be changed for leaderboards.

    settings:
      total: 10
      update_delay: 600
      reset_on_month: true
      use_menu: true
      use_monthly_rewards: true
      use_weekly_rewards: true

* **total** - The total number of players to be kept track of in the leaderboards. The list of players will be limited to this amount when pulling the data.
* **update_delay** - The delay in seconds between leaderboard updates. This limits resource usage by only forcing updated on the leaders after a set interval of time has passed.
* **reset_on_month** - This toggle determines whether or not you want player data to automatically reset both their monthly stats when a new month begins, and their weekly stats when a new week begins.
* **use_menu** - This toggle defines whether or not you want to use in-game menus to display the leaders or to use a chat based system. If a valid menu cannot be found for the leaderboard type specified it will default to the chat system.
* **use_monthly_rewards** - Whether or not you want to reward specific ranked players once the month has ended. These rewards and positions can be defined later in the file.
* **use_weekly_rewards** - Whether or not you want to reward specific ranked players once the week has ended. These rewards and positions can be defined later in the file.

## Rewards

These are the rewards to be given to the players who meet the specified positions in the leaderboard. Both the monthly rewards and weekly rewards are formatted the same way.

    weekly_rewards:
      reward_identifier:
        positions: [1]
        actions:
        - '[GiveItem] DIAMOND;64'
        - '[Message] &e[&e&lQUESTS&e] &7You finished &a&l1st Place &7with the most weekly points! &7(&b%weekly_points% points&7)'
      rewards_identifier_2:
        positions: [2,3,4,5,6,7,8,9,10]
        actions:
        - '[GiveItem] GOLD_INGOT;16'
        - '[Message] &e[&e&lQUESTS&e] &7You finished in the top ten this week! &7(&a#%place%&7) &7(&b%weekly_points% points&7)'

* **reward_identifier** - The unique string identifier to be used to distinguish this reward. All reward identifier must be unique or they will not load properly.
* **positions** - An integer list of the specific positions that will receive this reward once either the week or the month has ended
* **actions** - The string list of all of the actions to be executed for these rewards. If the player is not online at the time of the period end then they will be saved until next login.