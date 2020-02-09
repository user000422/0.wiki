**非活性要素にCSSを指定（検証はまだしていない）**
```html
<!-- html -->
<input type="text" disabled>
```
```css
/* css */
input[type="text"]:disabled { /* 擬似クラス :disabled */
  background-color: #ccc;
}
```
<br>

<b>横並び（ display:table 式 ）</b>
```css
/* css */
.wrapper /* 親要素 */ {
  display: table;
  table-layout: fixed; /* 子要素幅均等 */
  width: 100%;
}
.box /* 子要素 */ {
  display: table-cell;
}
```
<br>

<b>1行内での要素2つの左寄せ右寄せ分離</b><br>
旧式はtable-cellでした<br>
```html
<!--- html --->
<div class="box">
	<div class="left"> ○○ </div>
	<div class="right"> ○○ </div>
</div>
```
```css
/*--- css ---*/
.box {
	display: flex;
	justify-content: space-between;
}
.left { text-align: left; }
.right { text-align: right; }
```
<br>

<b>固定ヘッダー</b>
```css
/* css */
header {
	position: fixed;
	top: 0;
	left: 0;
	z-index: 2;
}
○○○ { padding-top: ○○px; }
```
<br>

<b>画像マウスオーバー で テキスト表示</b><br>
出典 : http://phiary.me/css3-tips-image-hover-effect/#post-h2-id-0<br>
```html
<!-- html -->
<figure class="○○○" alt=" ここに表示する文字を入力 ">
	<img src="">
</figure>
```
```css
/* css */
figure.○○○ {
　　　　　　display: inline-block;
　　　　　　position: relative;
}
figure.○○○:hover img {
　　　　　　transition: 500ms;
　　　　　　display: block;
　　　　　　-webkit-filter: grayscale(100%) brightness(50%);　/* 新システムを使ってみる */
}
figure.○○○:hover:after {
　　　　　　content: attr(alt);　/* 対象の要素の属性（alt）をテキスト指定し表示する */
　　　　　　color: white;　/* 表示する文字の色 */
　　　　　　position: absolute;
　　　　　　top: 50%;
　　　　　　left: 50%;
　　　　　　transform: translate(-50%, -50%);
}
```
<br>

**リスト要素を横並びにするには display: inline-block; (flexと要考察)**<br>