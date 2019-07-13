Googleで「 jQuery google API 」と検索<br>
3.x snippet: `<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.4.1/jquery.min.js"></script>`<br>

<b>疑問コーナー</b><br>
`$("div#touch")` ･･･ このような使い方を見かけたけどdivそのものという意味なのかな<br>
<br>

https://webupup.blogspot.com/2018/10/jquery.html
<br>

<b>操作</b>
```javascript
$('[name= ○○○ ]'); // name属性を指定（input等の）

$('指定先').text('テキスト名'); // テキストを変える

$('指定先').fadeOut('時間オプション'); // フェードアウトさせる

$('指定先').css('opacity', '0.5'); // 透明度操作

$('指定先').css('filter', 'drop-shadow( … )'); // shadow 追加

$('指定先').css('cursor', 'pointer'); // カーソルを矢印に変更

// placeholder 消去 & 設定（表示）
$('指定先').removeAttr('placeholder'); // 消去
$('指定先').attr('placeholder', 'ここに表示したいテキスト'); // 設定

$('指定先').val(''); // 入力欄のテキスト削除（ 文字無しの意 ）

$('指定先').mouseover(function(){
```
<br>

<b>イベント</b>
```javascript
$('指定先').click(function(){ … }); // 指定先 が クリック されたとき

$('指定先').hover(function(){ … }); // hover

$('指定先').focus(function(){ … }); // input に focus したとき

$('指定先').blur(function(){ … }); // input の focus が外れたとき

setTimeout(function(){ … },指定秒数); // 指定秒数後 に 実行

$(document).ready(function(){ … }); // ページ遷移後

// マウスオーバー
$('指定先').mouseover(function(){ … }); // マウスが乗ると
$('指定先').mouseout(function(){ … }); // マウスが離れると
```
<br>

<b>if</b>
```javascript
if($('指定先').prop('checked')){ … } // チェックボックスにチェックが入っていた場合
```
<br>


<h2>ページ遷移時要素をゆっくり表示</h2>

この例の対象は `<div class="○○○"></div>` です<br>
```javascript
/*  */
$('head').append(
	'<style type="text/css">.○○○{display:none;}</style>'
);
$(window).on("load",function() {
	$('.○○○').fadeIn(1000).css('display', 'block');
});
```
<br>

<h2>選択中のメニューの要素を変更</h2>

```javascript
/* 選択されたメニューの（URLに表示された文字列を参考にして） 背景色 を 変更 */
$(function(){
	/* 必須 */
	path = location.pathname

	/* URL に test.jsp の文字列が含まれていたら */
	if(path.match('test.jsp')){
		$('ul.footer-list li').eq(0).css('background', '#dcdcdc');
	}

	/* URL に red.jsp もしくは red.action の文字列が含まれていたら */
	if(path.match("red.jsp") || path.match("red.action")){
		$('ul.footer-list li').eq(1).css('background', '#dcdcdc');
	}
});
```
<br>

<h2>入力欄に入力されるまで submit ボタン封じ</h2>

同名のクラスを使うことが多いので `eq()` で差別化していく<br>
.cssおすすめ ･･･ "opacity" , "transition" , "filter:drop-shadow()"<br>
```jsp
<!--- jsp --->
<s:form action="">
	<s:textfield name="name" class="input" />
	<s:password name="password" class="input" />
	<s:submit value="完了" />
</s:form>
```
```javascript
/* javascript */
$(function(){
	/* class="input" の 1つ目 の 文字数が 0 かつ, class="input" の 2つ目 の 文字数が 0 の場合 */
	if($('.input').eq(0).val().length == 0
		&& $('.input').eq(1).val().length == 0){
		/* class="submit" を 押下不可に  */
		$('.submit').prop('disabled', true);
	}
	/* class="input" に これらのどれかの操作がされた時 */
	$('.input').on('keydown keyup keypress change', function(){
		/* class="input" の 1つ目 の 文字数が 1 より多いかつ, class="input" の 2つ目 の 文字数が 1 より多い*/
		if($('.input').eq(0).val().length >= 1
				&& $('.input').eq(1).val().length >= 1 ){
			/* class="submit" を 押下可能に */
			$('.submit').prop('disabled', false);
		}else{
			/* class="submit" を 押下不可に */
			$('.submit').prop('disabled', true);
		}
	});
});
```
<br>

<h2>入力欄への focus による label & placeholder 表示非表示 （レイアウトデザイン）</h2>

省略のため eq(0) のみ扱っています<br>
```jsp
<!--- jsp --->
<s:form action="">
	<ul>
		<li><label class="form_label">name</label></li>
		<li><s:textfield name="name" class="input" /></li>
		<li><label class="form_label">password</label></li>
		<li><s:password name="password" class="input" /></li>
	</ul>
	<s:submit value="完了" />
</s:form>
```
```css
/*--- css ---*/
li.list_label{ opacity:0; }
```
```javascript
/* javascript */
$(function(){
	/* class="input" の 1つ目 が focus されたとき */
	$('.input').eq(0).focus( function(){
		/* class="form_label" の opacity を 1 に 書き換える */
		$('.form_label').eq(0).animate({opacity: 1},{duration: 200});
		/* class="input" の 1つ目 の placeholder を 消去する */
		$('.input').eq(0).removeAttr('placeholder');
	});

	/* class="input" の 1つ目 から focus が 外れたとき */
	$('.input').eq(0).blur( function(){
		/* class="input" の 1つ目 の 文字数 が 0 と 等しい場合 */
		if($('.input').eq(0).val().length == 0){
			/* class="form_label" の opacity を 0 に 書き換える */
			$('.form_label').eq(0).animate({opacity: 0},{duration: 200});
			/* class="input" の placeholder を 再設定し表示する */
			$('.input').eq(0).attr('placeholder', '名前');
		}
	});
});
```