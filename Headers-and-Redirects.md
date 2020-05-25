# Modify Headers
* 當出問題時，例如 404 page not found 時，可以透過修改 http header 來註明狀況
  * 使用 PHP header() function
  * 參數為 PHP super global -- $_SERVER["SERVER_PROTOCOL"]
```php
 function error_404() {
    // handle 404 page not found error
    header($_SERVER["SERVER_PROTOCOL"]. " 404 Not Found");
    exit();
 }

 function error_500() {
    // handle 500 internal server errors
    header($_SERVER["SERVER_PROTOCOL"]. " 500 Internal Server Error");
    exit();  
 }
```
* 在 caller 的部分須先做處理，方便之後做轉址等防呆處理
* Header change 必須在 HTTP rendering 之前 (就算一個空格也會造成 http rendering)，所以一般放在檔案開始的地方
```php
 <?php require_once('../../../private/initialize.php'); 
     $test = $_GET['test'] ?? '';
     if ($test == '404') {
        error_404();
     } elseif ($test == '500') {
        error_500();
     } else {
        echo 'No error';
     }
 ?>
```
* 可以用 curl 命令做測試
```text
$ curl --head http://localhost/project_root/public/staff/subjects/new.php
HTTP/1.1 200 OK
Date: Mon, 25 May 2020 04:54:31 GMT
Server: Apache/2.4.43 (Unix) OpenSSL/1.1.1g PHP/7.2.31 mod_perl/2.0.8-dev Perl/v5.16.3
X-Powered-By: PHP/7.2.31
Content-Type: text/html; charset=UTF-8

$ curl --head http://localhost/project_root/public/staff/subjects/new.php?test=404
HTTP/1.1 404 Not Found
Date: Mon, 25 May 2020 04:55:08 GMT
Server: Apache/2.4.43 (Unix) OpenSSL/1.1.1g PHP/7.2.31 mod_perl/2.0.8-dev Perl/v5.16.3
X-Powered-By: PHP/7.2.31
Content-Type: text/html; charset=UTF-8

curl --head http://localhost/project_root/public/staff/subjects/new.php?test=500
HTTP/1.1 500 Internal Server Error
Date: Mon, 25 May 2020 04:55:56 GMT
Server: Apache/2.4.43 (Unix) OpenSSL/1.1.1g PHP/7.2.31 mod_perl/2.0.8-dev Perl/v5.16.3
X-Powered-By: PHP/7.2.31
Connection: close
Content-Type: text/html; charset=UTF-8
```
# Page Redirection
* page redirection 一般透過 http header 來做，我們只要在 http header 裡面塞進新地址的資訊就好
```php
 $test = $_GET['test'] ?? '';
 if ($test == '404') {
    error_404();
 } elseif ($test == '500') {
    error_500();
 } elseif ($test == 'redirect') {
    header("Location: ". url_for('staff/subjects/index.php'));
    exit;
 } else {
    echo 'No error';
 }
```
* 當我們在 browser 中輸入 http://localhost/project_root/public/staff/subjects/new.php?test=redirect ，就會被自動導到 http://localhost/project_root/public/staff/subjects/index.php
* 正規的做法一樣是把 redirect 的功能包進 function
```php
 function redirect_to($loc) {
    header("Location: ". $loc);
    exit;
 }
```
* caller 做對應的修改
```php
 $test = $_GET['test'] ?? '';
 if ($test == '404') {
    error_404();
 } elseif ($test == '500') {
    error_500();
 } elseif ($test == 'redirect') {
    redirect_to(url_for('staff/subjects/index.php'));
    exit;
 } else {
    echo 'No error';
 }
```
# Output Buffering
* 之前提到 http header 必須要在 html rendering 發生之前完成，這邊就扯到 PHP & Webserver 間的關係
  * PHP code -> Web Server
  * PHP code -> PHP output buffer -> Web Server
* 透過多墊一層 PHP output buffer，做事的彈性會增加，開發者不需要注意在修改 header 前，有沒有發生任何 HTML rendering
* 可以透過 phpinfo() 來檢查有沒有啟用 PHP output buffer
```text
  output_buffering	4096	4096
```
* 上圖的 4096 表示有開，沒開值會變成 0，可以從 php.ini 開關
* 動態開關可以使用 ob_start() & ob_end_flush()，通常寫在 initialize.php
```php
  ob_start(); // turn on output buffering
```