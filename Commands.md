<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

All commands in MyZ are totally configurable. For the sake of this guide, I will provide the default arguments as well as their behaviour.

***

## /MyZ
* Permission: none
* Pre-conditions: If executor is a player, they must be in a MyZ world
* Description: Lists all available MyZ commands (ie. commands the executor has permission to use) and meets pre-conditions.

## /MyZ manage spawns
* Permission: MyZ.manager.spawns
* Pre-conditions: Executor is a player
* Description: Sets the executor to a manager of spawnpoints. Managers are described below.

## /MyZ reload config
* Permission: MyZ.manager.config
* Pre-conditions: None
* Description: Reloads each MyZ configuration file.

## /MyZ spawn (#)
* Permission: MyZ.play
* Pre-conditions: Executor is a player that has not yet spawned
* Description: Spawns the player into MyZ. If provided, the number argument (ie. "/MyZ spawn 3") will attempt to spawn the player at the given spawnpoint number. This command may fail if there are hostile players in close proximity to the spawnpoint and safespawn is enabled.

## /MyZ manage engineer
* Permission: MyZ.manager.engineer
* Pre-conditions: Executor is a player and enhanced_anvils are enabled
* Description: Sets the executor to a manager of engineer (enhanced anvils) recipes. Managers are described below.

## /MyZ reload userdata
* Permission: MyZ.manager.config
* Pre-conditions: None
* Description: Reloads all userdata files.

## /MyZ transcribe
* Permission: MyZ.manager.config
* Pre-conditions: None
* Description: Mainly for translators, this will create a "transcriptions" folder in your MyZ plugin folder and writes all locales into MyZ-readable format.

## /MyZ manage chests
* Permission: MyZ.manager.chests
* Pre-conditions: Executor is a player
* Description: Sets the executor to a manager of chests. Managers are described below.

## /MyZ manage chat prefix
* Permission: MyZ.manager.chat
* Pre-conditions: Executor is a player
* Description: Sets the executor to a manager of chests. Managers are described below.

## /MyZ manage spawn kit
* Permission: MyZ.manager.spawn_kits
* Pre-conditions: Executor is a player
* Description: Sets the executor to a manager of spawn kits. Managers are described below.

## /MyZ respawn chests
* Permission: MyZ.manager.chests
* Pre-conditions: MyZ chests are enabled
* Description: Respawns all MyZ chests forcibly

## /MyZ temperature
* Permission: MyZ.play
* Pre-conditions: Executor is a player and playing MyZ with temperature enabled on the server
* Description: Outputs the temperature of the player in the action bar

## /MyZ version
* Permission: OP
* Pre-conditions: None
* Description: Outputs the installed version of MyZ

## /MyZ item get <item>
* Permission: MyZ.manager.chests
* Pre-conditions: Executor is a player
* Description: Gives the player the specific MyZ item requested as an argument. Use <tab> to see all available items.

## /MyZ item apply <state>
* Permission: MyZ.manager.chests
* Pre-conditions: Executor is a player and holding an item
* Description: Attempts to apply an equipment state to the item in the player's hand. Use <tab> to find all states. Will fail if state is not compatible with the item.

TODO