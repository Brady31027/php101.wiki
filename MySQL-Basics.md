# Create a Database
* 先檢查是否已安裝 MySQL
```text
$ mysql --version
mysql  Ver 15.1 Distrib 10.4.11-MariaDB, for osx10.10 (x86_64) using  EditLine wrapper

$ which mysql
/Applications/XAMPP/bin/mysql
```
* 用 root user 登入 database，預設沒有密碼
```text
$ mysql -u root
Welcome to the MariaDB monitor.  Commands end with ; or \g.
Your MariaDB connection id is 9
Server version: 10.4.11-MariaDB Source distribution

Copyright (c) 2000, 2018, Oracle, MariaDB Corporation Ab and others.

Type 'help;' or '\h' for help. Type '\c' to clear the current input statement.

MariaDB [(none)]> 
```
* 日後 root user 設定密碼時，可以用 mysql -u root -p <your_pw> 來輸入密碼
* 創建 database 常用 commands
  * SHOW DATABASES;
  ```text
    MariaDB [(none)]> SHOW DATABASES;
    +--------------------+
    | Database           |
    +--------------------+
    | information_schema |
    | mysql              |
    | performance_schema |
    | phpmyadmin         |
    | test               |
    +--------------------+
    5 rows in set (0.015 sec)
  ```
  * CREATE DATABASE db_name;
    * create 完可以用 SHOW DATABASE; 來查詢 db 是否被順利開出
  ```text
   MariaDB [(none)]> CREATE DATABASE project_ponte;
   Query OK, 1 row affected (0.003 sec)
  ```
  * USE db_name;
  ```text
   MariaDB [(none)]> USE project_ponte;
   Database changed
  ```
  * DROP DATABASE db_name;
    * drop 後可以用 SHOW DATABASE; 來查看 db 是否順利被刪除
  ```text
   MariaDB [project_ponte]> DROP DATABASE project_ponte;
   Query OK, 0 rows affected, 2 warnings (0.022 sec)
  ```
  * GRANT ALL PRIVILEGES ON db_name.* TO 'username'@'localhost' IDENTIFIED BY 'password';
  ```text
   MariaDB [(none)]> GRANT ALL PRIVILEGES ON project_ponte.* TO 'webuser'@'localhost' IDENTIFIED BY 'test';
   Query OK, 0 rows affected (0.007 sec)
  ```
  * SHOW GRANTS FOR 'username'@'localhost';
  ```text
   MariaDB [project_ponte]> SHOW GRANTS FOR 'webuser'@'localhost';
   +-------------------------------------------------------------+
   | Grants for webuser@localhost                                                                                                                                                                                                                     
   +-------------------------------------------------------------+
   | GRANT USAGE ON *.* TO 'webuser'@'localhost' IDENTIFIED BY PASSWORD '*94BDCEBE19083CE2A1F959FD02F964C7AF4CFC29'                                                                                                                                   
   |
   | GRANT SELECT, INSERT, UPDATE, DELETE, CREATE, DROP, REFERENCES, INDEX, ALTER, CREATE TEMPORARY TABLES, LOCK TABLES, EXECUTE, CREATE VIEW, SHOW VIEW, CREATE ROUTINE, ALTER ROUTINE, EVENT, TRIGGER ON `project_ponte`.* TO 'webuser'@'localhost' |
   +-------------------------------------------------------------+
   2 rows in set (0.000 sec)
  ```

# Create a Database Table
# CRUD in MySQL
# Populate a MySQL table
# Relational Database Tables
