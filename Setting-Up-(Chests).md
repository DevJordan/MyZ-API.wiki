<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

MyZ chests are super powerful. You can even get every chest in your world setup as easily as executing one command. By default, there are a good number of built-in lootsets for you to use. If you wish to, you can create custom lootsets.

When a player closes a MyZ chest, if it is empty, it will disappear in a cloud of smoke. It will respawn after a configurable amount of time afterwards with its contents regenerated.

***

## Creating a Lootset

Lootsets are tables of items that can be applied to a chest. The chest then picks several items from the lootset, depending on your preferences, to spawn.

To create a lootset, just execute the command:

> /MyZ manage chests

This is the overarching MyZ chest command. You will be presented with a MyZ wand and your gamemode changed to creative. Left clicking the air will allow you to create a lootset. You will then be prompted to name the lootset. Enter the name in chat, and once you've done that, you will be presented with the lootset creator GUI.

To use the GUI, just place an item from your inventory into the 9-slot inventory that opens. Upon placing it, the inventory will close and you will be prompted for properties for the item. You must format the properties as the following:

> MINIMUM, MAXIMUM, SPAWN_CHANCE

Once you enter valid properties, the GUI will open again for you to add another item to the lootset. Once you've finished adding items, just close the GUI without adding any item to finalize.

## Assigning Lootsets

There are two ways to assign lootsets to chests. The first is to simply execute the command:

> /MyZ auto assign chests

This will iterate through every chest in the loaded chunks in your world. It will then assign them a random lootset from the ones you have created.

Alternatively, when managing MyZ chests, you may click on a chest to assign it a specific lootset. Each click cycles through your existing lootsets. The final option is to use the "Random" lootset, which selects a random one of your existing lootsets each time the chest respawns.