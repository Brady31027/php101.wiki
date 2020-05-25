# Links and URLs
* 用 a tag，只是後面接的 href 是另一個 .php 檔
* 注意要加 echo， href 路徑位置要對，建議使用相對路徑，避免不同的 server 路徑結構不同
  * 善用 define constant variable
  ```php
    // $_SERVER['SCRIPT_NAME'] is dynamic
    // If we load http://localhost/project_root/public/staff/, -
    //     $_SERVER['SCRIPT_NAME'] = /project_root/public/staff/index.php
    // If we load http://localhost/project_root/public/staff/subjects, -
    //     $_SERVER['SCRIPT_NAME'] = /project_root/public/staff/subjects/index.php
    // strpos: 找尋子字串在字串中的起始點位置
    // +7    : '/public' 的長度
    // $public_end: project_ro ot/public/ 的長度 (起始位置) -> 20
    $public_end = strpos($_SERVER['SCRIPT_NAME'], '/public') + 7;
    
    // substr: 切出子字串
    // $_SERVER['SCRIPT_NAME']: /project_root/public/staff/subjects/index.php
    // substr($_SERVER['SCRIPT_NAME'], 0, $public_end): 從頭往後數 20 個字母, 存進 $doc_root -
    //   -> /project_root/public
    $doc_root = substr($_SERVER['SCRIPT_NAME'], 0, $public_end);
    
    define("WWW_ROOT", $doc_root);
  ```
  * 定義 url_for() 動態抓到 common path
  ```php
   function url_for($path) {
      if ($path[0] != '/') {
    	  $path = '/' . $path;
      }
      return WWW_ROOT . $path;
   }
  ```

# Use URL parameters
* E.g. https://www.google.com/search?q=123
  * ? 後面的 q=123 就是 URL parameter
  * 和 HTTP GET 有關，在 PHP 中使用 super global variable **$_GET** 來承接傳進來的 url parameter
  * 以電商平台為例，通常會用 URL parameter 轉跳到特定商品的介紹網頁
* Prerequisite
  * 建置假 data
  ```php
   // array of associative arrays
   $subjects = [
    ['id' => '1', 'position' => '1', 'visible' => '1', 'menu_name' => 'About Globe Bank'],
    ['id' => '2', 'position' => '2', 'visible' => '1', 'menu_name' => 'Consumer'],
    ['id' => '3', 'position' => '3', 'visible' => '1', 'menu_name' => 'Small Business'],
    ['id' => '4', 'position' => '4', 'visible' => '1', 'menu_name' => 'Commercial'],
  ];
  ```
  * 完善 content div
  ```php
   <table class="list">
     <tr>
        <th>ID</th>
        <th>Position</th>
        <th>Visible</th>
  	<th>Name</th>
  	<th>&nbsp;</th>
  	<th>&nbsp;</th>
        <th>&nbsp;</th>
      </tr>

      <?php foreach($subjects as $subject) { ?>
        <tr>
          <td><?php echo $subject['id']; ?></td>
          <td><?php echo $subject['position']; ?></td>
          <td><?php echo $subject['visible'] == 1 ? 'true' : 'false'; ?></td>
    	  <td><?php echo $subject['menu_name']; ?></td>
          <td><a class="action" href="">View</a></td>
          <td><a class="action" href="">Edit</a></td>
          <td><a class="action" href="">Delete</a></td>
    	  </tr>
      <?php } ?>
    </table>
  ```
* 修改 table 中的 action，使用 echo url_for() 來動態轉址並戴上 **?id=** 這個 url parameter
```php
 <td><a class="action" href="
         <?php echo url_for("/staff/subjects/show.php?id=" . $subject['id']); ?> 
     ">View</a>
 </td>
```
* 注意到當按下按鈕後，網址會轉到
```text
  http://localhost/project_root/public/staff/subjects/show.php?id=1
```
* 可以在 show.php 中使用 $_GET 來接傳來的 url parameter
```php
  $id = $_GET['id'];
  echo "this is show.php for id = {$id}";
```
* 可以使用 **&**，一次傳多個 url parameter
```php
  echo url_for("/staff/subjects/show.php?id=".$subject['id']."&position=".$subject['position']); 
```
* 在 getter page 仍然可以用 $_GET 來接傳來的多個變數
```php
  $id = $_GET['id'];
  $position = $_GET['position'];
  echo "this is show.php for id = {$id}, position = {$position}";
```
# Default value for URL parameters
* 在 getter page 可以用 isset() 來判斷 url parameter 是否有被賦值，若無可以給它個預設值
```php
  $id = isset($_GET['id'])? $_GET['id']: '1';
```
* PHP v7 或更新的版本可以使用 ?? 做為更簡潔的寫法
```php
  $id =$_GET['id']) ?? '1';
```
# Encode URL parameters
* 做 url parameter 時，有些字元無法被使用，因為它們屬於 PHP reserved words
![img](https://github.com/Brady31027/php101/blob/master/img/5.png)
* 可以使用 urlecode() 或是 rawurlencode() 處理這些特殊字元
  * urlencode() 和 rawurlencode() 的 encode 方式不同，以空格為例
    * urlencode() 會處理成 +
      * 通常拿來處理 url parameter 或是 query string
    * rawurlencode() 則會處理成 %20
      * 通常用來處理 url path，除非你的網址也是動態的，不然不常用到
  ```php
   echo url_for("/staff/subjects/show.php?id=".urlencode($subject['id'])."&position=".urlencode($subject['position'])); 
  ```
* 一個更常見的做法是把 urlencode and rawurlencode() 包在 function 裡面
```php
  function u($str="") {
    return urlencode($str);
  }

  function raw_u($str="") {
    return rawurlencode($str);
  }
```
* 需要用到 urlencode() or rawurlencode()的時候改呼叫 u() or raw_u()
```php
  echo url_for("/staff/subjects/show.php?id=".u($subject['id'])); 
```
# Encode for HTML
* 用來處理 user input 被加料，比方說 \<strong\> aaa \</strong\> 被當作字串輸入，進而影響網站
  * 想想車牌取名為 DROP table 會發生什麼事
* 和 urlencode() 類似，針對 HTML encode，可以使用 htmlspecialchars()
  * 假設 id 變成下面這個怪樣
  ```php
    'id' = '1&2<3>4?5:6=7<div>8</div>';
  ```
  * 讀的時候必須使用 htmlspecialchars() 才能忠實呈現 id 的內容
  ```php
   <td><?php echo htmlspecialchars($subject['id']); ?></td>
  ```
* 為避免被 XSS 攻擊，getter 必須使用 htmlspecialchars() 來保護，比方說手動把 url 改成下面的樣子:
```text
 http://localhost/project_root/public/staff/subjects/show.php?id=<script>alert('HA');</script>
```
* 正規的方法還是把 htmlspecialchars() 包進 function 裡面
```php
  function h($str="") {
    return htmlspecialchars($str);
  }
```
* 使用上直接呼叫 h()
```php
  $id = h(isset($_GET['id'])? $_GET['id']: '1');
```