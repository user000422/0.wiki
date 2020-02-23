**confirm** … 確認ダイアログ<br>
```javascript
// xxx
```
<br>

**実行速度比較**<br>
```javascript
const startTime = performance.now(); // 開始時間
yourFunction(); // 計測する処理
const endTime = performance.now(); // 終了時間

console.log(endTime - startTime);
```
<br>

**全選択するチェックボックス**<br>
nameに同じ名前が…おかしいような？
```html
<!-- html -->
<input type="checkbox" id="all-check"> <!-- 全選択用チェックボックス -->
<input type="checkbox" name="chk"> <!-- 1つ目のチェックボックス -->
<input type="checkbox" name="chk"> <!-- 2つ目のチェックボックス -->
```
```javascript
// Javascript
// 改良の余地有 for of に
const ALL_CHECK_BOX = document.getElementById('all-check');

ALL_CHECK_BOX.onclick = function() {
  let all_check_flag = this.checked;
  let xxx = document.getElementsByName('chk');
  for(let i = 0; i < xxx.length; i++) {
      xxx[i].checked = allcheckflag;
  }
};
```
<br>

**HTMLタグの「デフォルト動作」をキャンセルさせる**<br>
aタグ … クリックされたら href で指定されているページへ遷移<br>
formタグ … action属性 で指定されているURLへ入力内容を送信しページ遷移<br>
```javascript
document.getElementById('○○○').onclick = function(event){
	event.preventDefault();
	// 処理内容
};
```
<br>

<b>Masonry</b> … レンガのように敷き詰めるライブラリ<br>
https://masonry.desandro.com/ -> `CDN`
```html
<!-- body終わり直前に配置 -->
<script src="https://unpkg.com/masonry-layout@4/dist/masonry.pkgd.js"></script>

<!-- ここで書き換え -->
<script>
	new Masonry('body', {
		itemSelector: '.item',  /* ボックス要素のセレクタ名 */
		columnWidth: 180, /* グリッド横幅 */
		gutter: 4 /* 左右のボックスとの間隔 */
	});
</script>
</body>
```
<br>
