**ページ遷移**
```html
<form method="post" action="index.php">
  <input type="text" name="user_id">
  <button type="submit" name="submit_1">送信</button>
</form>
```

```php
<?php
session_start();
if (isset($_POST['submit_1'])){
  $_SESSION['user_id'] = $_POST['user_id']; 
}
```
<br>