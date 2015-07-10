<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

There's a lot to configure in MyZ and it takes quite awhile to get it all done. Before you get on with setting up each configuration file, check out the [commands](https://github.com/JordanSicherman/MyZ-API/wiki/Commands) as many of them are built to deal with the harder to configure options.

Otherwise, each configuration file is categorized by the contents it holds. Each is rather self explanatory, but here they are:
* [achievements.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Configuring-(achievements)): This file can be manually added to add MyZ achievements (advised use through the [developer API](https://github.com/JordanSicherman/MyZ-API/wiki/Using-the-API))
* [addons.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Configuring-(addons)): Here, you can enable or disable specific features of MyZ.
* [blocks.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Configuring-(Blocks)): The blocks.yml file is managed via. command and in-world events to track any changed blocks (for block protection).
* [chests.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(Chests)): This file is managed via. command. It holds all your lootsets and chest locations. Only modify this by hand if you know what you're doing.
* [effects.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(Effects)): This file controls every potion effect that MyZ gives to players, whether it be on spawn, infection or bleeding damage.
* [engineering.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(Engineering)): This file is also managed via. command. It's what holds all the engineering recipes.
* [mob_settings.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Configuring-(mob_settings)): Here you can configure each MyZ mob to your heart's content.
* [ranks.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(Ranks)): This is managed via. command, housing the different elements of each rank in MyZ.
* [settings.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Configuring-(settings)): This is the largest configuration file, holding the majority of the MyZ settings.
* [spawn_regions.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(Spawn-Regions)): This is also managed via. command and is the central storage location of mob spawn flag regions.
* [spawns.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(Spawns)): This file is managed via. command and holds all the spawns in the worlds.
* [SQL.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Configuring-(SQL)): A nice simple config file where you can setup MySQL connectivity.
* [store.yml](https://github.com/JordanSicherman/MyZ-API/wiki/Setting-Up-(MyZ-Store)): Accessed via. command to create MyZ stores.

There are also a few more places where MyZ stores data such as:
* locales: This folder holds one locale file per language selectable in Minecraft. Players will automatically be sent messages from the locale specific to their client's language setting.
* schematics: Currently unused, this is a planned addition to MyZ for air drops.
* userdata: In MyZ, every user has a significant amount of data tracked. Each user has their own folder, denoted by the Minecraft unique identifier. Inside their folder, you will find data for the achievements they've earned, their specific spawn kit, stats, skills, player state, and any tracked data from their current life.

All of those are managed via. command though (with the exception of locales, of which there exists a built-in English, Chinese, German, French, Spanish and Pirate file (anyone willing to translate is very welcome to, in return for a free copy of MyZ Premium)).

***

# Lingo
When it comes to configuring, you'll have to know the lingo that I'm using. There are only a few, so stay with me.
1. String: This is any word or phrase, such as "MyZ" or "I love zombies".

2. Integer: This is a number, positive or negative, that does not contain a decimal point (ie. 42, or -69)

3. Double: This is similar to an integer, but may contain a decimal point (like 42.24, or -69.96)

4. List: This is, well, exactly what it sounds like. To add entries to a list, it must be in a very specific format. See the example below.

> example_list:

> \- Apple

> \- Tomato

> \- Potato

As you can see, each element in a list must begin with a "dash space" ("- ").

5. Boolean: Boolean values can take on one of two values; true or false. It's just a yes or no option.

***

Now that you know the lingo, go forth using the links above to get MyZ set up.