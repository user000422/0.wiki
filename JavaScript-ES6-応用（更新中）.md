# Fetch
```javascript
// 一旦動いたものを張り付けただけ Laravel + blade + Javascript
    btn_login.addEventListener('click', function() {

        const email    = document.getElementById('email');    // メールアドレス
        const password = document.getElementById('password'); // パスワード

        fetch('/api/login', {
            method: "POST",
            body: JSON.stringify({
                email: email.value,
                password: password.value
            }),
            headers: {
                'Content-type': 'application/json'
            },
        })
        .then(response => {
            console.log(response);
            return response.json();
        })
        .then(data => {
            console.log(data['access_token']);
        });
    });
```
```javascript
// GET
const btn = document.getElementById('sample');
btn .addEventListener('click', function() {
  fetch("/api/search", {
    method: "GET",
    headers: {
      'Authorization': 'Bearer ' + accessTokenValue,
    },
  })
  .then(response => {
    console.log(response);
    return response.json();
  })
  .then(data => {
  });
}, false);
```

<br>

**子要素を全て削除**<br>
```javascript
while(parent.lastChild) {
  parent.removeChild(parent.lastChild);
}
```
<br>

**JSON（JavaScript Object Notation）**<br>
文字コードは`UTF-8`固定<br>
`XML`と比較しデータ量が少ない（軽い）<br>
文字列はダブルクォーテーション<br>
```json
{
  "id": 1,
  "name": "Taro"
}
```

**JSON配列**<br>
```json
{
  "sample": [
    {"id":1},
    {"name":"Taro"}
  ]
}
```
<br>

**AjaxでJSON取得処理** ※IE10以降<br>
非同期処理は処理順序に保証がないので、returnは頭を抱える<br>
`promise`と`fetch`はIEに対応していない<br>
`responseTypeプロパティ`の`json`はIEに対応していないので`responseTypeプロパティ`は使わないことに…<br>
```javascript
const url_json = './json/sample.json';

function getJson(url_json) {
  const XHR = new XMLHttpRequest();

  XHR.open('get', url_json);
  XHR.send();

  XHR.addEventListener('readystatechange', function() {
    if(XHR.readyState === 4 && XHR.status == 200) {
      const result = JSON.parse(XHR.response);
  }, false);
}
```
<br>

```javascript
confirm('ダイアログに表示させたい文字列'); // confirm メソッド
var ○○○ = confirm('xxx'); // 返り値用変数宣言 "OK"が押されると"true" , "キャンセル"が押されると"false"
```
<br>

**Cookieをブラウザコンソールで編集**
```javascript
document.cookie = 'sample_cookie=sample_value';
```
<br>

HTMLの`<script>`タグ内にHTMLコメントがある理由<br>
昔JavaScriptを理解できないブラウザが存在しておりそのなごり<br>
```js
<script>
<!--
-->
</script>
```
<br>

**開発中でのクロスドメイン制約回避**<br>
`chromeのショートカット作成` -> `ショートカットを右クリック` -> `プロパティ`<br>
下記をリンク先に入力（自分の環境に合わせたパス）<br>
`chrome.exe --allow-file-access-from-files --allow-file-access --allow-cross-origin-auth-prompt --disable-web-security --user-data-dir="C:\Users\xxxxx\AppData\Local\Google\Chrome\User Data"`<br>
このショートカットは開発中でのクロスドメイン制約回避用として使えるようになる<br>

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

**Window.open** … ウィンドウをポップアップ表示<br>
`fullscreen`オプションは、最大化ではなくフルスクリーン表示<br>

# submit後submit前の表示位置に戻る（キープ）
ローカルストレージを利用。<br>
検索後等。<br>

```javascript
    if (localStorage.getItem('scrollPosition')) {
        window.scrollTo(0, parseInt(localStorage.getItem('scrollPosition')));
        localStorage.removeItem('scrollPosition');
    }

    btnSearch.addEventListener('click', function() {
        // 現在表示位置をローカルストレージへ保存
        localStorage.setItem('scrollPosition', window.scrollY);
    });
```

