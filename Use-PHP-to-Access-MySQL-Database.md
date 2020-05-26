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
* 實作 db_query_all_subjects() & db_query()
  * 使用 mysqli_query()
```php
 function db_query($connection, $query) {
   if (isset($connection) && isset($query)) {
       $result = mysqli_query($connection, $query);
            if (!$result) {
                exit("DB query failed: can't retrieve data: $query");
            }
            return $result;
        }
        exit("DB query failed: connection or query is empty");
    }

    function db_query_all_subjects() {
        global $db;
        $sql = "SELECT * FROM subjects ";
        $sql .= "ORDER BY position ASC";
        return db_query($db, $sql);
    }
```
* 使用完 query data，記得使用 mysqli_free_result() 來釋放記憶體
```php
  function db_free_query($query_set) {
    if (isset($query_set)) {
        mysqli_free_result($query_set);
    }
  }
```
# Work with Retrieved Data
* 透過 mysqli_query() 拿到的 data set，可以使用 mysqli_fetch_assoc() 來走訪
* 若要取得 query 到的筆數，可以使用 mysqli_num_rows()
```php
  function db_get_query_count($query_result) {
    if (isset($query_result)) {
       return mysqli_num_rows($query_result);
    }
    return 0;
  }
```
* 幾種 traverse query result 的方法:
  * 先查有幾筆，再用 for-loop 搭配 mysqli_fetch_array() 或 mysqli_fetch_assoc() 走訪
  ```php
   $subject_count = db_get_query_count($subject_set);
   for ($i = 0; $i < $subject_count; $i++) {
     // we can use mysqli_fetch_array() as well
     // but it's easier to lead to buggy code
     $subject = mysqli_fetch_assoc($subject_set);
     echo $subject['menu_name']. " <br />";
   } 
  ```
  * 直接用 while-loop，較簡潔，建議使用這種方法
  ```php
   while ($subject = mysqli_fetch_assoc($subject_set)) {
     echo $subject['menu_name']. " <br />";
   }
  ```
# Error Handling
* 利用 mysqli_connect_errno() & mysqli_connect_error() 實作 db_check_error()
```php
  function db_check_error() {
    if (mysqli_connect_errno()) {
       $msg = "Database connection failed: ";
       $msg .= mysqli_connect_error();
       $msg .= " (". mysqli_connect_errno(). " )";
       exit($msg);
    }
  }
```
* 修改 Caller:
```php
 function db_connect() {
    $conn =  mysqli_connect(DB_SERVER, DB_USER, DB_PWD, DB_NAME);
    db_check_error();
    return $conn;
 }
```