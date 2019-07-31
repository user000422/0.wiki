ES6ブラウザ対応 … https://kangax.github.io/compat-table/es6/<br>

直接HTMLに書く場合は `</body>` 直前に記述<br>
`<head>` 内に記述する場合は、CSSの `<link>` より後ろに記述<br>

オブジェクト.メソッド;<br>

<b>DOM操作</b> … HTMLを書き換える
```javascript
// ページ遷移時 アラート表示 windowオブジェクトは省略可
window.alert('○○○'); // 未省略
alert('○○○'); // 省略

document.getElementById('○○○') // ID属性の要素を取得
document.getElementById('○○○').textContent = '○○○'; // 指定ID属性のテキストを書き換える
```
<br>

<b>console</b> … コンソール操作
```javascript
console.log('○○○'); // 文字列表示
console.log(○○○); // 英字、数字表示（シングルクオテーション必要なし）
```
<br>

<b>var</b> … 変数
```javascript
// 1文字目に数字は不可 , @ は不可
var ○○○; // 変数宣言
○○○ = 10; // 変数に数字を代入
○○○ = 'test'; // 変数に文字列を代入
var ○○○ = 10; // 変数宣言と代入同時処理
○○○ = 100; // 変数に代入された値を書き換える
var ○○○ = 10 + '%'; // 数値と文字列を連結し変数に代入（ 10% ）
```
<br>

<b>テンプレート文字列</b> … クォート内で改行可能な文字列
```javascript
var ○○○ = `te
st`; // バッククォートで囲む

// "${ 変数名もしくは数字 }" を使うことで 文字列連結で "+" を使う必要無し
var ○○○ = `test${ 変数名 }te
st : ${ 数字 }`;
```
<br>

<b>use strict</b> … ルーズな動作を精査しエラーを吐く strictモード
```javascript
'use strict'; // <script>タグ内の1行目に記述
```
<br>
