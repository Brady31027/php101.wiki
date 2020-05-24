The first step of creating a project is to blueprint it
* Draw diagrams
* Write notes on the structure
* Take a Content Management System (CMS) as an example

|   Public  |   Admin    |
|:----------|:-----------|
|  **Site pages**: <br> -Navigation <br> -Contents <br> -Read-Only |  **Login page**: <br> -Form <br> --Username <br> --Password |
|           | **Admin menu**:<br> -Manage Contents<br> -Manage Admins <br> -logout  |
|           | **Manage Contents**:<br> -Subjects <br> -Contents |
|           | **Manage Admins**:<br> -Admin list                |
|           | **Logout**:<br> -Do logout <br> *Back to login    |

* File structures
```text
Project_root/  
   public/  
     index.php  
     images/  
     stylesheets/  
   private/  
     initialize.php  
     functions.php  
     shared/  
```

* Include PHP functions from another PHP file
```php
  <?php include("functions.php"); ?>
```
* 除了 include，也可以用 require
  * require 和 include 的不同點在當找不到要被 include 的檔案時，require 會拋出 error
```php
  <?php include("functions.php"); ?>
```
* include_once
  * 當重複 include 時，include_once 會省略重複的 include，避免 re-defined error
* require_once
  * 當重複 require 時，require_once 會省略重複的 require，避免 re-defined error