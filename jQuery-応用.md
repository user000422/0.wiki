**jquery-ui.js（jQuery UI）… UIウィジェット作成支援**<br>
`$("#sample").resizable();` … 対象要素をリサイズ（縁をドラッグで）可能な要素にする<br>
```html
<!-- 基本型 -->
<script>
$(function () {
  $("#sample").resizable();
}
</script>
```
<br>

**jquery.layout.js（jQuery UI Layout Plug-in）… ページを分割しアプリケーション風に表示**<br>
画面を5分割にレイアウトするプラグイン（上、右、下、左、中）<br>
`class="ui-layout-center"` は必須<br>

```html
<!-- 基本型 -->
<script>
  var sampleLayout;
  $(document).ready(function() {
    sampleLayout = $('body').layout({
      // 内容
    }
  }
</script>
```
<br>

