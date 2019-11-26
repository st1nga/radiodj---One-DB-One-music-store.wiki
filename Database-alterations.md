## Create New Users
To allow to track the which RDJ is active I create a unique user for each instance of RDJ. The function user() gives the currently logon user and so we can determine which instance of RadioDJ is executing the SQL.

So create your users using:

    create user ?username? identified by '?password?';

Grant access to the database for each of you new users:

    grant all on ?db?.* to '?username?'@'?hostname?';

## history

* Add column `user`. `alter table history add column user varchar(255) default null;`
* Add column `songID`. `alter table history add column songID int(11) default null;`

The `user` column is to keep track of which instance of RDJ played the track.  
The column `songID` is added so you can link back to the `song` table.

    legato Fri Aug  9 07:22:45 2019 [radiodj]: show create table history\G
    *************************** 1. row ***************************
           Table: history
    Create Table: CREATE TABLE `history` (
      `ID` int(11) NOT NULL AUTO_INCREMENT,
      `date_played` datetime DEFAULT '2002-01-01 00:00:01',
      `song_type` tinyint(2) NOT NULL,
      `id_subcat` int(11) NOT NULL,
      `id_genre` int(11) NOT NULL,
      `duration` double(11,5) NOT NULL,
      `artist` varchar(255) NOT NULL,
      `original_artist` varchar(255) NOT NULL,
      `title` varchar(255) NOT NULL,
      `album` varchar(255) NOT NULL,
      `composer` varchar(255) NOT NULL,
      `year` varchar(4) NOT NULL DEFAULT '1900',
      `track_no` smallint(6) NOT NULL DEFAULT '0',
      `disc_no` smallint(6) NOT NULL DEFAULT '0',
      `publisher` varchar(255) NOT NULL,
      `copyright` varchar(255) NOT NULL,
      `isrc` varchar(255) NOT NULL,
      `listeners` mediumint(9) DEFAULT NULL,
      `user` varchar(255) DEFAULT NULL,
      `songID` int(11) DEFAULT NULL,
      PRIMARY KEY (`ID`),
      KEY `artist` (`artist`),
      KEY `title` (`title`),
      KEY `date_played` (`date_played`)
    ) ENGINE=MyISAM AUTO_INCREMENT=645479 DEFAULT CHARSET=utf8
    1 row in set (0.00 sec)
## queuelist

This table keeps track of what RDJ is playing in the rotation, it does not keep track of the order :-(.  
Since we now have 2 or more RDJs on one database we need to keep track of each instance.  

### Changes

* Added column `user`. `alter table queuelist add column user varchar(255);`
* Made column `user` an index. `alter table queuelist add index (user);`
* Change the table type to `memory` for speed. `alter table queuelist engine=memory;`

Changing the table memory will increase its speed RDJ only ever adds rows and deletes all the rows, the data will be lost in the event of a DB crash but since everything will be dead it does not matter,  it is not a large table and will fit in memory quite easily.


    legato Fri Aug  9 07:04:31 2019 [radiodj]: show create table queuelist\G
    *************************** 1. row ***************************
           Table: queuelist
    Create Table: CREATE TABLE `queuelist` (
      `ID` int(11) NOT NULL AUTO_INCREMENT,
      `songID` int(11) NOT NULL DEFAULT '0',
      `artist` varchar(250) NOT NULL,
      `swID` int(11) NOT NULL DEFAULT '-1',
      `swPlay` double(11,5) NOT NULL DEFAULT '0.00000',
      `vtID` int(11) NOT NULL DEFAULT '-1',
      `vtPlay` double(11,5) NOT NULL DEFAULT '0.00000',
      `user` varchar(255) DEFAULT NULL,
      PRIMARY KEY (`ID`),
      KEY `k_user` (`user`)
    ) ENGINE=MEMORY AUTO_INCREMENT=22531547 DEFAULT CHARSET=utf8 COMMENT='12'
    1 row in set (0.00 sec)

## active_studio

This table tracks which studio is active.  
This is required to keep track of the RDJ that is really active, so that RDJ does not update the database if it not actually on the air.  
There is another project I have that uses a kramer switcher to switch the audio source.

    legato Fri Aug  9 06:19:26 2019 [radiodj]: show create table active_studio\G  
    *************************** 1. row ***************************`
        Table: active_studio
     Create Table: CREATE TABLE `active_studio` (
       `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
       `ts` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
       `studio` varchar(10) NOT NULL,
       `source` varchar(50) DEFAULT NULL,
       PRIMARY KEY (`id`)
     ) ENGINE=InnoDB AUTO_INCREMENT=694 DEFAULT CHARSET=utf8mb4
     1 row in set (0.01 sec)

