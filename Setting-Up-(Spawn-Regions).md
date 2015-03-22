<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

Spawn regions are designed to give you fine-grain control over your mob spawning by allowing you to create areas where certain mobs spawn at a higher or lower percentage chance.

Note that small area selections will have less of an effect. Spawn regions **do not** reroute entity spawns to a location within the region, but rather, it allows any natural spawns in the area to complete at a higher percentage chance.

***

## Creating a region

Like configuring other options, you first must execute:

> /MyZ manage regions

With the wand that you're presented, select two locations (a left-click, and a right-click location).

If you select two locations on the same y-plane (use your F3 menu to determine your coordinates), the region will extend from sky to bedrock. Otherwise, the region will be a cube encompassing the exact region you have selected.

Once you're content with your selection, left click the air with the wand and you'll be prompted for the region properties. You must enter them in the following format:

> ZOMBIE, PIGMAN, GIANT, GUARD

Doing so will apply the properties to the region and save it. Each entry is a percentage chance multiplier of spawning. For example, if the default zombie spawn percentage is 80% and you've created a region with ZOMBIE set to 0.5 (50%), you will observe 40% zombie spawn rates (0.5 * 80 = 40).

Each entry is a double value representing a percentage multiplier (ie. "0.2, 0.0, 1.0, 2.0" is read as "20% zombie, 0% pigman, 100% giant, 200% guard").

## Checking Regions

You can determine the modifiers at your current location by right clicking with the MyZ wand for spawn regions.