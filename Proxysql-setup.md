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