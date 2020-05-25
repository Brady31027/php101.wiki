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
* 日後 root user 設定密碼時，另外用密碼保護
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
* Syntax
```mysql
 CREATE TABLE table_name (
   column_name1 definition,
   column_name2 definition,
   column_name3 definition,
   options
 );
```
* Example
```mysql
  CREATE TABLE subjects (
    id INT(11) NOT NULL AUTO_INCREMENT,
    menu_name VARCHAR(255),
    position INT(3),
    visible TINYINT(1),
    PRIMARY KEY (id)
  );
```
```text
 MariaDB [project_ponte]> CREATE TABLE subjects (
    ->     id INT(11) NOT NULL AUTO_INCREMENT,
    ->     menu_name VARCHAR(255),
    ->     position INT(3),
    ->     visible TINYINT(1),
    ->     PRIMARY KEY (id)
    ->   );
 Query OK, 0 rows affected (0.021 sec)
```
* SHOW TABLES;
```text
 MariaDB [project_ponte]> SHOW TABLES;
 +-------------------------+
 | Tables_in_project_ponte |
 +-------------------------+
 | subjects                |
 +-------------------------+
 1 row in set (0.000 sec)
```
* SHOW COLUMNS FROM table_name;
```text
 MariaDB [project_ponte]> SHOW COLUMNS FROM subjects;
 +-----------+--------------+------+-----+---------+----------------+
 | Field     | Type         | Null | Key | Default | Extra          |
 +-----------+--------------+------+-----+---------+----------------+
 | id        | int(11)      | NO   | PRI | NULL    | auto_increment |
 | menu_name | varchar(255) | YES  |     | NULL    |                |
 | position  | int(3)       | YES  |     | NULL    |                |
 | visible   | tinyint(1)   | YES  |     | NULL    |                |
 +-----------+--------------+------+-----+---------+----------------+
 4 rows in set (0.008 sec)
```
* DROP TABLE table_name;
```text
  MariaDB [project_ponte]> DROP TABLE subjects;
  Query OK, 0 rows affected (0.10 sec)
```
# CRUD in MySQL
* C (create)
  * id 通常不用手動設置，因為是 primary key，已經設定為 NOT NULL & AUTO_INCREMENT
  * INSERT INTO table_name (col1, col2, col3) VALUES (val1, val2, val3);
  ```mysql
   MariaDB [project_ponte]> INSERT INTO subjects (menu_name, position, visible) VALUES ('About ProjectPonte', 1, 1);
   Query OK, 1 row affected (0.006 sec)
  ```
* R (read)
  * SELECT some_data FROM table_name WHERE some_conditions ORDER BY some_order
  ```text
   MariaDB [project_ponte]> SELECT * FROM subjects;
    +----+--------------------+----------+---------+
    | id | menu_name          | position | visible |
    +----+--------------------+----------+---------+
    |  1 | About ProjectPonte |        1 |       1 |
    |  2 | ProjectPonte Staff |        2 |       1 |
    |  3 | ProjectPonte works |        3 |       1 |
    |  4 | ProjectPonte news  |        4 |       1 |
    +----+--------------------+----------+---------+
   4 rows in set (0.000 sec)
  ```
  ```text
   MariaDB [project_ponte]> SELECT * FROM subjects WHERE menu_name='ProjectPonte works';
   +----+--------------------+----------+---------+
   | id | menu_name          | position | visible |
   +----+--------------------+----------+---------+
   |  3 | ProjectPonte works |        3 |       1 |
   +----+--------------------+----------+---------+
   1 row in set (0.003 sec)
  ```
* U (update)
  * UPDATE table_name SET col1='val1', col2='val2' WHERE some_condition;
  ```text
   MariaDB [project_ponte]> UPDATE subjects SET menu_name='Pikachu', position=7 WHERE menu_name='HelloKitty';
   Query OK, 1 row affected (0.002 sec)
   Rows matched: 1  Changed: 1  Warnings: 0
  ```
* D (delete)
  * DELETE FROM table WHERE some_condition;
  ```text
   MariaDB [project_ponte]> DELETE FROM subjects WHERE menu_name='HelloKitty';
   Query OK, 1 row affected (0.002 sec)
  ```
  * Good practice -- 善用 LIMIT option 來限制刪除的筆數，避免誤刪
  ```text
   MariaDB [project_ponte]> DELETE FROM subjects WHERE menu_name='HelloKitty' LIMIT 1;
   Query OK, 1 row affected (0.002 sec)
  ```
# Relational Database Tables
* One to Many relationships
  * One subject contains many pages
  * table: pages  

  | id | menu_name | subject_name | pos | visible | content |
  |:---|:----------|:-------------|:----|:--------|:--------|
  |  1 | menu1     | subject1     | 1   |  1      | blah    |
  | 2  | menu2     | subject1     | 2   |  1      | hello   |
  | 3  | menu3     | subject2     | 1   |  0      | hi      |
  | 4  | menu4     | subject2     | 2   |  1      | aloha   |
  | 5  | menu5     | subject2     | 3   |  1      | yeah    |

  * 使用 Foreign Key 來做不同 table 的連結
    * Foreign Key always go along with the child table
    * table: subjects
    ```text
     id: 3
     menu_name: "About ProjectPonte"
     position: 1
     visible: 1
    ```
    * table: pages
    ```text
     id: 7
     subject_id: 3 // this is foreign key
     menu_name: "About Page"
     position: 12
     visible: 1
     content: "blah blah"
    ```
* 創建 foreign key 的 SOP
  * 先建立 child table，記得加上 foreign key 的欄位
  ```mysql
   CREATE TABLE pages (
    id INT(11) NOT NULL AUTO_INCREMENT,
    subject_id INT(11),
    menu_name VARCHAR(255),
    position INT(3),
    visible TINYINT(1),
    content TEXT,
    PRIMARY KEY (id)
   );
  ```
  * 為 child table 的 subject_id 加上 foreign key index
  ```mysql
   ALTER TABLE pages ADD INDEX fk_subject_id (subject_id);
  ```
  * 成功的話，從 phpMyAdmin 就可以看到 subject_id 被加上一把鑰匙
  ![img](https://github.com/Brady31027/php101/blob/master/img/6.png)
  * 塞 data 到 child table
  ```text
   INSERT INTO pages (subject_id, menu_name, position, visible) VALUES (2, 'Peach', 1, 1);
  ```
  * 檢查 table
  ```text
   MariaDB [project_ponte]> SELECT * FROM pages;
   +----+------------+------------+----------+---------+---------+
   | id | subject_id | menu_name  | position | visible | content |
   +----+------------+------------+----------+---------+---------+
   |  1 |          1 | Hello      |        1 |       1 | NULL    |
   |  2 |          1 | Hi         |        2 |       1 | NULL    |
   |  3 |          1 | HelloKitty |        3 |       1 | NULL    |
   |  4 |          2 | Apple      |        1 |       1 | NULL    |
   |  5 |          2 | Banana     |        1 |       0 | NULL    |
   |  6 |          2 | Peach      |        1 |       1 | NULL    |
   +----+------------+------------+----------+---------+---------+
  ```
