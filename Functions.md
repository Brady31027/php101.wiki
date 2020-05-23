# Overview
* 我們可以把一些重複出現的程式碼包裝成 function
  * 好維護
  * 不易出錯
  * 程式碼更簡潔
# Define functions
  * 為 function 取名的限制和為變數取名的限制差不多
  ```php
    function greeting() {
        echo "Hello <br />";
    }
  ```
# Function arguments (parameters)
* 可以傳參數給 function
```php
    function greeting($name) {
        echo "Hello {$name}<br />";
    }
    greeting("Kitty"); // print Hello Kitty
```
* 多個參數可以用逗點隔開
```php
    function greeting($name1, $name2, $name3) {
        echo "Hello {$name1}, {$name2}, and {$name3}<br />";
    }
    greeting("Kitty", "John", "Tom"); // print Hello Kitty, John, and Tom
```
# Return values
* function 可以有回傳值，做法是使用 return 關鍵字
  * 注意，當執行到 return，我們就離開 function 了
```php
    function sum($num1, $num2, $num3) {
        echo 'hi hi'; // print hi hi
        return $num1 + $num2 + $num3;
        echo 'hello hello'; // 這一行不會被執行
    }
    $total = sum(1, 2, 3);
    echo $total;  // print 6
```
* 若要一次回傳多個值，可以把這些值包在 array 裡面，後續可以拆解 array 拿值，或是用 list() 直接取值
```php
    function add_sub($num1, $num2, $num3) {
    	$add = $num1 + $num2 + $num3;
    	$sub = $num1 - $num2 - $num3;
    	return array($add, $sub);
    }
    $result = add_sub(1, 2, 3); // 注意 $result 是一個 array
    echo $result[0];  // print 6
    echo $result[1];  // print -4

    list($add_result, $sub_result) = sum_sub(1, 1, 1);
    echo $add_result; // 3
    echo $sub_result; // -1
```
# Scope and global variables
* 要注意 global variable 在 php 中會被當作 local variable
  * 在 PHP 中要避免使用 global variable
```php
    $var = 1;

    function foo() {
    	if( isset($var)) {
    		echo '$var is set <br />';
    	} else {
    		echo '$var is NOT set <br />'; // print this
    	}
    	$var = 2; // treated as local
    	echo $var;
    }
    
    echo $var; // 1
    foo();     // 2
    echo $var  // 1
```
# Set default argument values
* PHP 中，我們可以為 function argument 設下預設值，避免 caller 沒有傳進來
  * 但若 caller 中有指定參數值，以 caller 說的為準
```php
    function foo($var1 = 1, $var2 = 2) {
    	echo $var1 + $var2;
    }

    foo(2, 2); // print 4
    foo();     // print 3
```