idだと一意のものしかもってこれない<br>

```html
    <input type="checkbox" id="allcheck" onclick="allcheck();">
    <label for="allcheck">一括選択</label>
    <br>
    <input type="checkbox" id="inner_check" name="inner_check">
    <label for="inner_check">ポーション</label>
    <input type="checkbox" id="inner_check" name="inner_check">
    <label for="inner_check">ハイポーション</label>
    <input type="checkbox" id="inner_check" name="inner_check">
    <label for="inner_check">エリクサー</label>
```
<br>

```javascript
function allcheck(){
    var allcheckflag = document.getElementById('allcheck').checked;
    for(let i=0; i<document.getElementsByName('inner_check').length; i++){
        document.getElementsByName('inner_check')[i].checked = allcheckflag;
    }
}
```