## song_row_count
This table is just to make things go faster, full table scanning is not a good idea and if you move away from MYISAM to InnoDB, which you should do really, then to get the number of rows in a table it needs to read every row in the table.  
If you don't move to InnoDB then you don't get row locking and any update will lock the whole table.  
If none of this makes any sense then just trust me that InnoDB is better :-).

This table is used to tell RDJ the number of rows in the database and does not need to be calculated everythime you do something, it is plain wasteful, We run a cronjob once a day to count the number of rows and update this table.

    legato Fri Aug  9 06:57:09 2019 [radiodj]: show create table song_row_count\G
    *************************** 1. row ***************************
           Table: song_row_count
    Create Table: CREATE TABLE `song_row_count` (
      `rows` int(11) DEFAULT NULL
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
    1 row in set (0.00 sec)

## Stored procedure `UpdateTracks`

I have been hacking on this for awhile, so you may need to do research. I have removed all the stuff that we don't need to speed it up and make it simpler.  
The big change is to get the user that is executing the SQL and the latest row from the table `active_studio`, then we can tell if the instance that is executing the SQL is actually on the air.  
Alter the `history` table insert to add `user` and `songID`.  
Removed the delete from the `history` table, better to do that once a night from `cron`, we don't bother.

[UpdateTracks.sql](https://github.com/st1nga/radiodj---One-DB-One-music-store/blob/master/UpdateTracks.sql)
 
    DELIMITER ;;
    CREATE or replace DEFINER=`radiodj`@`%` PROCEDURE `UpdateTracks`(IN trackID INT, IN tType INT, IN curListeners INT, IN 
    historyDays INT, IN pWeight DOUBLE)
    BEGIN
    
    /*Get the Artist name (why is this not an ID?)*/
    SET @tArtist = (SELECT artist FROM songs WHERE ID=trackID);
    
    /*Get the currently active studio*/
    set @active_studio = (select studio from active_studio order by id desc limit 1);
    set @current_user = (select left(user(), 3));
    
    /*Only update if this is called by the active studio*/
    if @active_studio = @current_user
    then
      UPDATE `songs` SET `count_played`=`count_played`+1, `date_played`=NOW() WHERE `ID`=trackID;
    
      IF tType = 0 OR tType = 9 THEN
        UpDaTe `songs` SET `artist_played`=NOW() WHERE `artist`=@tArtist; /*Update artist_played*/
      END IF;
    end if;
    
    IF tType = 9 THEN
        UPDATE `requests` SET `played`=1 WHERE `songID`=trackID;
    END IF;
    IF pWeight>0 THEN
        UPDATE `songs` SET `weight`=`weight`-pWeight WHERE `ID`=trackID AND (`weight`-pWeight)>=0;
    END IF;
    
    IF historyDays > 0 THEN
        INSERT INTO `history`(date_played, song_type, id_subcat, id_genre, duration, artist, original_artist, title, album, 
    composer, `year`, track_no, disc_no, publisher, copyright, isrc, listeners, user, songid)
        SELECT NOW(), song_type, id_subcat, id_genre, duration, artist, original_artist, title, album, composer, `year`, 
    track_no, disc_no, publisher, copyright, isrc, curListeners, user(), trackID FROM `songs` WHERE ID=trackID;
    END IF;
    END ;;
    DELIMITER ;

# Tables not actually required to be altered/added as part of this project but are useful for other things.

## songs_extra
This table is used as part of the Number 1s at one, at CoastFM we play number ones from across the ages at 1pm.


    legato Fri Aug  9 06:19:32 2019 [radiodj]: show create table songs_extra\G
    *************************** 1. row ***************************
           Table: songs_extra
    Create Table: CREATE TABLE `songs_extra` (
      `song_id` int(11) NOT NULL,
      `year_made_number_1` smallint(6) DEFAULT NULL,
      PRIMARY KEY (`song_id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
    1 row in set (0.00 sec)

## song_type
Because I grew tired of looking this up...

    legato Fri Aug  9 06:52:27 2019 [radiodj]: show create table song_type\G
    *************************** 1. row ***************************
           Table: song_type
    Create Table: CREATE TABLE `song_type` (
      `id` int(11) NOT NULL,
      `name` varchar(255) NOT NULL,
      PRIMARY KEY (`id`)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4
    1 row in set (0.00 sec)

and here is the data to insert:

    INSERT INTO `song_type` VALUES (0,'Music'),(1,'Jingle'),(2,'Sweeper'),(3,'Voiceover'),(4,'Commercial'),(5,'InternetStream'),(6,'Other'),(7,'VDF'),(8,'Podcast'),(9,'Request'),(10,'News'),(11,'PlaylistEvent'),(12,'FileByDate'),(13,'NewestFromFolder'),(14,'Teaser');