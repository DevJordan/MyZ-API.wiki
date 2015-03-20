<p align="center">
<img src="http://cdn.makeagif.com/media/3-20-2015/KqCcqi.gif" />
</p>

***

The mob AI is at the forefront of MyZ. It's what makes the entire game as dangerous as it is!

All mobs in MyZ have a number of different configurable values.

1. Speed (both without a target and with)
2. Jump height
4. Spawn rates
5. Spawn location limitations (including biomes and coordinates)
6. Health
7. Strength
8. Knockback resistance
9. Size of pack spawned (maximum)

And a few specific to an entity type.

Pigmen:
1. Magnitude of death explosion
2. Number of babies spawned
3. Natural baby spawns

Zombies:
1. Chance of becoming subtype (crawler, leather, chain, gold, iron)
2. Natural baby spawns

Giants:
1. Radius of explosion
2. Magnitude of explosion
3. Reinforcements (maximum/minimum)

Guards:
1. Skin (list of possibilities)
2. Equipment

The combination of all of these options makes for the mobs in MyZ really your own. And when you tie it all together, you get a unique experience.

The AI itself uses these options to decide how to proceed. By integrating all of the information you give it with how it perceives the world itself, the mob is able to make a semi-educated decision on who it can see and what it should do.

Visibility is the largest factor in how a MyZ mob picks its target. When a target is seen, the mob locks on, hot in pursuit until the target is lost. Once lost, the mob will run to its last seen location and sniff for more clues.

MyZ mobs also interact well with their environment. Guards will stroll for undead mobs, and undead mobs will look for guards. If one mob sees a target, it emits a short-range signal to get the members of its pack to help in attacking.