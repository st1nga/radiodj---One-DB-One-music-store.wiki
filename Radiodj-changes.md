There is not much that needs to be done here.

The only change is that you need to point RadioDJ to the proxysql port which I have configured to 6033 and I believe is the default port that proxysql listens to.

You can use the database setup program the change the port that RadioDJ uses.  
Since RadioDJ is Windows and all of this (in my case) is Linux you will be adding <servername>:6033 in the RadioDJ setup program.

You can use the test connection function make sure RadioDJ can successfully connect to the database.

That should be it...