ES6ブラウザ対応 … https://kangax.github.io/compat-table/es6/<br>

直接HTMLに書く場合は `</body>` 直前に記述<br>
`<head>` 内に記述する場合は、CSSの `<link>` より後ろに記述<br>

<b>値</b> … 文字列はシングルクォーテーションが必要, 数字は不必要<br>

<b>DOM操作では、id属性を指定推奨</b> … classより速い<br>

<b>DOM操作</b> … HTMLを書き換える
```javascript
// ページ遷移時に動作させるwindowオブジェクトはES6から省略可

alert('○○○'); // アラート表示

document.getElementById('○○○') // ID属性の要素を取得
document.getElementById('○○○').textContent = '○○○'; // 指定ID属性のテキストを書き換える
document.getElementById('○○○').textContent = ○○○[x]; // 指定ID属性のテキストを配列 x番目の値で書き換える

// xxx = HTML出力用のテンプレート変数名 , HTML 出力
document.getElementById('○○○').innerHTML = xxx;

// イベント
document.getElementById('○○○').onclick = function(){ … }; // 指定ID属性が クリックされた場合

// HTMLタグの デフォルト動作 をキャンセルさせる
// aタグ … クリックされたら href で指定されているページへ遷移
// formタグ … action属性 で指定されているURLへ入力内容を送信しページ遷移
document.getElementById('○○○').onclick = function(event){
	event.preventDefault();
	// 処理内容
};

// classListプロパティ
document.getElementById('○○○').classList.add('クラス名'); // 取得要素にクラス名を追加
document.getElementById('○○○').classList.remove('クラス名'); // 取得要素からクラス名を削除
document.getElementById('○○○').classList.toggle('クラス名'); // 取得要素にクラス名があれば削除, なければ追加
document.getElementById('○○○').classList.containes('クラス名'); // 取得要素にクラス名があればtrue, なければfalse

// event.currentTarget イベント要素を取得
document.getElementById('○○○').onclick = function(event){
	event.currentTarget.classList.toggle('クラス名'); // 例で toggle 使用
};

// ○○○ … formタグのID属性
document.getElementById('○○○').onsubmit = function(){ … } // 指定 form 内 submit の ID属性 が クリックされた場合
document.getElementById('○○○').xxx.value // 指定 form 内 指定タグのname属性（xxx） の value を読み出す

// 2020_01 属性を正規表現で取得（古いかもしれないので要考察）
document.querySelectorAll('[id^=○○○]'); // id名が○○○と完全一致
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

// A B どちらの記述方法でも可
○○○.プロパティ名 // オブジェクト読み出し A
○○○['プロパティ名'] // オブジェクト読み出し B

○○○.プロパティ名 = '値'; // オブジェクト書き換え A
○○○['プロパティ名'] = '値'; // オブジェクト書き換え B

○○○.新プロパティ名 = '値'; // プロパティ新規追加 A
○○○['新プロパティ名'] = '値'; // プロパティ新規追加 B

// Date オブジェクト 時間操作
var ○○○ = new Date(); // 現在日時取得 変数に代入
var ○○○ = new Date(年, 月, 日, 時, 分, 秒, ミリ秒); // 取得日時指定（年と月のみ指定必須）
// Date メソッド
○○○.getFullYear(); // 年 を 取得
○○○.getMonth(); // 月 を 取得（1月 … 0）
○○○.getDate(); // 日 を 取得
○○○.getHours(); // 時 を 取得
○○○.getMinutes(); // 分 を 取得
○○○.getSeconds(); // 秒 を 取得
○○○.getMiliseconds(); // ミリ秒 を 取得
○○○.getDay(); // 曜日 を 取得（日曜日 … 0）
○○○.setFullYear(); // 年 を 書き換え
○○○.setMonth(); // 月 を 書き換え
○○○.setDate(); // 日 を 書き換え
○○○.setHours(); // 時 を 書き換え
○○○.setMinutes(); // 分 を 書き換え
○○○.setSeconds(); // 秒 を 書き換え

// substrメソッド … 文字列指定部分取り出し
○○○.substr(取り出す最初の文字のインデックス番号, 取り出す文字数)
○○○ = xxx.substr(取り出す最初の文字のインデックス番号, 取り出す文字数); // 取り出した文字列を代入

// Math オブジェクト
// Math メソッド
Math.abs(数値); // 絶対値 を 計算
Math.ceil(数値); // 小数点以下 を 切り上げ
Math.floor(数値); // 小数点以下 を 切り下げ
Math.round(数値); // 四捨五入して整数に
Math.max(数値1, 数値2); // 最大値 を 返す
Math.min(数値1, 数値2); // 最小値 を 返す
Math.pow(数値x, 数値y); // x の y 乗
Math.random(); // 0以上 1未満 の 乱数

○○○.length // 文字数取得

// += … 変数の値と追加する値が数字の場合加算
○○○ += 値; // 変数に値を追加する

// タイマー機能 時間間隔を空け、繰り返し実行する処理
const ○○○ = setInterval(function(){
	// 時間を空けて処理する内容
}, ミリ秒); // 1秒 = 1000

clearInterval(○○○); // タイマー機能（setInterval）を 止める
```

<b>var , let , const</b> … 変数
```javascript
// 1文字目に数字は不可 , @ は不可
var ○○○; // 変数宣言
○○○ = 値; // 変数に値を代入
var ○○○ = 値; // 変数宣言と代入同時処理
○○○ = 値; // 変数に代入された値を書き換える
var ○○○ = 10 + '%'; // 数値と文字列を連結し変数に代入（ 10% ）

// let 変数 … if文 , while文 処理内{ … }のみ有効な変数
let ○○○; // let変数宣言
let ○○○ = '値'; // let変数宣言と代入同時処理

// const 変数 … 定数（書き換え不可）
const ○○○ = '値'; // const変数宣言と代入同時処理
```
<br>

