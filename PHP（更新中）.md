**myadminへアクセス** … URL ` http://localhost/phpmyadmin/index.php `<br>

## 基本
**変数**
```php
$sample_text = "こんにちは"; // 文字列
$sample_num = 100; // 数値
```
<br>

**配列**
```php
// 配列
$sample_array = array("スライム", "ドラキー"); // 宣言と同時に値を設定

// 連想配列
$sample_array = array(
  "スライム" => "red",
  "ドラキー" => "brack"
);
```
<br>

**if**
```php
if (1 < $data) {
  return true;
} elseif (1 == $data) {
 return false;
}

// 真偽逆転
if (!$data == 100) { return true; }
```
<br>

**文字列操作**
```php
// 文字列比較 ※「==」で比較はしないこと
// 「第一引数 < 第二引数と一致」の場合は「負の整数」、「第一引数 > 第二引数と一致」の場合は「正の整数」、等しければ「0」
$result = strcmp("こんにちは", $sample_text); // 大文字と小文字を区別する
$result = strcasecmp("HELLO", $sample_text); // 大文字と小文字を区別しない
```
<br>

<b>製作中に検証するページ</b><br>
URL` http://localhost/htdocs以降のパス及びファイル名`<br>
例）`http://localhost/test/index.html`<br>
<br>

<b>（エラー）PHPランタイムが見つかりません</b><br>
<b>brackets.json</b><br>
右部のパスはそれぞれの環境に合わせて。この一文を記述すると直る。<br>
`"php":{"executablePath":"C:/xampp/php/php.exe"}`<br>

<br>
<h2>フォーム</h2>

<b>FORM</b>　受け取り方指定（ GET , POST ）　･･･　一旦基本 POST で…<br>
```html
<!--- HTML --->
<form method="受け取り方指定" action="データの行き先.php">　</form>
```

<b>INPUT</b>
```html
<!--- HTML --->
<input name="この要素の名前自由指定" type="タイプ指定">
```


<b>応用：戻るボタン（入力情報をリセットせず）</b><br>
```php
// PHP
echo '<form>';
echo '<input type="button" onclick="history.back()" value="戻る">';
echo '</form>';
```

<b>TEXTAREA</b>　複数行入力可能なテキストボックスエリア。rowsとcolsは必須。<br>

```html
<!--- HTML --->
<textarea name="この要素の名前自由指定" rows="高さ数値指定" cols="横幅数値指定"> </textarea>
```