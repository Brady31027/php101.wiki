# Variables
* PHP 的變數限制
  * 以 $ 開始
  * $ 後第一個位置只能是字母或底線 (_)
  * 變數中只能是字母、數字、或底線
  * 不能使用空白
  * 大小寫是不同的，不能混用，e.g. $A 跟 $a 是兩個不同的變數
  * 不能跟 PHP 保留字打架
    * PHP 保留字[清單](https://www.php.net/manual/en/reserved.keywords.php)
 ```php
  $var1 = 0;
  $vAr2 = 1;
  $_var_3 = 2;
 ```
# Strings
* 用 single quote 或是 double quote 包起來的東西就是字串 (string)
```php
   $var1 = "this is a string";
   $var2 = 'this is another string';
```
* single quote 和 double quote 不同的地方在於不能做 variable interpretation
```php
  <?php
    $var = "Hello";
    echo "$var";   // Hello
    echo "<br />"; // 換行
    echo '$var';   // $var
    echo "<br />"; // 換行
    echo '--end--';// --end  
  ?>
``` 
* 可以在 double quote 裡面用 { } 清楚地把 variable 標示出來
```php
<?php
    $var = "Hello";
    echo "{$var}___";   // Hello___  
?>
```
# String relevant functions
* PHP 裡面針對字串有一些定義好的 function 可以直接使用
  * 連接 (.)
  ```php
      $var1 = "Hello_";
      $var2 = "World"; 
      $var3 = $var1 . $var2;
      echo "$var3";   // Hello_World
  ```
  * 轉小寫 (strtolower)
  ```php
    $var = strtolower("Hello_World");
    echo "$var"; // hello_world
  ```
  * 轉大寫 (strtoupper)
  ```php
    $var = strtoupper("Hello_World");
    echo "$var"; // HELLO_WORLD
  ```
  * 第一個字母轉大寫 (ucfirst)
  ```php
    $var = ucfirst("this is a string");
    echo "$var" ; // This is a string
  ```
  * 每個字第一個字母轉大寫 (ucwords)
  ```php
    $var = ucwords("this is a string");
    echo "$var" ; // This Is A String
  ```
  * 查詢字串長度 (strlen)
  ```php
    $var = "1234567";
    $var_length = strlen($var);
    echo "$var_length" ; // 7
  ```
  * 找尋字串中是否存在關鍵字 (strstr)
    * 存在就回傳完整得字串，不存在就傳回空字串
  ```php
     $var1 = "012 345 678";
     $var2 = strstr($var1, "123");
     $var3 = strstr($var1, "012");
     echo "var2: {$var2}";     // var2: 
     echo "<br />-----<br />"; // ----- 
     echo "var3: {$var3}";     // var3: 012 345 678
  ```
  * 取代字串中的關鍵字 (str_replace)
  ```php
     $var1 = "012345";
     // 把 $var1 中的 12 換成 78
     $var2 = str_replace("12", "78", $var1);
     echo "$var3"; // 07845
  ```
  * 重複字串(str_repeat)
  ```php
   $var1 = "abc";
   $var2 = str_repeat($var1, 2); 
   echo "var2: {$var2}";     // var2: abcabc
  ``` 
  * 字串切片，切出子字串 (substr)
  ```php
   $var1 = "012345";
   $var2 = substr($var1, 2); // 從第二個字母開始當起始點
   $var3 = substr($var1, 2, 2); // 從第二個字母開始當起始點，再數兩個為終止點
   echo "var2: {$var2}";     // var2: 2345
   echo "var3: {$var3}";     // var3: 23
  ```
  * 找尋子字串在字串中的起始點位置 (strpos)，記得從 0 開始數
  ```php
   $var1 = "abc def gh";
   $var2 = strpos($var1, "de");
   echo "var2: {$var2}";     // var2: 4
  ```
  * 找尋字串中的關鍵字，找到後把關鍵字以及剩下的字串傳出來 (strchr)
  ```php
   $var1 = "abc def gh";
   $var2 = strchr($var1, "c");
   echo "var2: {$var2}";     // var2: c def gh
  ```
# Numbers
## Integer
## Floating point
# Arrays
# Associative arrays
# Array relevant functions
# Boolean
# NULL and empty
# Type casting
# Constants