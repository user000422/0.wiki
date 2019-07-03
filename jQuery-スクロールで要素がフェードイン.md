```html
<!--- html --->
<div class="○○○"> </div>
```
```css
/*--- css ---*/
.○○○{
	opacity:0.1;
	transform:translate(0,50px);
	transition:all 500ms;
}
.○○○.scrollin{
	opacity:1;
	transform:translate(0,0);
}
```
```javascript
// javascript
$(window).scroll(function(){
	$('.○○○ , .2つ以上の場合はココに').each(function(){
		var elemPos = $(this).offset().top,
		scroll = $(window).scrollTop(),
		windowHeight = $(window).height();

		if (scroll > elemPos - windowHeight + 100){
			$(this).addClass('scrollin');
		}
	});
});
```