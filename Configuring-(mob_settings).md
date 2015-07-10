<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

The mob_settings.yml file is where you'll find everything relating to specific MyZ mobs. Most entries are fairly similar, so I will not go into too much detail.

### spawn.chance
* This is the percentage chance a spawn event has of completing (ie. 4% results in 4% of natural spawns completing).

### pack.minimum/maximum
* This is the size of the pack that is spawned, from a minimum to a maximum value. If, at the time of spawning, the current entity count is out of alignment in the world, this will be a fuzzy limit.

### biome.excludes
* This is a list of biomes that this mob is excluded from spawning in. Each entry must be in Minecraft biome name format (ie. what you see in the F3 screen).

### limits.minimum/maximum_z
* The spawn limitations placed on this mob. Their z-coordinate must be within these numbers.

### limits.enabled
* Whether or not this mob will be limited by their minimum/maximum_z.

### attribute.health
* The health of this mob (in half hearts).

### attribute.speed.no_target
* The speed of this mob when it lacks a target in some unknown Minecraft metric.

### attribute.speed.target_multiplier
* This is the speed of the mob when it obtains a target in the same metric as no_target. This value is halved for babies.

### attribute.knockback_resistance
* The percentage of knockback resistance this mob has (ie. 0.5 is 50% resistance).

### attribute.damage
* The (raw) damage that this mob inflicts. Note that this is raw damage and will be processed with potion effects/armor/weaponry.

### attribute.jump.multiplier
* The jump multiplier of this mob, in percentage (ie. 1.05 is 105%).

### attribute.leap.multiplier
* The leap multiplier of this mob, in percentage. This is used when calculating how strongly a jumper type zombie will leap towards its target.

### babies
* Whether or not the baby version of this mob will naturally spawn.

### drops
* The drops of this mob, not including any standard rotten flesh drops. This should not be configured manually, but instead, the "/MyZ drops" command should be used.

### pigman.explode.adult.amount
* The number of babies that will be spawned when an adult pigman dies.

### pigman.baby.magnitude
* The magnitude of explosion when a baby pigman dies. Explosion power magnitudes can be referenced [here](http://minecraft.gamepedia.com/Explosion).

### zombie.type.<type>.chance
* The chance (as a percentage) of a zombie spawning with a certain type.

### zombie.subtype.crawler.chance
* The chance that a zombie has of spawning as a crawler. Crawlers have a reduced speed (with target) metric of 75% (35% as a baby).

### guard.names
* This is a list of names that a guard can spawn with. Its skin will reflect its name.

### guard.equipment
* The equipment that a guard will wear. Generally, this entry is the same as the name of a Minecraft item, capitalized and replacing spaces with underscores. If you wish this to be set to nothing, use "AIR".

### guard.become_zombie_on_death
* Whether or not guards will become zombies when they die.

### biome.includes
* Biomes that this mob is permitted to spawn in (similar to biome.excludes, but reversed).

### giant.ability.reinforcement.maximum/minimum
* The maximum and minimum size of a giant's reinforcements.

### giant.ability.reinforcement.chance
* The chance as a percentage of a giant spawning reinforcement zombies (upon taking damage).

### giant.ability.stomp.slowness.radius
* The radius around the giant to which a stomp will apply the potion effect "Slowness".

### giant.ability.stomp.magnitude
* The magnitude of the explosion when a giant stomps. Values can be referenced [here](http://minecraft.gamepedia.com/Explosion).

### general.spawn.biome.excludes
* The general (ie. applies to all MyZ mobs) spawn biome exclusions.

### npc.lifetime_ticks
* The length of time an NPC will remain spawned for before despawning. This value is in ticks (1 second = 20 ticks).

### default_mobs
* The default Minecraft mobs that will remain enabled. By default, MyZ sets these to false (ie. only spawns MyZ mobs) but you may enable any additional ones you wish.