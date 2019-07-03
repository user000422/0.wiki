```css
header { position:fixed; top:0; left:0; z-index:24; }
○○○○ { padding-top:○○px; }
```

<br>
<b>解説</b><br>
position … fixedで固定。<br>
topとleft … 基本0で。<br>
z-index … z軸調整。下の要素よりヘッダーのz軸の値が大きくないと隠れてしまう。<br>
<br>
padding-top … 直後の要素に被るのを阻止。ヘッダーの直後にくる要素にヘッダーの"height"の高さ分値を指定。<br>
<br>

<h2>footer 固定(実用A)</h2>
横並びのリスト、真ん中の要素だけ大きいメインボタン<br>

```html
<!--- html --->
<div class="footer_main_btn">
　<a href=""><img src="./img/○○.png"><p>○○○</p></a>
</div>

<footer>
　<ul class="○○">
　　<li><a href=""><img src="./img/○○.png"><p>○○○</p></a></li>
　　<li></li>
　　<li><a href=""><img src="./img/○○.png"><p>○○○</p></a></li>
　</ul>
</footer>
```

```css
/* css */
footer{
　width:100%;
　height: ○ px; /* 高さ 自由指定 */
　position:fixed; bottom:0; left:0; /* お馴染み固定用 */
　z-index:24; /* z軸調整 */
}
ul.○○{
　display:table; /* 必須 */
　table-layout:fixed; /* 必須 */
　width:100%;
　padding: 10px 0px 0px 0px; /* お好みで */
}
ul.○○ li{
　display:table-cell; /* 必須 */
}
ul.○○ li a{
　display:block; /* 必須 */
　height: ○ px ; /* footer の高さ分設定 */
}
ul.○○ li img{
　height: ○ px; /* footer の高さと相談し設定 */
}
ul.○○ li p{
　
}

.footer_main_btn{
　z-index:100; /* z軸調整（footerより上） */
　position:fixed; /* お馴染み固定用 */
　bottom:0; left:calc(50% - 15%); /* width の半分を右側に */
　width:30%; /* おおざっぱに設定 （例は3つリストなので 100%三等分の一つ 30%に） */
　padding: 10px 0px 0px 0px; /* お好みで */
}
.footer_main_btn a{
　/* 割愛 */
}
.footer_main_btn img{
　/* 割愛 */
}
```