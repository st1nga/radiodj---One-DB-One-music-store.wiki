## active_studio

This table tracks which studio is active.
We need this so that RDJ does not update the database if it not actually on the air.

> legato Fri Aug  9 06:19:26 2019 [radiodj]: show create table active_studio\G
> *************************** 1. row ***************************
>        Table: active_studio
> Create Table: CREATE TABLE `active_studio` (
>   `id` int(11) unsigned NOT NULL AUTO_INCREMENT,
>   `ts` timestamp NOT NULL DEFAULT CURRENT_TIMESTAMP,
>   `studio` varchar(10) NOT NULL,
>   `source` varchar(50) DEFAULT NULL,
>   PRIMARY KEY (`id`)
> ) ENGINE=InnoDB AUTO_INCREMENT=694 DEFAULT CHARSET=utf8mb4
> 1 row in set (0.01 sec)