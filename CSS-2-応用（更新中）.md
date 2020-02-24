**placeholder の縦中央揃え**<br>
```css
○○○::placeholder{
  position: relative;
  top: 0.1em;
}
```
<br>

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

**リスト要素を横並びにするには display: inline-block; (flexと要考察)**<br>

xx<br>
```css
/* te */
*, *::before, *::after {
	box-sizing: border-box;
}

/* te */
a:link, a:visited, a:hover, a:active {
	color: #d03c56;
	text-decoration: none;
}

/* safariでopacityのtransitionがちらつく現象対策(古かったらごめんなさい) */
body {
	-webkit-font-smoothing: antialiased;
}
```