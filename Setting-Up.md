<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

MyZ is a large plugin, and as such, it takes awhile to set up. Also note that it isn't compatible with all versions of Minecraft. It only supports 1.7.10+. First things first, stick MyZ into your plugins folder, just like you would do for any other plugin. Next, ensure you have the proper dependencies to make MyZ work.

If you're on 1.7.10, you'll need [this Libs Disguises](http://ci.md-5.net/job/LibsDisguises/361/). Otherwise, grab it from [here](https://www.dropbox.com/s/wvo12rjlanxxa7v/LibsDisguises.jar?dl=1). Regardless to your version, make sure you grab [ProtocolLib](http://ci.shadowvolt.com/job/ProtocolLib/).

Once everything is in place in your plugins folder, start your server. You should be up and running, so stop your server and head in to your /plugins/MyZ folder.

***

When you get there, you'll notice that there are a lot of files. MyZ has (at the time of writing this) 275 configurable options (not including the 163 locale strings for 54 different languages). As such, I have split them up into many different files. The only things you'll have to modify right now is the entry in config.yml, so open it up.

***

I'll go into more detail on configuring MyZ in a later wiki page, but for now, all you need to know is the first two entries:
> language: en_CA

> worlds:

> - world

If English isn't your first language, change the language option to reflect the locale code of your language. At the time of writing this, MyZ only has pre-written locale files for English, Chinese and Pirate Speak.

But to get MyZ working properly, you'll need to add any worlds you want to enable MyZ on to the list. By default, MyZ is only enabled in the world named "world". If, for example, you wanted to enable it in "MyZ" and "Zombies R Best", this is what you'd make the config read:

> worlds:

> - MyZ

> - Zombies R Best

***

Once you're finished adding your worlds to the list, MyZ is fully functional on your server. But you're running the default values. For many, these values will be acceptable. I have personally tested them and give my seal of approval, but for many other, this seal of approval means precisely nothing. Make MyZ your own by heading to the configuration files and modifying to your heart's content. Note, however, that there are some files that you should not touch unless you're manually resetting data.

These files are typically managed via. command:
* chests.yml
* engineering.yml
* ranks.yml
* spawn_regions.yml
* spawns.yml
* store.yml

That only leaves:
* achievements.yml
* addons.yml
* config.yml
* mob_settings.yml
* settings.yml
* SQL.yml

For you to modify manually.