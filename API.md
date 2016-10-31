# Methods
Below are the methods that can be found in the API. Each serves its own unique function and will make things simpler to understand and use from an outside perspective. To use any of the following methods or functions you will need to get an instance of the API class which can be done by using the following:

    ProQuests.getInstance().getAPI()

Once you have the instance of the API class you're ready to start utilizing the functions and methods to gather or input information using ProQuests.

### General Methods
Updates the player object with the corresponding UUID.

    public void updatePlayer(QPlayer player)


Returns the player object with the corresponding UUID.

    public QPlayer getPlayer(UUID uuid)


Returns the quest object with the corresponding quest identifier.

    public Quest getQuest(String questId)


Returns an integer value of the amount of quests the player has completed.

    public int getTotalCompleted(UUID uuid)


Returns an integer value of the amount of quests the player currently has active.

    public int getTotalActive(UUID uuid)


### Registering Methods
Registers the new RegisteredCommand object with the ProQuests command manager. Each RegisteredCommand must have a unique identifier otherwise it will override the existing value.

    public void registerCommand(RegisteredCommand command)


Registers the new QuestExpansion object with the ProQuests expansion manager. Each QuestExpansion must have a unique expansion identifier or it will not register at all.

    public void registerExpansion(QuestExpansion expansion)


### Quest Specific Methods
Returns a string value of the active quest total with the corresponding quest identifier. It will return "N/A" if invalid.

    public String getQuestTotal(Player p, String questId)


Returns a string value of the players progress in the specific quest. It will return "N/A" if invalid.

    public String getQuestProgress(Player p, String questId)


Returns a string value with a progress bar of the players progress in the specific quest. It will return "N/A" if invalid.

    public String getQuestProgressBar(Player p, String questId)


Starts the quest with the corresponding identifier for the player specified. Will return true if successful and false if unsuccessful.

    public boolean startQuest(UUID uuid, String questId)


### Points Methods
Returns an integer value of the players weekly quest points.

    public int getWeeklyPoints(UUID uuid)


Returns an integer value of the players monthly quest points.

    public int getMonthlyPoints(UUID uuid)


Returns an integer value of the players total quest points.

    public int getTotalPoints(UUID uuid)


Adds the specified integer amount to the players point total. Calling this function will also trigger the QuestAddPointsEvent. This method will also return an integer value of the total points added (will factor in changes during event).

    public int addPoints(UUID uuid, int amount)


Subtracts the specified integer amount from the players point total. Calling this function will also trigger the QuestSubtractPointsEvent. This method will also return an integer value of the total points subtracted (will factor in changes during event).

    public int subtractPoints(UUID uuid, int amount)


Same as the subtractPoints method however only subtracts from the players weekly points.

    public int subtractWeeklyPoints(UUID uuid, int amount)


Same as the subtractPoints method however only subtracts from the players monthly points.

    public int subtractMonthlyPoints(UUID uuid, int amount)


Same as the subtractPoints method however only subtracts from the players total points.

    public int subtractTotalPoints(UUID uuid, int amount)


### Leaderboard Methods
Returns a HashMap of the specific leaderboard type.

    public HashMap<Integer, QPlayer> getLeaderboard(LeaderboardType type)