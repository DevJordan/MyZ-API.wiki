<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

Achievements are a powerful thing in MyZ. They allow you to create special thresholds which, after a player crosses, reward a player in any way you deem appropriate.

However, they also require use of the [MyZ API](https://github.com/JordanSicherman/MyZ-API/wiki/Using-the-API). If you do not use this, achievements will be a simple alert message with no reward.

***

## Creating an Achievement

Open up the achievements.yml file and you'll see some built in. These can be used as templates for your own custom achievements.

>     friends:

>       name: Making Friends

>       description: make a friend

>       requirements:

>         kills:

>           zombie: 0

>           pigman: 0

>           player: 0

>           giant: 0

>         heals:

>           self:

>             bleeding: 0

>             infection: 0

>           other: 0

>         drinks: 0

>         revive:

>           other: 0

>           self: 0

>         deaths: 0

>         deathstate:

>           zombie: 0

>           ghost: 0

>         friends: 1

>         z_points: 0

>         immunity: 0

>         toughness: 0

>         rank: 0

>         wolf:

>           level: 0

>         horse:

>           level: 0

Consider this entry one "block", or one achievement. In order to create a new achievement, this exact structure must be copy-pasted below. Ensure the spacing lines up properly, and then modify each entry to suit your needs.

It is essential that the topmost entry is unique to the achievement. In this example, the identifier is "friends". No other achievement may have this identifier.