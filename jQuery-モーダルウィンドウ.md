引用 : https://sole-color-blog.com/blog/707/<br>
旧 : https://www.tam-tam.co.jp/tipsnote/html_css/post8031.html<br>

<b>ポイント</b><br>
開く対象のidを open用のaタグのhrefで指定<br>

```html
<!--- html --->
<a href=" #○○○○ " class=" open "> clickOpen </a>

<div class="modal" id="○○○○">
　<div class="overlay"></div>
　<a class="close"> clickClose </a>
</div>
```

```css
/*--- css ---*/

```

```Javascript
// Javascript
$(function(){

	$('.open').click(function(){

		var navClass = $(this).attr('class'),
		href = $(this).attr('href');

		$(href).fadeIn();
		$(this).addClass('open');
		return false;

	});

	$('.close').click(function(){

		$(this).parents('.modal').fadeOut();
		$('.open').removeClass('open');
		return false;
	});

});
```