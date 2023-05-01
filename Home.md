Welcome to the RadiodDJ - One DB, One music store wiki!

I am going to attempt to document how to allow more than one copy of RadioDJ to use one DB and one music storage area.

Please drop me a line if things don't work out. I am doing most of this from memory and I may have left a bit of two out, but I believe this should get everything up and running.  
If you have problems you can revert back to your old method.

There are several ways to get the database from your local windows PC to Linux so I have not documented this.

The biggest issue is to stop RadioDJ from updating the database when RadioDJ is not actually active.

## Issues that this tries to resolve.
There is an option in RadioDJ so that only one copy is active (I.E. playing live) and the other(s) are doing some sort of maintenance work.

You can run RadioDJ without any of this but two copies of RadioDJ pointing to one database cause the following undesirable issues.

* You have more than 1 studio, at CoastFM we have two studios, one sustaining service, one OB unit and 7 remote studios (due to covid) and a test unit in another country.
* If all of this points to one DB then the DB is updated by all copies of RadioDJ, not ideal.
* Really only one copy of RadioDJ is live on air and that is what we want to track.
* Take the issue of when a track is played, with only one copy of RadioDJ updating the DB all is good, add more to the mix and you 'burn' through your tracks quicker, even though you have not actually played them live.
* If you pay per track played (some people have this I believe) then how do you identify which studio was actually on air and so incurs a charge.

I also have https://github.com/st1nga/kramer_control which switches studios and logs to a database so we know which copy of RadioDJ is actually live.
 
## Background
* Running Debian on HP Proliant G7 servers
* Mariadb for the database on a Linux server.
* The music/tracks are stored on a Linux server running samba.
* Proxysql to alter the sql that RadioDJ sends to the database.
* I have also altered some of the tables in the base RadioDJ store and added a few tables.

This is also on 1.8.2 version of RadioDJ as we don't like the latest versions

I have broken the changes down into smaller sections some can be done stand-alone some rely on other changes being made.

[Database alterations](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Database-alterations)

Proxysql install  
Not going to explain this, just get it installed, plenty of help else where on the net for this.

[Proxysql setup](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Proxysql-setup)

[Radiodj changes](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Radiodj-changes)

Whilst you don't need to run on such large servers I found that the tower we were running on did not have enough grunt to work, it was a hand me down and did not have enough memory. I found that the HP Proliant G7 servers whilst getting a little bit old did come with a lot of memory, disk and 4 NIC's that can be channel bonded together giving greater throughput, also being able to set the track store to raid10 gave us redundancy in case of failure.

The database is on one G7 server with sas 10k disks, this also runs zoneminder and a few other odd bits, redis for openob, openob and does silence detection using silentjack.

The second G7 has bigger slower SATA disks for tracks and document store, also stores backups of database and tracks.

![IMG_20190529_134411](https://user-images.githubusercontent.com/13226598/62675922-9b8a0180-b9db-11e9-8835-13e1b9e34bf6.jpg)