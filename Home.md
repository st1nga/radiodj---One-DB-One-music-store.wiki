Welcome to the radiodj - One DB, One music store wiki!

I am going to attempt to document how to allow more than one copy of radiodj to use one DB and one music storage area.

There are several things that are need to get this to work.
The biggest issue is to stop radiodj from updating the database when radiodj is not actually active.

## Background
* Running Debian on Proliant G7 servers
* Mariadb for the database on a linux server.
* The music/tracks are stored on a linux server running samba.
* Proxysql to alter the sql that Radiodj sends to the database.
* I have also altered some of the tables in the base Radiodj store and added a few tables.

This is also on 1.8.2 version of radiodj as we don't like the latest versions

I have broken the changes down into smaller sections some can be done standalone some rely on other changes being made.

[Database alterations](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Database-alterations)

[Proxysql install](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Proxysql-install)

[Proxysql setup](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Proxysql-setup)

[Radiodj changes](https://github.com/st1nga/radiodj---One-DB-One-music-store/wiki/Radiodj-changes)
