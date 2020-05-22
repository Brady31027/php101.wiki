# How to Use PHP
## Installation
* XAMPP 下載網址: https://www.apachefriends.org/zh_tw/download.html 
  * 選擇 7.2.31 版，因為網路資源較多
  * 無腦按 Next，直到安裝完成，啟動後應該要看到下面畫面
  ![img](https://github.com/Brady31027/php101/blob/master/img/3.png)
  * 到 Manage Servers tab 檢查 Apache Web Server 是否亮綠燈?
  ![img](https://github.com/Brady31027/php101/blob/master/img/2.png)
  * 若亮綠燈，打開瀏覽器，輸入 localhost，應該要能看到這個畫面
  ![img](https://github.com/Brady31027/php101/blob/master/img/1.png)
  * Reference: [XAMPP](https://medium.com/@mpp21x/%E4%BD%BF%E7%94%A8-xampp-%E5%BB%BA%E7%AB%8B-php-symfony-%E9%96%8B%E7%99%BC%E7%92%B0%E5%A2%83-b5a793ab5b6b)

* 修改 PHP 版本
  * Mac 預設就有裝 php，要查詢 php 版本，可以打開 terminal，輸入 php -v
>     Brady:~ brady$ php -v
>     PHP 7.1.33 (cli) (built: Jan 26 2020 22:52:32) ( NTS )
>     Copyright (c) 1997-2018 The PHP Group
>     Zend Engine v3.1.0, Copyright (c) 1998-2018 Zend Technologies
  * 將 Mac 上的 php 版本更新到 XAMPP 提供的版本
    * XAMPP 中的 php 位置: /Applications/XAMPP/bin/php
    * 打開 terminal，輸入 vi ~/.bash_profile
    * 按下 i 進入編輯模式
    * 把下面這兩行貼到檔案的最前面
    ```sh
     # XAMPP settings  
     export PATH=/Applications/XAMPP/bin:$PATH     
    ```
    * 按下 :wq 存擋離開 vi
    * 在 terminal 輸入下面指令
    ```sh
     source ~/.bash_profile
    ```
    * 如果操作正確，重新查詢 php 版本應可看到
>     PHP 7.2.31 (cli) (built: May 17 2020 01:54:58) ( NTS )  
>     Copyright (c) 1997-2018 The PHP Group  
>     Zend Engine v3.2.0, Copyright (c) 1998-2018 Zend Technologies  

  * root dir 為 /Applications/XAMPP/htdocs/，對應到網址為 http://localhost/
    * 可以在此 folder 做開發，比方說在 /Applications/XAMPP/htdocs/test/lesson1.php 開發，則可在瀏覽器上使用 http://localhost/test/lesson1.php 驗證


## Embed PHP on a page
* How to tell Apache server that it's PHP code
```php
<?php  write_your_code_here ?>
<?  you_can_use_this_form_as_well ?>
<?= this_is_another_form_to_write_php_code ?> 
```
* 支援多行以及空白
```php
<?php
    this_is_your_first_line();
    this_is_your_second_line();
    and_you_can_write_multiple_lines_as_your_wish();
?>
```
* 和 Javascript 一樣，每行程式碼必須以分號 (;) 結尾
* 雖然 PHP 可以和 HTML 寫在同一個檔案，但是檔名必須是 .php，不是之前的 .html

## Output dynamic text
* 在 PHP 中，可以用 echo 指令印出文字，類似 Javascript 中的 console.log
  * 不同的地方是 JS 中的 console.log() 會印到 inspect -> console，而 PHP 中的 echo 會印到網頁上
  ```php
   <?php
    echo "Hello! PHP.";
   ?>
  ```
* PHP 中的字串可以用 . 連接
```php
  <?php
    echo "Hello!" . " PHP";
  ?>
```
* PHP 本身不處理排版，以換行為例，必須使用 HTML tag
```php
  <?php
    echo "Hello! <br /> PHP~";   
  ?>
```
* echo 後面不只可以接字串，也可接運算、變數、或 function
```php
  <?php
    echo 1+2+3;  
  ?>
```
```php
 <?php
   function func() {
       return 10;
   }

   echo func();  
?>
```

## Processing flow
![img](https://github.com/Brady31027/php101/blob/master/img/4.png)

## Code comments
* Single line comments
```php
 <?php 
   // Write you comments here 
   # This line is also a comment
   // Every line must starts with // or #
 ?>
```
* Multi lines comments
```php
 <?php
   /* 
     We can write multiple comments 
     in this block.
   */  
 ?>
```