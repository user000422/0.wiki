ES6ブラウザ対応 … https://kangax.github.io/compat-table/es6/<br>

直接HTMLに書く場合は `</body>` 直前に記述<br>
`<head>` 内に記述する場合は、CSSの `<link>` より後ろに記述<br>

オブジェクト.メソッド;<br>

<b>DOM操作</b> … HTMLを書き換える
```javascript
// ページ遷移時に動作させるwindowオブジェクトはES6から省略可

alert('○○○'); // アラート表示

document.getElementById('○○○') // ID属性の要素を取得
document.getElementById('○○○').textContent = '○○○'; // 指定ID属性のテキストを書き換える
document.getElementById('○○○').textContent = ○○○[x]; // 指定ID属性のテキストを配列 x番目の値で書き換える
```
<br>

<b>オブジェクト</b> … 1つの変数で複数のデータを扱う
```javascript
var ○○○ = {}; // オブジェクト宣言
var ○○○ = {プロパティ名:'値', プロパティ名:'値'}; // 宣言と同時にプロパティ定義
// 改行も可
var ○○○ = {
	プロパティ名:'値',
	プロパティ名:'値'
};
```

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

<b>配列</b> … no
```javascript
var ○○○ = []; // 配列宣言
var ○○○ = ['○○○', '○○○', '○○○']; // 配列宣言と同時に値を代入
var ○○○ = ['文字列', 10]; // 文字列と数値が混合してても問題なし

○○○[x]; // 配列 x番目の値を読み出す
○○○[x] = '○○○'; // 配列 x番目の値を書き換える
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

<b>console</b> … コンソール操作
```javascript
console.log('○○○'); // 文字列表示
console.log(○○○); // 英字、数字表示（シングルクオテーション必要なし）
console.log(○○○[x]); // 配列 x番目の値をコンソール表示
```
<br>

<b>use strict</b> … ルーズな動作を精査しエラーを吐く strictモード
```javascript
'use strict'; // <script>タグ内の1行目に記述
```
<br>
