Throughout the plugin there are various places which will ask for a material. Depending on the Minecraft version your server is running the list of available material will be different as the game is constantly evolving. The updated JavaDoc list of valid material types can be found at the following page **[https://hub.spigotmc.org](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html)**. It is important to note that **NUMERIC MATERIAL IDS ARE NOT SUPPORTED** as they have been deprecated since 1.7.

In addition to materials you may also be required to specify a data value. Data values are block specific values which define a specific variation of a material. An example of this is for different STONE block types with the default 0 as stone, 1 as granite, 2 as polished granite etc.. A list of information and updated values can be found on the following page **[https://minecraft.gamepedia.com](https://minecraft.gamepedia.com/Java_Edition_data_values#Data)**. It is highly recommended you read up on data values if you're still unsure their purpose.

## Example Configurations
Below are some basic examples of required formats and the proper values to define a specific item/block.

**Red Wool**

_\<Material\>;\<Data\>_ = WOOL;14

**Andesite**

_\<Material\>;\<Data\>_ = STONE;5

**Stone (64 blocks)**

_\<Material\>;\<Data\>;\<Amount\>_ = STONE;0;64