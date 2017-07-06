<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

The config.yml file is where you'll find some of the backend features of MyZ that don't really effect gameplay.

### last_version
* Do not touch this.

### language
* You can choose your language (en_CA by default).

### worlds
* List of worlds MyZ will be enabled on (world by default).

### operation_tick
* This option is a little confusing but basically increasing this may increase performance as tasks will run less frequently BUT you should decrease other MyZ timings or it will mess up a lot of things - by default there are 20 ticks per second but setting operation_tick to 5 will mean MyZ only runs 4 tasks per second (1 by default).

### save_delay
* The time it takes to save player data to file or SQL - during this time the data is loaded into memory so if the server goes down before this happens the data will be lost. (36000 by default).

### dedicated-mode
* This mode will auto spawn players in the MyZ gameplay meaning they do not have to do /myz spawn (false by default).

### transmit_period
* How often in seconds to send data to SQL if enabled (60 by default).

### notify_on_save
* This will notify you when MyZ saves data (true by default).

### first_run
* Ignore this option - It is how MyZ magic happens (false by default).

### clear_mobs_on_reload
* Setting this to try will clear all mobs either when configs are reloaded or when the server starts up (false by default).

### use_metadata
* This options makes MyZ save all data to player metadata which is meant as a way to make MyZ server where data temporary - Nothing is saved to file or SQL, only loaded into memory (false by default).

### use_alternate_locales
* Setting this to try will auto detect what locale your client is using (true by default).

### debug
* This option helps TeeePeee solve any problems you have - Turning this off will increase performance VERY slightly but it is recommended to keep it on as the performance gain isn't even worth considering (true by default).