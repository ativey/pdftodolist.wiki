





## Set up users and database

work@main:~/Downloads$ sudo mysql --password

mysql> create database pdftodolist;
Query OK, 1 row affected (0.04 sec)

mysql> create user 'work'@'localhost' identified by 'workdbms8';
Query OK, 0 rows affected (0.02 sec)

mysql> grant all on pdftodolist.* to 'work'@'localhost';
Query OK, 0 rows affected (0.02 sec)
