<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

The effects.yml file is where you'll find all the options of what specific effects will be granted to players in certain scenarios.

### food
* For each Minecraft food item, you may set the effects consuming it has on the player.

#### thirst
* This number may be set to a double value reflecting how much thirst this item either adds or removes (a negative number) once consumed.

#### health
* Another double value reflecting how much health (in half hearts) are added (or removed) to the player upon consumption.

#### temperature
* The final double value that denotes how many temperature degrees are added (or removed) from the player upon consumption.

#### effects
* A string list that shows what potion effects will be awarded to the player upon consumption of this food. Leaving square brackets ("[]") is an empty list (ie. no potion effects). We will go into this in more detail below.

***

### Potion Effects

Potion Effects may be configured in MyZ in a semi-intuitive manner. They are created using the simple syntax TYPE@duration.amplifier

#### TYPE
* The effect type must be one from the list found [here](https://hub.spigotmc.org/javadocs/bukkit/org/bukkit/potion/PotionEffectType.html). It must be exactly similar (capitals and underscores required).
* ie. CONFUSION or FAST_DIGGING

#### duration
* This is the duration of the potion's effect, in ticks. To calculate this number, simply take the number of seconds you want it to be applied and multiply it by 20.
* ie. 20 = one second, 100 = five seconds

#### amplifier
* This is the level amplifier of the potion. Not the level, but the amplifier. The level is always equal to amplifier + 1.
* ie. 0 = level one, 4 = level five

***

### potion_effects
Now, knowing the syntax, you may configure the final entries in this file.

### potion_effects.spawn
* These are the potion effects applied when the player spawns into the world.

### potion_effects.infection
* These are the effects granted upon infection, and every time the player takes infection damage thereafter.

### potion_effects.bleeding
* Similar to infection, but instead on bleeding.