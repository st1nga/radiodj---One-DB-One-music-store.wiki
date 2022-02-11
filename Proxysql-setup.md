## Introduction

Add my config and explain what and why it is like this.

I have configure proxysql to listen on port 6033 with the admin (mysql client) port on 6032, so to use the mysql client to connect you need to use port 6032 and RadioDJ needs to connect to port 6033.

If you get here you have installed proxysql and know what it is all about, if not get it installed and have a quick read about what it does.

We are going to use it to intercept all the sql that RDJ is executing and change the sql to fit our needs.

## Background
To make my life easier, I create an alias to connect to proxysql:

    alias admin_proxysql='export MYSQL_HISTFILE=~/.admin_proxysql.history;mysql -u ?username? -p ?password? -h 127.0.0.1 -P6032 --prompt='\''legato:Admin> '\'';unset MYSQL_HISTFILE'

This connects to proxysql using the mysql client, we are running proxysql on the localhost on port 6032, I save the history file in a separate file to mysql to make easier to distinguish between the two.  
You can now use `admin_proxysql` to manage `proxysql`

## Create users
You need to create a user for each instance of RDJ, in a previous step we created a user in the database for each instance of RDJ that runs, you need to create the user here as well.

Fo each user that you have previously created in the database do the same here:

    INSERT INTO mysql_users(username,password) VALUES ('?username?','?password?');

Now save this to disk with:

    SAVE MYSQL USERS TO DISK;

To make `proxysql` use the change you have made:

    LOAD MYSQL USERS TO RUNTIME;

We now need to tell proxysql where that actual mysql/mariadb server is, this is done with:

    insert into mysql_servers (hostname) VALUES ('?ip address?');

?ip address? is the ip address of the host that is running mysql

Now save this to disk with:

    SAVE MYSQL SERVERS TO DISK;

To make `proxysql` use the change you have made:

    LOAD MYSQL SERVERS TO RUNTIME;

select rule_id, active, match_pattern, match_digest, re_modifiers, replace_pattern, cache_ttl, error_msg, error_msg, log, apply from mysql_query_rules\G

Here are the rules that you can insert

```
/*01 Create a logging rule to log every sql that passes through here, active=0 means it is disabled*/
delete from mysql_query_rules where rule_id = 1;
insert into mysql_query_rules (rule_id, active, match_pattern, match_digest, re_modifiers, log) values (1, 0, '.*', '.', 1);

/*02 Create a logging rule to log update queries, active =1 means is is active*/
delete from mysql_query_rules where rule_id = 2;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, log) values (2, 1, 'update', 'CASELESS', 1);

/*10  Can't truncate anymore so make it a delete*/
delete from mysql_query_rules where rule_id = 10;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (10, 1, "^TRUNCATE `queuelist`", 'CASELESS', "delete from queuelist where user = left(user(), instr(user(), '@') - 1)");

/*20 Add current user on insert*/
delete from mysql_query_rules where rule_id = 20;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (20, 1, "LEFT JOIN `queuelist` ON", 'CASELESS', "LEFT JOIN `queuelist` ON user = left(user(), instr(user(), '@') - 1) and ");

/*30 Add user when we insert to the querylist table ???I believe??? working from memory*/
delete from mysql_query_rules where rule_id = 30;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (30, 1, "SET `songID`", "CASELESS,GLOBAL", "set user = left(user(), instr(user(), '@') - 1), `songid` ");

/*40 Stop RadioDJ from disabling track that it can't find, this is more useless than useful*/
delete from mysql_query_rules where rule_id = 40;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, error_msg) values (40, 1, "^update songs set `enabled`=0 where `ID`=", "CASELESS", "Query not allowed");

/*50 as above */
delete from mysql_query_rules where rule_id = 50;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, error_msg) values (50, 1, '^UPDATE `songs` SET `enabled`='0' WHERE `ID`=", "CASELESS", "Query not allowed");

/*60 Cache the search feature, this reduces load on the DB*/
delete from mysql_query_rules where rule_id = 60*/
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, cache_ttl, apply) values (60, 1, "SELECT `ID`, `path`, `enabled`, `date_played`, `artist_played`, `start_date`, `end_date`, `cue_times`, `artist`, `title`, `album_art` FROM `songs` WHERE `enabled`='1' ORDER BY `artist` ASC LIMIT 0,[1,5]00", "CASELESS", 43200000, 1);

/*65 added active_studio and song_retired to song select*/
delete from mysql_query_rules where rule_id = 65;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (65, 1, "TIMESTAMPDIFF\(MINUTE, `tartist_played`, NOW\(\)\)>(.*) ", "CASELESS", "TIMESTAMPDIFF(MINUTE, `tartist_played`, NOW()) >= if(active_studio(), \1, 0) and song_retired(songs.id) ");

/*66 added active_studio and song_retired to song select*/
delete from mysql_query_rules where rule_id = 66;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (66, 1, "TIMESTAMPDIFF\(MINUTE, `artist_played`, NOW\(\)\)>(.*)\)", "CASELESS", "TIMESTAMPDIFF(MINUTE, `artist_played`, NOW()) > \1) and song_retired(songs.id)");

/*70 added active_studio and song_retired to song select*/
delete from mysql_query_rules where rule_id = 70;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (70, 1, "^UPDATE `songs` SET `tdate_played`=NOW\(\) WHERE", "CASELESS", "UPDATE `songs` SET `tdate_played` = NOW() WHERE active_studio() and ");

/*80 Remove the count track feature, it is either of date or huge load on the DB*/
delete from mysql_query_rules where rule_id = 80;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) insert (80, 1, "^SELECT COUNT\( ID \) FROM `songs` WHERE `enabled`='1'$", "CASELESS", "select rows from song_row_count");

/*90 Only update the track details if this RJD is really on the air*/
delete from mysql_query_rules where rule_id = 90;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (90, 1, "UPDATE `songs` SET `artist_played`=NOW\(\) WHERE `artist` LIKE '%(.*)%'", "GLOBAL", "UPDATE `songs` SET `artist_played`= NOW() WHERE active_studio() and `artist` = '\1'");

/*100 Only update the track details if this RJD is really on the air*/
delete from mysql_query_rules where rule_id = 100;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (100, 1, "UPDATE `songs` SET `tartist_played`=NOW\(\) WHERE `artist` LIKE '%(.*)%'", "GLOBAL", "UPDATE `songs` SET `tartist_played`=NOW() WHERE active_studio() and `artist` = '\1'");

/*110 Stop RadioDJ from disabling track that it can't find, this is more useless than useful*/
delete from mysql_query_rules where rule_id = 110;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, error_msg) values (110, 1, "^UPDATE `songs` SET `enabled` = 0 WHERE `ID` = ", "CASELESS", "Query not allowed");

/*120 Only update track if we are the active studio*/
delete from mysql_query_rules where rule_id = 120;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (120, 1, "^UPDATE `songs` SET `date_played`=NOW\(\) WHERE `ID`=(.*)", "CASELESS", "UPDATE `songs` SET `date_played`=NOW() WHERE active_studio() and `ID`=\1");

/*130 added retired test*/
delete from mysql_query_rules where rule_id = 130;
insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (130, 1, " ORDER BY `songs`.`date_played` ASC, RAND() LIMIT 1", "CASELESS", " and song_retired(songs.id) ORDER BY `songs`.`date_played` ASC, RAND() LIMIT 1");

/*Make rules active*/
load mysql query rules to runtime;
/*Now save rules to disk*/
save mysql query rules to disk;
```