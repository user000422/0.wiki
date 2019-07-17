<b>雛形</b>
```css
@charset "UTF-8";
@import url('https://fonts.googleapis.com/css?family=Noto+Sans+JP|Roboto:400,700&display=swap');
html,body,div,span,section,h1,h2,h3,h4,p,a,span,button,ul,li,nav,figure,header,footer
{margin:0; padding:0; border:0; font:inherit; vertical-align:baseline; font-size:100%; outline:0;}
body{line-height:1; font-family:'Noto Sans JP', 'Roboto', sans-serif;}
a{text-decoration:none;}
ul{list-style:none;}
table{border-collapse:collapse; border-spacing:0;}
header,footer,menu,nav,section{display:block;}
input{margin:0; padding:0; box-sizing:border-box;}
input:focus{outline:0;}

/* 記述省略 input:focus -> :focus */
/* img に 全てのリセットかける 最低限 border:0; は必須 */
/* table,thead,tbody,tr,th,td
{margin:0; padding:0; border:0; font:inherit; vertical-align:baseline; font-size:100%; outline:0; box-sizing:border-box; } */
/* font:inherit; デフォルトのフォント成形を解除 */
/* a に color: inherit; で colorを解除 */
/* a に display: block; やはり欲しい */
/* form は デフォルトで margin & padding 指定されているか調査必要 */

/* 完成予定 */
@charset "UTF-8";
@import url('https://fonts.googleapis.com/css?family=Noto+Sans+JP|Roboto:400,700&display=swap');
html, body, ul
{ margin: 0; padding: 0; }
html { font-size: 62.5%; }
body { font-size: 1.6em; line-height: 1; font-family: 'Noto Sans JP', 'Roboto', sans-serif; }
a { vertical-align: baseline; background: transparent; text-decoration: none; color: inherit; }
ul { list-style: none; }
table { border-collapse: collapse; border-spacing: 0; }
```
<br>

<b>メディアクエリ</b>
```css
@media screen and (min-width: 480px) { … } /*--- スマホ縦 ---*/
@media screen and (min-width: 896px) { … } /*--- スマホ横 ---*/
@media screen and (min-width: 1024px) { … } /*--- タブレット縦 ---*/
```
<br>

<b>複数に付与</b>
```css
.test1, .test2, .test3{ … }

.test1.test2{ … } /* 半角で複数指定している class を 指定 */
```
<br>

<b>id名, class名 使わずに指定する名前</b>
```css
form { … }
ul { … }
li { … }
input { … } /* input全般 */
input[type="text"] { … } /* text入力欄 */
input[type="password"] { … } /* password入力欄 */
input[type="checkbox"] { … } /* checkbox */
input[type="submit"] { … } /* submitボタン */
button[type="button"] { … } /* buttonボタン */
input[type="○○○"][value="○○○"] { … } /* value指定 */
::placeholder { … } /* placeholder */
input:focus { … } /* focus */
```
<br>

<b>番数指定</b>
```css
li:nth-child(3){ … } /* 3番目 */
li:last-child{ … } /* 最後 */
li:nth-child(n+4){ … } /* 4番目以降全てに適応 */
li:nth-child(odd){ … } /* 奇数 */
li:nth-child(even){ … } /* 偶数 */
```
<br>

<b>説明</b>
```css
height: 100vh; /* 縦幅100% */
letter-spacing: 0.1em ; /* 文字幅（ em ･･･ 相対比率（ おすすめ 0.05 - 0.1 ））*/
transition: 0.2s ; /* 表示時間操作（ 0.2 秒後表示 ）*/
position:fixed; top:0; left:0; /*  */
text-indent: -9999px; /* input, submit 等の value文字を消去する */
background: rgba(255,0,0,0); /* 背景色透明 */
caret-color: #fff; /* 入力欄の縦棒（キャレット）の色設定 */

/* 背景画像指定 背景色 横 縦 繰り返し無し */
background: url('../img/○○○.png') #FFF center center no-repeat;

/*--- グラデーション（ 方向, 色A, 色B ） ---*/
/*--- 0deg（ 下から上 ）, 90deg（ 左から右 ）, 180deg（ 上から下 ）---*/
background: linear-gradient(225deg, #fff, #eee);

/*--- ポインター ---*/
cursor: pointer; /*--- 手 ---*/
cursor: default; /*--- 矢印 ---*/
```

