# Build Forms
* Form 用 HTTP POST method (submit data to the server)
* URL/link 用 HTTP GET method (getting back information from the server eventually)
* Form 的基本架構
```html
 <form action="hello.php" method="post">
    <input type="text" name="name" value="" />
    <input type="text" name="age" value="" />
    <input type="submit" value="Submit" />
 <form>
```
* 加上 PHP 後
```html
  <form action="" method="post">
    <dl>
      <dt>Menu Name</dt>
      <dd><input type="text" name="menu_name" value="" /> </dd>
    </dl>
    <dl>
      <dt>Position</dt>
      <dd>
        <select name="position">
          <option value="1">1</option> 
        </select>
      </dd>
    </dl>
    <dl>
      <dt>Visible</dt>
        <dd>
          <!-- 多放一個同名的 hidden tag，告訴 form 無論如何要把 visible 這個 attribute 送出去 
               這是 checkbox + form 常見的 workaround
          -->
          <input type="hidden" name="visible" value="0" />
          <input type="checkbox" name="visible" value="1" />
        </dd>
    </dl>
    <div id="operations">
        <input type="submit" value="Create Subject" />
    </div>
  <form>
```
# Use Form Parameters
* form data 會被存在 $_POST
* form data 不需要做 encode
* Caller example
```php
  <form action="<?php echo url_for('staff/subjects/create.php')?>" method="post">
```
* Callee example
```php
 <?php
    $menu_name = $_POST['menu_name'] ?? '';
    $position = $_POST['position'] ?? '';
    $visible = $_POST['visible'] ?? '';

    echo "Form Parameters <br />";
    echo "Menu name = ". $menu_name . "<br />";
    echo "Position = ". $position . "<br />";
    echo "Visible = ". $visible . "<br />";
 ?>
```
# Detect Form Submission
* 當 post & get 可能同時存在，需要有方法確定當下的情況屬於 post
* 三種測試 form 是否被送出 (post) 的方法
  * Test if a key parameter has a value
  ```php
   if (isset($_POST['userdata']) {
       // this comes from POST method
   }
  ```
  * Test if submit parameter was sent
  ```php
   <input type="submit" name="submit" value="Submit" />

   <?php
     if (isset($_POST['submit']) {
         // this comes from POST method
     }
   ?>
  ```
  * Test if request method is POST
  ```php
   if ($_SERVER['REQUEST_METHOD'] == 'POST') {
       // this comes from POST method
   }
  ```
  * 上面三種中，最後一種是最推薦的
    * 可以包在 function 裡重複使用
    ```php
     function is_post_request() {
        return $_SERVER['REQUEST_METHOD'] == 'POST';
     }
    ```
* 可以把 create.php 改善成
```php
    require_once('../../../private/initialize.php');

    if (is_post_request()) {
        $menu_name = $_POST['menu_name'] ?? '';
        $position = $_POST['position'] ?? '';
        $visible = $_POST['visible'] ?? '';

        echo "Form Parameters <br />";
        echo "Menu name = ". $menu_name . "<br />";
        echo "Position = ". $position . "<br />";
        echo "Visible = ". $visible . "<br />";
    } else {
        redirect_to(url_for('/staff/subjects/new.php'));
    }
```
* 拿上面的程式碼實驗，會發現無法直接打網址連到 create.php，必須要 submit form 才可以
  * 透過打網址的方式屬於 get method，會被導到 new.php

# Single-Page Form Processing
* 把上述的觀念濃縮在一個檔案，可以分成以下幾個步驟
* 如果是 post，把 post parameters 印出來
```php
    require_once('../../../private/initialize.php');

    // 如果沒帶 $id 進來，直接轉走
    if (!isset($_GET['id'])) {
        redirect_to(url_for('/staff/subjects/index.php'));
    }

    // form 的變數初始化
    $id = $_GET['id'];
    $menu_name = '';
    $position = '';
    $visible = '';

    // 如果是 form 來的 parameter，印到網頁最上面
    if (is_post_request()) {
        $menu_name = $_POST['menu_name'] ?? '';
        $position = $_POST['position'] ?? '';
        $visible = $_POST['visible'] ?? '';

        echo "Form Parameters <br />";
        echo "Menu name = ". $menu_name . "<br />";
        echo "Position = ". $position . "<br />";
        echo "Visible = ". $visible . "<br />";
    } else {
        // redirect_to(url_for('/staff/subjects/new.php'));
    }
```
* form 的 action 轉到自己，記得帶 $id
```html
 <form action="<?php echo url_for('staff/subjects/edit.php?id='.h(u($id))); ?>" method="post">
```
