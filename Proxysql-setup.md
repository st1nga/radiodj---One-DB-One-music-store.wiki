## Introduction

Add my config and explain what and why it is like this.

If you get here you have installed proxysql and know what it is all about, if not get it installed and have a quick read about what it does.

We are going to use it to intercept all the sql that RDJ is executing and change the sql to fit our needs.

## Background
To make my life easier, I create an alias to connect to proxysql:

    alias admin_proxysql='export MYSQL_HISTFILE=~/.admin_proxysql.history;mysql -u ?username? -p ?password? -h 127.0.0.1 -P6032 --prompt='\''legato:Admin> '\'';unset MYSQL_HISTFILE'

This connects to proxysql using the mysql client, we are running procysql on the localhost on port 6032, I save the history file in a separate file to mysql to make easier to distinguish between the two.  
You can noe use `admin_proxysql` to manage `proxysql`

## Create users
You need to create a user for each instance of RDJ, in a previous step we created a user in the databaase for each instance of RDJ that runs, you need to create the user here as well.

Fo each user that you have previously created in the database do the same here:

    INSERT INTO mysql_users(username,password) VALUES ('?username?','?password?');

Now save this to disk with:

    SAVE MYSQL USERS TO DISK;

To make `proxysql` use the change you have made:

    LOAD MYSQL USERS TO RUNTIME;

We now need to tell proxysql where that actual mysql/mariadb server is, this is done with:

    insert into mysql_servers (hostname) VALUES ('?ip address?');

?ip address? is the ip address of the host that is running mysql

match_digest  
re_modifiers  
replace_pattern  
cache_ttl  
error_msg  
log  
apply  

select rule_id, active, match_pattern, match_digest, re_modifiers, replace_pattern, cache_ttl, error_msg, error_msg, log, apply from mysql_query_rules\G

    /*Create a logging rule to log every sql that passes through here, active=0 means it is disabled*/
    insert into mysql_query_rules (rule_id, active, match_pattern, match_digest, re_modifiers, log) values (1, 0, '.*', '.', 1);
    /*Create a logging rule to log update queries, active =1 means is is active*/
    insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, log) values (2, 1, 'update', 'CASELESS', 1);
    /*Change the dreadful count row query into a select from a table that holds the row count, updated via cron*/
    insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (10, 1, '^TRUNCATE `queuelist`', 'CASELESS', 'delete from queuelist where user=user()';
    /*Add current user on insert*/
    insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (20, 1, 'LEFT JOIN `queuelist` ON', 'CASELESS', 'LEFT JOIN `queuelist` ON user = user() and');
    /*Add user when we insert to the querylist table ???I believe??? working from memory*/
     insert into mysql_query_rules (rule_id, active, match_pattern, re_modifiers, replace_pattern) values (30, 1, 'SET `songID`', 'CASELESS,GLOBAL', 'set user=user(), `songid`'

NOT COMPLETE MORE TO COME