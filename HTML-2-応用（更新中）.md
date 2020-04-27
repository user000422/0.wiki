aタグは `disabled` 属性を使えない<br>
`tabindex`属性を使い、値に負の整数を指定することで`TABキー`でフォーカスが当たるのを防ぐ<br>
```html
<a href="xxx" tabindex="-1"> xxx </a>
```
<br>

**アイコンフォント** … Webページ中で表示するアイコン<br>
ベクターファイルなのでジャギーが出ない<br>
画像ではなくフォントなので、細かい変更点に簡単に対応できる（CSSで編集可）<br>
サーバへのリクエスト負担が少ない<br>

**アイコン設定**<br>
`<head>`内に記述します<br>
icoはコチラで制作 https://ao-system.net/favicongenerator/<br>
`favicon.ico` , `apple-touch-icon.png`この2種類の画像を使います<br>
```html
<!-- 正規化URL -->
<link rel="icon" href="./favicon.ico" type="image/x-icon">
<link rel="apple-touch-icon" href="./apple-touch-icon.png" sizes="180x180">　
```
<br>

**コピーライト（雛形）** … `コピーライトマーク` 、 `日付`  、 `著作者名` の3つ推奨
```html
<footer>
  <small> &copy; 2020 html </small>
</footer>
```
<br>

**ダミーテキスト** … 文章が未決定の箇所に挿入するテキスト<br>
Lorem ipsum dolor sit amer, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. <br>