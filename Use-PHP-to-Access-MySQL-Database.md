# Connect to MySQL with PHP
* Open database
```php
  mysqli_connect($host, $user, $pw, $database);
```
* Close database
```php
  mysqli_close($connection);
```
* 創建 db_credential.php
```php
    define('DB_SERVER', 'localhost');
    define('DB_USER', 'webuser');
    define('DB_PWD', 'test');
    define('DB_NAME', 'project_ponte'); 
```
* 把對 database 的操作包進 database.php
```php
    require_once('db_credential.php');

    function db_connect() {
        return mysqli_connect(DB_SERVER, DB_USER, DB_PWD, DB_NAME);
    }

    function db_disconnect($connection) {
        if (isset($connection)) {
            mysqli_close($connection);
        }
    }
```
* include database.php 到 initialize.php
```php
    require_once('database.php');
    $db = db_connect();
```
* 在 footer 的地方做 database disconnection
```php
   db_disconnect($db);
```
# Retrieve Data
# Work with Retrieved Data
# Error Handling