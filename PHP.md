<b>製作中に検証するページ</b><br>
URL` http://localhost/htdocs以降のパス及びファイル名`<br>
例）`http://localhost/test/index.html`<br>
<br>

<b>myadminへアクセス</b><br>
URL `http://localhost/phpmyadmin/index.php`<br>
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

| type名 | 説明 |
----|----
| text | 1行のテキストボックス 基本型 |
| password | 入力するテキストが「*」に置き換えて表示される |
| checkbox | 複数選択可能なチェックボックス checked属性でデフォチェック指定も可 |
| radio | 1つのみ選択可能なラジオボタン checked属性でデフォチェック指定も可 |
| submit | 送信ボタン |
| file | ファイル送信ボタン CGIの設定が必要 |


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