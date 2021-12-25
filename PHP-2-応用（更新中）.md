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

ファイルを読み込む
```php
$file_name = "sample.txt";
$handle = fopen($file_name, "r"); // ファイルを開く

```
<br>

**複数のsubmit分岐（Jquery使用）**
```html
<form action="next.php" method="post" id="form">
  <input type="submit" value="次へ" id="next">
  <input type="submit" value="戻る" id="back">
</form>

<sctipt>
$(function(){
  $(document).on('click', '#back', function(){
    $('#form').action = "./back.php";
    $('#form').submit();
  });
});
</script>
```
<br>
