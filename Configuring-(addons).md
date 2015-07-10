<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

The addons.yml file is where you'll find all the options of what specific features in MyZ you can enable or disable.

### enhance_anvils
* Disabling this will disable the [engineering feature](https://github.com/JordanSicherman/MyZ-API/wiki/Features-(Engineering)).

### thirst
* Disabling this will disable the [thirst feature](https://github.com/JordanSicherman/MyZ-API/wiki/Features-(Thirst)).

### enhanced_food
* Disabling this will prevent the half-heart regeneration experienced when eating a food object. It will also disable the visibility value associated with eating.

### wither_damage
* Disabling this will allow players to take damage when withered. Note that the wither effect is applied when players die and become zombies/ghosts.

### zombie.falldamage
* Disabling this will allow zombies to take fall damage. This only applies to zombies (ie. not pigmen or giants).

### zombie.burn_in_daylight
* Disabling this will allow zombies to burn in the daylight (as they do in Vanilla Minecraft).

### natural_regen
* Disabling this will prevent the Vanilla Minecraft health regeneration (due to full food bar).

### enderpearls_explode
* Disabling this will allow ender pearls to have their Vanilla effect (teleportation). If enabled, instead of teleporting the player, ender pearls will act as grenades.

### chat.local
* Disabling this will make all chat global (ie. not limited by proximity to other players).

### chat.radio
* Disabling this will prevent the radio from having any effect.

### chat.private
* Disabling this will prevent players from using @<name> to sent a private message to a player.

### enhanced_deathmessages
* Disabling this will make MyZ use Vanilla Minecraft death messages instead of its own.

### death.become_ghost
* Disabling this will disable the [ghostbourne](https://github.com/JordanSicherman/MyZ-API/wiki/Features-(Ghostbourne)) feature.

### death.become_zombie
* Disabling this will disable the [undead](https://github.com/JordanSicherman/MyZ-API/wiki/Features-(Undead)) feature. Alternatively, you can set "always" to true to make players always become undead upon death (instead of only when infected).

### enhance_furnaces
* Enabling this will prevent multiple players from opening the same furnace simultaneously.

### bandages
* Disabling this will disable bandage healing (right-clicking with a bandage).

### use_healing
* Disabling this will disable the [healing system](https://github.com/JordanSicherman/MyZ-API/wiki/Features-%28Healing%29)).

### reviving
* Disabling this will prevent [ghosts](https://github.com/JordanSicherman/MyZ-API/wiki/Features-(Ghostbourne)) from being revived.

### visibility
* Disabling this will disable visibility. Instead, zombies will target players based on their current experience level.

### bleeding
* Disabling this will prevent players from [bleeding](https://github.com/JordanSicherman/MyZ-API/wiki/Features-%28Bleeding-&-Infection%29).

### infection
* Disabling this will disable [infection](https://github.com/JordanSicherman/MyZ-API/wiki/Features-%28Bleeding-&-Infection%29).

### temperature
* Disabling this will prevent [temperature](https://github.com/JordanSicherman/MyZ-API/wiki/Features-(Temperature)) from having any effect.

### chests
* Disabling this will prevent any existing MyZ chests to not restock, or disappear when empty.

### scoreboard
* Disabling this will disable the stats command.

### hologram.display
* Disabling this will prevent MyZ from creating holograms (ie. those that appear when an entity is killed). Instead, the notification will appear in the action bar.

### hologram.chat
* Disabling this will prevent MyZ from using holographic (above head) chat. For this to be enabled, it must be set to true along with hologram.display.

### npc
* Disabling this will prevent combat NPCs from spawning on logout. Similarly, you can prevent them from turning into corpses upon death by disabling npc.corpses. If corpses are disabled, the combat NPC will just drop the player's items.

### followers
* Followers are user-specific MyZ mobs that, once found in the world, may be tamed and trained. This is currently a planned addition.

### block_protection
* Disabling this will cause MyZ to not track any block changes in the world. Leaving it enabled will enable the block protection feature.