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
# foreach loop
# continue
# break