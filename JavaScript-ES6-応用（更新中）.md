**全選択するチェックボックス**
```html
<!-- html -->
<input type="checkbox" id="allchk" onclick="allcheck();"> <!-- 全選択用チェックボックス -->
<input type="checkbox" name="chk"> <!-- 1つ目のチェックボックス -->
<input type="checkbox" name="chk"> <!-- 2つ目のチェックボックス -->
```
```javascript
// Javascript
// 改良の余地有 for of に
function allcheck(){
  let allcheckflag = document.getElementById('allchk').checked;
  let xxx = document.getElementsByName('chk');
  for(let i = 0; i < xxx.length; i++){
      xxx[i].checked = allcheckflag;
  }
}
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