<b>配列</b>
```javascript
var ○○○ = []; // 配列宣言
var ○○○ = ['○○○', '○○○', '○○○']; // 配列宣言と同時に値を代入
var ○○○ = ['文字列', 10]; // 文字列と数値が混合してても問題なし

○○○[x]; // 配列 x番目の値を読み出す
○○○[x] = '○○○'; // 配列 x番目の値を書き換える

// 配列メソッド
○○○.push('○○○'); // 末尾に値を追加
○○○.pop(); // 末尾の値を削除
const xxx = ○○○.pop(); // 末尾の値を削除し、その値を変数へ代入
○○○.unshift(); // 先頭に値を追加
○○○.shift(); // 先頭の値を削除
const xxx = ○○○.shift(); // 先頭の値を削除し、その値を変数へ代入
○○○.concat(配列1, 配列2, …); // 引数で指定した配列を結合し 新しい配列を作成
○○○.toString(); // 配列のデータ全てを文字列にする

// forEach 基本構文 処理繰り返し
// date … 配列の値, index … index番号
○○○.forEach(function(date, index){
	// データに対して実行する処理内容
});
```
<br>

<b>if</b>
```javascript
confirm('ダイアログに表示させたい文字列'); // confirm メソッド
var ○○○ = confirm('xxx'); // 返り値用変数宣言 "OK"が押されると"true" , "キャンセル"が押されると"false"

// if（ falseの場合何もしなくてもよければ else以下は省略可 ）
if( 返り値用変数 ){
	// true の場合実行される処理
}else{
	// false の場合実行される処理
}

if(○○○ === 10){ … } // ○○○の値 が 10 と等しい場合
if(○○○ != ''){ … } // ○○○の値 が 存在しない場合
if(○○○ >= 1 && ○○○ < 10){ … } // ○○○の値 が 1以上 かつ 10より小さい場合
```
<br>

<b>while</b> … 条件が true になる限り繰り返し続ける
```javascript
// 基本構文
while(条件){
	// 処理内容
}

while(○○○ <= xxx.length){ … } // ○○○の文字数 が xxxの文字数以下の場合
```
<br>

<b>for of</b> … 配列データ繰り返し特化記述 ES6 から
```javascript
// 基本構文 ○○○ … データが保存される変数 , xxx … 対象配列変数
for(let ○○○ of xxx){
	// 処理内容
}
```

<b>function</b> … 呼び出されたら処理して値を返す
```javascript
// 基本構文 パラメータや, return を書かない記述方法もある
function ○○○(パラメータ){
	return 処理内容と返す値;
}

○○○(渡す値) // function 呼び出し

// function宣言と同時に変数に代入 定義前にこの変数が呼び出されるとエラー
const ○○○ = function(パラメータ){
	return 処理内容と返す値;
}

// function定義内で if文を使える
const ○○○ = function(パラメータ){
	if(条件){
		return 処理内容と返す値;
	}else{
		return 処理内容と返す値;
	}
}
```
<br>

<b>アロー式</b> … function 省略記述 ES6から
```javascript
// 基本構文 function を 省略可
const ○○○ = (パラメータ) => {
	return 処理内容と返す値;
}
// パラメータが1つのときは () を省略可
const ○○○ = パラメータ => {
	return 処理内容と返す値;
}

// 処理が1行で return を返す内容の場合 {} と return を省略可
// 例 内部if文を三項演算子にし それぞれの return を 1つにまとめる
const ○○○ = パラメータ => {
	return (条件)? trueの場合 : falseの場合 ;
}
// さらに上記の {} と return を省略し 1行にまとめる
const ○○○ = パラメータ => (条件)? trueの場合 : falseの場合 ;
```
<br>

<b>テンプレート文字列</b> … クォート内で改行可能な文字列
```javascript
var ○○○ = `te
st`; // バッククォートで囲む

// "${ 変数名もしくは数字 }" を使うことで 文字列連結で "+" を使う必要無し
var ○○○ = `test${ 変数名 }te
st : ${ 数字 }`;

// HTML 出力（例ではオブジェクトを使っています）
var ○○○ = `<tr>
	<td>${オブジェクト変数名.プロパティ名}</td>
	<td>${オブジェクト変数名.プロパティ名}</td>
</tr>`;
```
<br>

<b>console</b> … コンソール操作
```javascript
console.log('○○○'); // 値表示
console.log(○○○[x]); // 配列 x番目の値をコンソール表示
```
<br>

<b>use strict</b> … ルーズな動作を精査しエラーを吐く strictモード
```javascript
'use strict'; // <script>タグ内の1行目に記述
```
<br>

<b>Node.js</b> … javascript 実行環境<br>
https://node.js.org/ja/ -> `財団` -> `推奨版` -> ダウンロード<br>
コマンドプロンプトでインストール確認 -> ` node -v ` -> バージョンが表示されたらOK<br>

<b>Masonry</b> … レンガのように敷き詰めるライブラリ<br>
https://masonry.desandro.com/ -> `CDN`
```html
<!-- body終わり直前に配置 -->
<script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.js"></script>

<!-- ここで書き換え -->
<script>
	new Masonry('body', {
		itemSelector: '.item',  /* ボックス要素のセレクタ名 */
		columnWidth: 180, /* グリッド横幅 */
		gutter: 4 /* 左右のボックスとの間隔 */
	});
</script>
</body>
```