<b>opacity と RGBa の使い分け</b><br>
<b>opacity</b> … color , background 両方に影響<br>
<b>rgba</b> … background のみに影響<br>
画像の透明度を変更するのに適しているのは 「 opacity 」<br>
<br>

<b>flexbox</b>
```css
display: flex;
justify-content: center; /* 左右中央寄せ */
align-items: center; /* 上下中央寄せ */
```
<br>

<b>grid</b>
```css
display: grid;
```
<br>

<b>shadow</b><br>
<b>px px px px</b>　水平方向の距離, 垂直方向の距離, ぼかし距離, 広がり距離<br>
<b>rgba( 0, 0, 0, 0.5 )</b>　色, 透明度<br>
```css
/*--- box-shadow ---*/
box-shadow: 10px 10px 10px 10px rgba(0,0,0,0.5);

/*--- filter:drop-shadow ( PNG 対応 ) ---*/
filter:drop-shadow(3px 3px 5px rgba(0,0,0,0.1));
```
<br>

<b>placeholder の縦中央揃え</b><br>
```css
○○○::placeholder{
	position: relative;
	top: 0.1em;
}
```

<h2>div 要素の範囲全体に a 要素のリンク範囲を設定</h2>

```html
<!--- html --->
<div class="○○○">
　<a href=""></a>
</div>
```

```css
/*--- css ---*/
.○○○ {
	position: relative;
	width: 100%; /*--- 変更可 ---*/
}
.○○○ a {
	display: block;
	position: absolute;
	top: 0; left: 0;
	width: 100%; height: 100%;
}
```
<br>

<h2>1行内での要素2つの左寄せ右寄せ分離</h2>

ブロック要素だったら text-align の代わりに width: ○%<br>
```html
<!--- html --->
<div class="box">
	<div class="left"> ○○ </div>
	<div class="right"> ○○ </div>
</div>
```
```css
/*--- css ---*/
.box{
	width: 100%;
	display: table;
}
.left{
	display: table-cell;
	text-align: left;
}
.right{
	display: table-cell;
	text-align: right;
}
```
<br>

<h2>宛先フォーム等の縦並び横並び混合</h2>

HTML の ul li を 複数設定する
```html
<!--- html --->
<ul class="○○○"> <!--- 縦並びの入力フォーム用 --->
　<li><ul class="×××"> <!--- 横並びの入力フォーム用 --->
　　<li></li>
　　<li></li>
　</li></ul> <!--- / 横並びの入力フォーム用 --->
　<li></li>
</ul>
```
```css
/*--- css ---*/
ul.○○○{}
ul.○○○ li{}

/*--- 綺麗な隙間のつくり方を紹介 ---*/
ul.×××{
　display: table;
　table-layout: fixed;
}
ul.××× li{
　display: table-cell;
　padding: 0px 10px 0px 10px; /*--- 隙間サイズ ---*/
}
ul.××× li:first-child{padding-left: 0px;} /*--- 両端に出来る隙間を消去 ---*/
ul.××× li:last-child{padding-right: 0px;} /*--- 両端に出来る隙間を消去 ---*/
```

<h2>検索フォーム（修正の余地あり）</h2>

左右のpaddingは合わせる<br>
```html
<!--- html --->
<div class=" box ">
	<ul>
		<li class="left"><s:textfield name="" /></li>
		<li class="right"><s:submit value="" onclick="" /></li>
	</ul>
</div>
```
```css
/* css */
.box{ display: flex; }
ul{
	display: flex;
	align-items: center;
}
li.left{ width: 80%; }
li.right{ width: 20%; }
input[type="submit"]{
	text-indent: -9999px;
	background:url('../img/○○○.png') no-repeat center;
	background-size: auto 100%;
}
```