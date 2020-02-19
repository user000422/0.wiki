**要件**<br>
visibility … ガタガタ動いたりtransitionを効かせるために<br>
改善点 … ボタン消えない方が良い（押し戻しが位置替えなくて楽<br>
改善点 … 左にスワイプしてドロワーメニューを閉じる（難しいか？<br>
タグをnavにしたほうがいい？<br>
```html
<!-- html -->
<i class="material-icons" id="drawer_menu_btn">menu</i> <!-- ドロワーメニューボタン -->

<div id="drawer_menu"> <!-- drawer_menu -->
  <!-- 内容はココ -->
</div>
<div id="drawer_overlay"></div> <!-- overlay -->
```

```css
/* css */
#drawer_menu {
  width: 70%;
  height: 100vh;
  position: fixed;
  top: 0;
  left: -70%;
  z-index: 3;
  background-color: #555;
  transition: 0.4s;
}
#drawer_overlay {
  display: none;
  width: 100%;
  height: 100vh;
  background-color: #000;
  opacity: 0.6;
  position: fixed;
  top: 0;
  z-index: 2; /* 基本位置より1つ上層 */
}
```

```javascript
// javascript
document.getElementById('drawer_menu_btn').onclick = function() {
  this.style.visibility ='hidden';
  document.getElementById('drawer_menu').style.left ='0%';
  document.getElementById('drawer_overlay').style.display = 'block';
}

document.getElementById('drawer_overlay').onclick = function() {
  document.getElementById('drawer_menu_btn').style.visibility ='visible';
  document.getElementById('drawer_menu').style.left ='-70%';
  this.style.display = 'none';
}
```