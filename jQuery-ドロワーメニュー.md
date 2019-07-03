出典 : https://www.narugaro.com  「たった10行でできる！ドロワーメニューの作り方」<br>
<br>
押下で横から開く<br>
<br>
<b>ボタン画像のルール</b><br>
開くと閉じるを繋げた1枚の画像　例 … 左側:開く用 , 右側:閉じる用<br>
横幅は縦幅の2倍　例 … 横200px , 縦100px<br>

```html
<!--- html --->
<a class="btn"></a>
<div class="drawr">
<ul id="menu">
	<li><a href="#">メニュー1</a></li>
	<li><a href="#">メニュー2</a></li>
	<li><a href="#">メニュー3</a></li>
</ul>
</div>
```
```css
/* css */
.btn {
	background:transparent url(img/btn.png) no-repeat 0 0;
	display: block;
	width: 100px;
	height: 100px;
	position: absolute;
	top: 20px;
	right: 20px;
	cursor: pointer;
	z-index: 200;
}
.peke{
	background-position: -100px 0;  /* ボタン画像の×を引き出し指定（.btnのwidthと同じ大きさでマイナス） */
}
.drawr{
	display: none;
	background-color:rgba(0,0,0,0.6);
	position: absolute;
	top: 0; right: 0;
	width: 80%;  /* 開閉するエリアの横幅 */
	padding: 60px 0 20px 0px;
	z-index: 100;
}
#menu li{
	width: 100%;  /* li のエリア幅 */
}
#menu li a{
	display: block;
	padding: 50px 0px 50px 0px;
	margin-bottom:2px;  /* メニューごとの境界（下にmargin） */
} 
```
```javascript
// Javascript
$(function($) {
	WindowHeight = $(window).height();
	$('.drawr').css('height', WindowHeight); //メニューをwindowの高さいっぱいにする
	
	$(document).ready(function() {
		$('.btn').click(function(){ //クリックしたら
	if($('.drawr').is(":animated")){
		return false;
	}else{
		$('.drawr').animate({width:'toggle'}); //animateで表示・非表示
		$(this).toggleClass('peke'); //toggleでクラス追加・削除
	return false;
	}
		});
	});
  
	$(document).click(function(event) {
		if(!$(event.target).closest('.drawr').length) {
			$('.drawr').hide();
		}
	});
});
```