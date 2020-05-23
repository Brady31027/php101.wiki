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
    * 存在就回傳完整的字串，不存在就傳回空字串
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
* 可以用 is_numeric() 判斷是不是整數或小數
```php
  $var_pi = 3.14159;
  $var_int = 1;
  $var_str = 'abc';
  echo is_numeric($var_pi); // print 1
  echo "<br />";
  echo is_numeric($var_int); // print 1
  echo "<br />";
  echo is_numeric($var_str); // print nothing
```
## Integer
* 整數運算，與 echo 連用時不必加上 double quote (")
```php
 <?php
  $var1 = 1;
  $var2 = 2;
  echo $var1 + $var2 + 3;     // 6
 ?> 
``` 
## Integer relevant functions
* 絕對值 (abs)
```php
  $var_abs = abs(-10);
  echo "abs = {$var_abs}"; // abs = 10
  echo "<br /><br />";
```
* 指數 (pow)
```php
  $var_exp = pow(3, 3);
  echo "exp = {$var_exp}"; // exp = 27
  echo "<br /><br />";
```
* 平方根 (sqrt)
```php
  $var_sqrt = sqrt(9);
  echo "sqrt = {$var_sqrt}"; // sqrt = 3
  echo "<br /><br />";
```
* 取餘 (fmod)
```php
  $var_mod = fmod(5, 3);
  echo "mod = {$var_mod}"; // mod = 2
  echo "<br /><br />";
```
* 亂數 (rand)
  * 無限制亂數
  ```php
     $var_rand = rand();
     echo "rand = {$var_rand}"; // rand = 174484697
     echo "<br /><br />";
  ```
  * 限制範圍 (inclusive) 的亂數
  ```php
     $var_rand_with_range = rand(2, 5);
     echo "rand_with_range = {$var_rand_with_range}"; // rand_with_range = 4
     echo "<br /><br />";
  ```
* 加減乘除 (+, -, *, /)和其他語言一樣，也支援加一減一的縮寫 (++, --)
* 和 Javascript 一樣，可以使用 +=, -=, *=, /=
```php
  $var1 = 3;
  echo $var1 += 2; // 5
```
* PHP 因為沒有強型態 (strong type) 限制，會自動幫開發者推論型態
  * 下例中加號左邊是數字 1，右邊是字串 "2"，PHP 會自動把 "2" 當成 2，雖然很方便，但實務上**不建議**這樣使用
```php
  echo 1 + "2"; // 3
```
* 可以用 is_int() 來判斷是不是整數
```php
  $var1 = 123;
  $var2 = "123";
  echo is_int($var1); // print 1
  echo is_int($var2); // print nothing
```
## Floating point
* 基本上跟 integer 一樣
```php
  $var1 = 1.5;
  $var2 = 1.3;
  echo $var1 + $var2 // 2.8
```
## Floating point relevant functions
* 四捨五入 (round)
  * 可以指定 round 到小數下第幾位，下例是小數下三位，因為第四位是5，所以第三位進位成 2
```php
  $var_pi = 3.14159;
  echo round($var_pi, 3); // 3.142
```
* 無條件進位 (ceil)
  * 進位到整數位
```php
  $var_pi = 3.14159;
  echo ceil($var_pi); // 4
```
* 無條件捨去 (floor)
  * 捨去到整數位
```php
  $var_pi = 3.14159;
  echo floor($var_pi); // 3
```
* 可以用 is_float() 判斷是不是小數
```php
  $var_pi = 3.14159;
  $var_int = 1;
  echo is_float($var_pi); // print 1
  echo "<br />";
  echo is_float($var_int); // print nothing
```
# Arrays
* 把一連串東西塞到一個櫃子的概念，第一個抽屜裝蘋果，第二個抽屜裝香蕉...etc

| 0    |    1    |  2    |
|:-----:|:------:|:-----:|
| Apple | Banana | Grape |

* 可以用 array() 或者 [] (*php 5.4 或更新的版本才支援*) 創建一個新的 array
* 可以用 [] 來選擇 array 中的某一個物件
```php
  $array1 = array(1, 2, 3, 'apple', 'banana', 'grape');
  $array2 = [4, 5, 6];
  echo $array1[0]; // 1
  echo $array1[5]; // grape
  echo $array2[0]; // 4
  echo $array2[1]; // 5
```
* array 裡面還可以裝 array
```php
$array1 = array( array(1, 2, 3), array('apple', 'banana', 'grape'));
```
* 想要把 array 印出來看，可以用 print_r()
```php
<?php
  $array1 = array( array(1, 2, 3), array('apple', 'banana', 'grape'));
  echo "<pre>";
  echo print_r($array1); 
  echo "</pre>";
?>
```
* 上面的範例可以把 array 的內容漂亮地印出來
```text
Array
(
    [0] => Array
        (
            [0] => 1
            [1] => 2
            [2] => 3
        )

    [1] => Array
        (
            [0] => apple
            [1] => banana
            [2] => grape
        )

)
1
```
* 遇到這種 array 包 array 的情況，可以用兩組[] 來找到裡面的單一物件
```php
  $array1 = array( array(1, 2, 3), array('apple', 'banana', 'grape'));
  echo $array1[1][0]; // apple
  // $array1[1] 找到 ('apple', 'banana', 'grape')
  // $array1[1][0] 再從裡面找到 'apple'
```
* 新增物件到 array，只要 index 對了，或者乾脆不要寫 index，直接加上去就好了
```php
  $array1 = array( 1, 2, 3);
  echo print_r($array1); // Array ( [0] => 1 [1] => 2 [2] => 3 ) 1
  $array1[3] = 4;
  echo print_r($array1); // Array ( [0] => 1 [1] => 2 [2] => 3 [3] => 4 ) 1
  $array1[] = 5;
  echo print_r($array1); // Array ( [0] => 1 [1] => 2 [2] => 3 [3] => 4 [4] => 5 ) 1
```
# Associative arrays
* 跟一般的 array 差不多，只是 index 變成有意義的 key，基本上就是一組組的 key-value pair
  * 在其他語言中，有些語言稱這為 hash，也有些稱它為 dictionary

| key1    |    key2    |  key3    |
|:-----:|:------:|:-----:|
| value1 | value2 | value3 |

* 因為 index 變成有意義的 key，所以創建 associative array 的時候必須寫清楚
```php
  $array1 = array('fruit' => 'apple',
                  'pet'   => 'dog',
                  'habit' => 'painting');
  echo "<pre>";
  echo print_r($array1);
  echo "</pre>";
```
* 上面的 output 為
```text
Array
(
    [fruit] => apple
    [pet] => dog
    [habit] => painting
)
1
```
* 一樣可以用[] 來選擇當中的物件
```php
  $array1 = array('fruit' => 'apple',
                  'pet'   => 'dog',
                  'habit' => 'painting');
  echo $array1['fruit']; // apple
```

# Array relevant functions
* 查詢 array 有幾個物件 (count)
```php
  $arr = [1, 2, 3, 4, 5, 0];
  echo count($arr); // 6
```
* 找最小物件 (min)
```php
  $arr = [1, 2, 3, 4, 5, 0];
  echo min($arr); //0
```
* 找最大物件 (max)
```php
  $arr = [1, 2, 3, 4, 5, 0];
  echo max($arr); // 5
```
* 從小到大排序 (sort)
  * in-place operation
  ```php
    $arr = [1, 2, 3, 4, 5, 0];
    sort($arr);
    echo print_r($arr); // Array ( [0] => 0 [1] => 1 [2] => 2 [3] => 3 [4] => 4 [5] => 5 ) 1
  ```
* 從大到小排序 (rsort)
  * in-place operation
  ```php
    $arr = [1, 2, 3, 4, 5, 0];
    rsort($arr);
    echo print_r($arr); // Array ( [0] => 5 [1] => 4 [2] => 3 [3] => 2 [4] => 1 [5] => 0 ) 1
  ```
  * 連接 array 成 string (implode)
  ```php
    $arr = [1, 2, 3, 4, 5, 0];
    $imploded_str = implode('-', $arr);
    echo $imploded_str; // 1-2-3-4-5-0
  ```
* 把 string 拆成 array (explode)
```php
  $s = '1-2-3-4-5-0';
  $exploded_arr = explode('-', $s);
  echo print_r($exploded_arr); // Array ( [0] => 1 [1] => 2 [2] => 3 [3] => 4 [4] => 5 [5] => 0 ) 1
```
* 檢查某一物件是否存在 array 中
```php
  $arr = [1, 2, 3];
  echo in_array(1, $arr); // print 1
  echo in_array(4, $arr); // print nothing
```
# Boolean
* ture，透過 echo 印出來會看到 1
* false，透過 echo 印出來會看不到東西
* 和 is_numeric(), is_int(), is_float() 一樣，我們可以用 is_bool() 來判斷是不是 boolean type
# NULL and empty
* NULL is a fancy term for nothing，當一個變數被指定成 NULL，代表它什麼值都沒有，連 empty string 都不是
* empty string 不是 NULL
* 可以用 is_null() 來判斷是不是 NULL type
* 可以用 isset() 來判斷變數有沒有被設值
```php
  $var1 = NULL;
  $var2 = "";
  echo is_null($var1); // print 1
  echo is_null($var2); // print nothing
  echo isset($var1); // print nothing
  echo isset($var2); // print 1 
```
* empty 是一個比 NULL 更大的概念，它代表
  * NULL
  * empty string ("")
  * "0"
  * empty array
  * 0
  * 0.0
  * false
* 可以用 empty() 來檢驗物件是否為 empty
```php
 $var1 = NULL;
 $var2 = 0;
 $var3 = 0.0;
 $var4 = false;
 $var5 = "";
 $var6 = "0";
 $var7 = array();
 echo empty($var1); // print 1
 echo empty($var2); // print 1
 echo empty($var3); // print 1
 echo empty($var4); // print 1
 echo empty($var5); // print 1
 echo empty($var6); // print 1
 echo empty($var7); // print 1
```
# Type casting
* 之前有說過，不建議下面這種寫法
```php
  echo 1 + "2"; // 3
```
* 可以用 gettype 取得當前的型態
```php
  $var1 = 1;
  $var2 = "2";
  echo gettype($var1); // integer
  echo gettype($var2); // string
```
* 可以用 ( *type* ) 轉成適當的型態
```php
  $var1 = 1;
  $var2 = "2";
  echo $var1 + (integer)$var2;
```
# Constants
* constant 可看作不可變的變數，它的指定方法和一般變數也不一樣，必須使用 define() 來設值
```php
  $var = 1; // 這是一般變數
  define("CONST_VAR", 100); // 這是 constant，注意要加 ""
  echo $var;  // 1
  echo CONST_VAR; // 100
```