```php
<!DOCTYPE html>
<html>
  <head>
    <title>Form</title>
    <meta charset="UTF-8">
    <style>
      div { width: 20rem; border: solid 2px #acacac; padding: 2rem; }
    </style>
    <script>
      function clearForm() {
        document.getElementById("name").value = "";
        document.getElementById("email").value = "";
        document.getElementById("comment").value = "";
      }
    </script>
  </head>
  <body>
    <?php
      if (isset($_POST['name']) && $_POST['name'] != "" &&
          isset($_POST['email']) && $_POST['email'] != "") {
        echo "Thank you for your interest, we will get back to you soon";
        echo "<br />";
        echo $_POST['name'];
        echo "<br />";
        echo $_POST['email'];
        echo "<br />";
        echo $_POST['comment'];
      }
    ?>
    <div>
      <h2 style = "text-align:center">Contact Me</h2>
        <form name="contact" novalidate action="<?php echo $_SERVER['PHP_SELF'] ?>" method="POST">
          <p>Your Name: <br>
          <input id="name" type="text" name="name" ></p>
          <p>Your E-mail: <br>
          <input id="email" type="email" name="email" required></p>
          <p>Message:<br >
          <textarea id="comment" name="comment"></textarea></p>
          <p>
            <input type="button" value="Clear Form" onclick="clearForm();">&nbsp; &nbsp;
            <input type="submit" name="Submit" value="Send Form" >
          </p>
        </form>
    </div>
  </body>
</html>


```