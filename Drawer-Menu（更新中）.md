**要件**<br>
改善点 … ボタン消えない方が良い（押し戻しが位置替えなくて楽<br>
改善点 … 左にスワイプしてドロワーメニューを閉じる（難しいか？<br>
タグをnavにしたほうがいい？<br>
```html
<!-- html -->
<i class="material-icons" id="drawer_menu_btn">menu</i> <!-- ドロワーメニューボタン -->

<div id="drawer-menu" class="drawer-menu">
<!-- 内容 -->
</div>
<div id="drawer-overlay" class="drawer-overlay"></div>
```

```css
/* css */
.drawer-menu {
  width: 70%;
  height: 100vh;
  background-color: #fff;
  position: fixed;
  top: 0;
  left: -70%;
  z-index: 3;
  transition: 0.4s;
}

.drawer-overlay {    
  width: 100%;
  height: 100vh;
  background-color: #000;
  opacity: 0.6;
  position: fixed;
  top: 0;
  z-index: 2;
  visibility: hidden;
  transition: 0.4s;
}
```

```javascript
// javascript
const DRAWER_BTN = document.getElementById('drawer-menu-btn');
const DRAWER_OVERLAY = document.getElementById('drawer-overlay');
const DRAWER_MENU = document.getElementById('drawer-menu');

// ドロワーメニューを開く
DRAWER_BTN.addEventListener('click', () => {
  DRAWER_BTN.style.visibility ='hidden';
  DRAWER_MENU.style.left ='0%';
  DRAWER_OVERLAY.style.visibility ='visible';
}, false);

// ドロワーメニューを閉じる
DRAWER_OVERLAY.addEventListener('click', () => {
  DRAWER_BTN.style.visibility ='visible';
  DRAWER_MENU.style.left ='-70%';
  DRAWER_OVERLAY.style.visibility ='hidden';
}, false);
```