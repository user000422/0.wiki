# 概要
リッチエディターです。

<br>

# 設定（Laravel vite）
`resources/js/tinyMCE.js`<br>
```js
// ↓ プラグインはimportで
import 'tinymce/plugins/table/index';

window.addEventListener('DOMContentLoaded', () => {
    tinymce.init({
        selector: '#tiny-editor', // 埋め込むtextareaのIDを設定
        menubar: false, // メニューバー
        width : 300, // 横幅
        plugins: ['table', 'link'],
    });
});
```
<br>

**■ツールバー一覧**<br>
https://www.tiny.cloud/docs/tinymce/latest/available-toolbar-buttons/<br>
<br>

**■ハマりポイント Laravel viteでプラグインが導入できない**<br>
importで導入することで対応可能。<br>

<br>

# テーブル
https://www.servicenow.com/docs/ja-JP/bundle/washingtondc-platform-administration/page/use/using-forms/reference/r_TinyMCEVersion4Editor.html<br>

<br>
