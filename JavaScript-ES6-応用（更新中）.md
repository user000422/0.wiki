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

**Ajax（Asynchronous JavaScript XML）** … ブラウザとWebサーバ間で非同期通信を行う技術<br>
`XMLHttpRequest`というAPIを使い実現する<br>
処理結果は `Json` もしくは `xml` で応答<br>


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
