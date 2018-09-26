# Installing MYSQL

Grab set up package from https://dev.mysql.com/downloads/repo/apt/

```Bash
work@main:~/Downloads$ sudo dpkg -i mysql-apt-config_0.8.10-1_all.deb
work@main:~/Downloads$ sudo apt-get update
work@main:~/Downloads$ sudo apt-get install mysql-server
```
```Bash
work@main:~/Downloads$ sudo service mysql status
work@main:~/Downloads$ sudo service mysql stop
work@main:~/Downloads$ sudo service mysql start
```


## Set up users and database
```bash
work@main:~/Downloads$ sudo mysql --password
```
```SQL
mysql> create database pdftodolist;
Query OK, 1 row affected (0.04 sec)

mysql> create user 'work'@'localhost' identified by 'workdbms8';
Query OK, 0 rows affected (0.02 sec)

mysql> grant all on pdftodolist.* to 'work'@'localhost';
Query OK, 0 rows affected (0.02 sec)
```