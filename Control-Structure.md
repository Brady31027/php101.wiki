# if-elseif-else
* 基本上跟 Javascript 一樣，不同的地方是
  * Javascript: **else if**
  * PHP: **elseif**
```php
   $var1 = 1;
   $var2 = 2;
   if ($var1 > $var2 ) {
       echo "var1 > var2";

   } elseif ($var1 == $var2) {
       echo "var1 == var2";

   } else {
       echo "var1 < var2";
   }
```
* 針對 boolean 的判斷，常省略 == ture
```php
   $var1 = true;
   if ($var1 == true) {
       echo "var1 is true"; // var1 is true
   }
   if ($var1) { // $var1 here stands for $var1 == true
       echo "var1 is true"; // var1 is true	
   }
```
# Logical operators
* equal (==), not equal (!=)
  * same value, 但 type 可能不同
* identical (===), not identical (!==)
  * same value and same type
```php
   $v1 = true;
   $v2 = 1;

   if ($v1 == $v2) {
   	 echo "v1 == v2"; // v1 == v2
   }
   if ($v1 === $v2) {
   	 echo "v1 === v2"; // print nothing
   }
```
* 比大小 (>, <, >=, <=)
* and ( && )
* or ( || )
```php
   $v1 = true;
   $v2 = false;

   if ($v1 && $v2) {
   	 echo "v1 and v2 are both true"; // doesn't print this
   }
   if ($v1 || $v2) {
   	 echo "v1 or v2 is true"; // print this
   }
```
* not (! )
```php
   $v1 = false;

   if (!$v1) {
   	 echo '$v1 is false, !$v1 is true'; // print this
   }
```
# switch-case
* 基本上跟 Javascript 一樣
```php
   switch ($var1) {
      case ($var1 >= 1) && ($var1 < 10):
   	echo '$var1 >= 1 and $var1 < 10'; 
   	break;
      case ($var1 >= 10) && ($var1 < 100):
        echo '$var1 >= 10 and $var1 < 100'; 
        break;
      case ($var1 >= 100) && ($var1 < 200):
        echo '$var1 >= 100 and $var1 < 200';
   	break;
      default:
   	echo '$var1 is something else';
   }
```
# while loop
* 跟 Javascript 的 while 用法一樣
```php
   $count = 0;
   while ($count < 10) {
      echo $count; //0123456789
      $count += 1;
   }
```
# for loop
* 跟 Javascript 的 for 用法一樣
```php
   for ($count = 0; $count < 10; $count++) {
      echo $count;
   }
```
# foreach loop
* foreach 跟 array 一起工作，它會自動把 array 中的元素提取出來
* 針對 indexed array， foreach 的用法是 **foreach** ( $your_array **as** $var_of_element)
```php
    $arr = [1, 2, 3, 4, 5];
    foreach ($arr as $element) { // 把 arr 中的元素存在 $element 中
    	echo $element;
    }
```
* 針對 associative array，foreach 的用法是 **foreach** ( $your_array **as** $your_key => $your_value)
```php
    $arr = ['name' => 'Lyla',
            'gender' => 'female',
            'age' => 21,
            'habbit' => 'painting'];

    foreach ($arr as $element_key => $element_value) {
    	echo "{$element_key} is {$element_value}";
    	echo "<br />";
    }
```
* 上面範例的輸出為:
```text
name is Lyla
gender is female
age is 21
habbit is painting
```
# continue
* continue 會跳過當下的循環，繼續執行下一個循環
* 思考下面這個範例
```php
    $arr = [1, 2, 3, 4, 5, 6, 7, 8];
    for ($i = 0; $i < count($arr); $i++) {
    	echo $arr[$i]; // print 12345678
    }
```
* 如果把程式碼改成下面這樣
  * 因為當 $arr[$i] == 4 時，我們用了 continue，所以就跳過這一輪的循環，再繼續做下一輪，4 就不會被印出來了
```php
    $arr = [1, 2, 3, 4, 5, 6, 7, 8];
    for ($i = 0; $i < count($arr); $i++) {
    	if ($arr[$i] == 4) {
    	    continue;
    	}
    	echo $arr[$i]; // 1235678
    }
```
# break
* 和 continue 不同的是，當執行到 break，就永遠離開 loop
  * 當 $arr[$i] == 4 時，我們用了 break，所以就跳出 for-loop，也不再往下印了
```php
    $arr = [1, 2, 3, 4, 5, 6, 7, 8];
    for ($i = 0; $i < count($arr); $i++) {
    	if ($arr[$i] == 4) {
    	    break;
    	}
    	echo $arr[$i]; // 123
    }
```
# Array pointers (Bonus)
* 當需要利用 PHP 存取 database 時，array pointers 是一個很好用的技巧
* array pointers 相關的 function
  * current: 取得當下 array element
  * next: 取得下一個 array element
  * prev: 取得上一個 array element
  * end: 直接跳到最後一個 array element
```php
    $arr = [1, 2, 3, 4, 5, 6, 7, 8];
    $ele = current($arr);
    echo "current = {$ele} <br />";

    next($arr);
    $ele = current($arr);
    echo "jump to next, current = {$ele} <br />";

    end($arr);
    $ele = current($arr);
    echo "jump to end, current = {$ele} <br />";

    prev($arr);
    $ele = current($arr);
    echo "jump to prev, current = {$ele} <br />";
```
* 上面範例的輸出為:
```text
current = 1
jump to next, current = 2
jump to end, current = 8
jump to prev, current = 7
```
 