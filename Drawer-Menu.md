**要件**<br>
閉じる … 左にスライド、ボタンクリック、 オーバーレイ下層クリック<br>
```html
<!-- html -->
<i class="material-icons" id="drawer_menu_btn">menu</i> <!-- ドロワーメニューボタン -->
```

```css
/* css */
#drawer_menu {
  display: none;
}
```

```javascript
// javascript
document.getElementById('drawer_menu_btn').onclick = function() {
  let drawer_menu = document.getElementById('drawer_menu');
  let style = window.getComputedStyle(drawer_menu);
  if(style.display == 'none') {
    drawer_menu.style.display = 'block';
  }else{
    drawer_menu.style.display = 'none';
  }
}
```