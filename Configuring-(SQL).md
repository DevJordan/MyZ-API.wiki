<p align="center">
<img src="http://s10.postimg.org/dyzkpsgvd/My_Z_Header_png_m1.png" />
</p>

***

The SQL.yml file is where you can enter your MySQL database information to connect MyZ statistic tracking to an online database.

### sql.*
* This information is all provided to you by your MySQL host.

### behaviour
* MySQL can take on one of two types:

1. Userdata->MySQL

At startup, MyZ will push all data that exists in flatfile to MySQL. This is a good choice if you're using MyZ in a single server environment.

2. MySQL->Userdata

At startup, MyZ will pull all values down from MySQL to flatfile. Since MyZ reads information at game time out of flatfile, this can be a good choice for multi-server MyZ environments.