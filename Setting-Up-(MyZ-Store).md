<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

The MyZ Store is place where players can use their Z Points to buy a variety of different perks in-game. Z Points are earned while playing MyZ.

***

## Store Lingo

The best way to get a hang of the lingo I'll be using in this wiki page is to open the default MyZ Store by logging into MyZ and executing:

> /MyZ shop

If you do so, you'll be presented with four items.

The screen you're currently looking at is known as the **main GUI**. It is the front page of the store.

Each item you're looking at is known as a **sub GUI**. What this means is that they are pages (not actual items that they can purchase). Clicking a sub GUI will open a new page of the store. Go ahead and click on any of the sub GUIs.

Depending on what you clicked, you'll now be looking at a new page. Click through the sub GUIs on the page you selected until you find an item that isn't a sub GUI. You'll know because it will have a price listed on it. This is an **item**. It has a cost associated with it, and clicking it will purchase it.

***

## Setting up Shop

Now that you know what the store looks like, you can set it up to your liking. The main command for creating store items is:

> /MyZ store <gui/item> [parent] <name> [command] [cost]

The first thing to note is that when you create either a sub GUI, or an item, you must have an item in your hand. This is the display item that shows in the store. It is purely for looks and will not be given to the player.

Let's go into more detail with the command.

### Creating a sub GUI

Creating a sub GUI requires you to use the main store command like so:

> /MyZ store gui [parent] <name>

To get a hang of this, we'll use two examples.

> /MyZ store gui &5Example~GUI

What we have done here is created a new sub GUI with the name "&5Example GUI" on the **main GUI**. There are two important things to note here:

1. Tildes are replaced with spaces. ("~"  become " ").

2. If unspecified, the sub GUI will land on the **main GUI**.

Here's a second example.

> /MyZ store gui &5Example~GUI Zombies~Rock

You'll notice that we've now specified a parent. Instead of having our new sub GUI land on the main GUI, it will be located in the sub GUI we created in the previous example, "&5Example GUI".

1. The parent is the sub GUI in which this new component will live.

### Creating an Item

Item creation is much like sub GUI creation. Here's the main command.

> /MyZ store item [parent] <name> <command> <cost>

And here are two more examples.

> /MyZ store item Zombies~Rock Dirty give~$player~minecraft:dirt 5

This looks complex, but I promise you once you get the hang of it, it's really simple.

1. We have specified the parent of this item as the sub GUI "Zombies Rock".

2. We named the item "Dirty".

3. We have specified the "command" as "give $player minecraft:dirt". Note that the argument, $player, is automatically replaced with the name of the player that purchased the item.

4. We have specified the cost of the item as 5 Z Points.

Note that instead of simply purchasing the item in the store, MyZ instead executes a set command (from the console). This means that you can use any command from any plugin in order to reward the player.

Let's go onto our second example:

> /MyZ store item Multiplex time~set~day;toggledownfall 10

This demonstrates a new concept, setting multiple commands.

1. We create an item with the name of "Multiplex" in the main GUI.

2. We assign it with two commands: "time set day" and "toggledownfall". Note here that you can specify multiple commands by separating them with semicolons.

3. We set the price to 10 Z Points.