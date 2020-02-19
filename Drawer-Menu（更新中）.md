**要件**<br>
visibility … ガタガタ動いたりtransitionを効かせるために<br>
改善点 … ボタン消えない方が良い（押し戻しが位置替えなくて楽<br>
改善点 … 左にスワイプしてドロワーメニューを閉じる（難しいか？<br>
タグをnavにしたほうがいい？<br>
```html
<!-- html -->
<i class="material-icons" id="drawer_menu_btn">menu</i> <!-- ドロワーメニューボタン -->

<div id="drawer_menu" class="drawer_box"> <!-- drawer_menu -->
  <!-- 内容はココ -->
</div>
<div id="drawer_overlay"></div> <!-- overlay -->
```

```css
/* css */
.drawer_box {
  visibility: hidden;
  transition: all 0.4s;
  width: 0%;
  height: 100vh;
  position: fixed;
  top: 0;
  left: 0;
  z-index: 3; /* overlayより1つ上層 */
}
.drawer_animation {
  visibility: visible;
  width: 70%;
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
  document.getElementById('drawer_menu').classList.add('drawer_animation');
  document.getElementById('drawer_overlay').style.display = 'block';
}

document.getElementById('drawer_overlay').onclick = function() {
  document.getElementById('drawer_menu_btn').style.visibility ='visible';
  document.getElementById('drawer_menu').classList.remove('drawer_animation');
  this.style.display = 'none';
}
```