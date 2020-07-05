aタグは `disabled` 属性を使えない<br>
`tabindex`属性を使い、値に負の整数を指定することで`TABキー`でフォーカスが当たるのを防ぐ<br>
```html
<a href="xxx" tabindex="-1"> xxx </a>
```
<br>

**誤植修正**<br>
```html
東日本大震災は<del>2010</del><ins>2011</ins>年に発生した。
```
<br>

**Google icon**<br>
https://material.io/tools/icons/?style=baseline
```html
<!--- head に 記述 --->
<link href="https://fonts.googleapis.com/icon?family=Material+Icons" rel="stylesheet">

<!-- 各種アイコン body に 記述 -->
<i class="material-icons">menu</i> <!-- ハンバーガー -->
<i class="material-icons">search</i> <!-- 虫眼鏡 -->
<i class="material-icons">clear</i> <!-- ばつ印 -->
<i class="material-icons">settings</i> <!-- 設定 -->
<i class="material-icons">create</i> <!-- えんぴつ -->
<i class="material-icons">arrow_back_ios</i> <!-- 矢（左向き） -->
<i class="material-icons">arrow_forward_ios</i> <!-- 矢（右向き） -->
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