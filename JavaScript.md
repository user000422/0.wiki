ES6ブラウザ対応 ･･･ https://kangax.github.io/compat-table/es6/<br>

直接HTMLに書く場合は `</body>` 直前に記述<br>
`<head>` 内に記述する場合は、CSSの `<link>` より後ろに記述<br>

オブジェクト.メソッド;<br>

<b>DOM操作</b> ･･･ HTMLを書き換える
```javascript
// ページ遷移時 アラート表示 windowオブジェクトは省略可
window.alert('○○○'); // 未省略
alert('○○○'); // 省略
```
<br>

<b>console</b> ･･･ コンソール操作
```javascript
console.log('○○○'); // 文字列表示
console.log(○○○); // 英字、数字表示（シングルクオテーション必要なし）
```
<br>

<b>変数</b> ･･･ test
```javascript
// 1文字目に数字は不可 , @ は不可
var ○○○; // 変数宣言
○○○ = 10; // 変数に値を代入
var ○○○ = 10; // 変数宣言と代入同時処理
○○○ = 100; // 変数に代入された値を書き換える
```
<br>

<b>use strict</b> ･･･ ルーズな動作を精査しエラーを吐く strictモード
```javascript
'use strict'; // <script>タグ内の1行目に記述
```
<br>
