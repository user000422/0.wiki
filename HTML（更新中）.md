**雛形（更新中）**
```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="utf-8">
  <meta http-equiv="X-UA-Compatible" content="IE=edge" />
  <meta name="viewport" content="width=device-width,initial-scale=1">
  <title>ここにタイトル</title>
  <link rel="stylesheet" href="○○○/○○○.css">
</head>
```
<br>

**<要素名 属性="値">○○○</要素名>**<br>

インデントはスペース2つ（タブは禁止）<br>

考察中 HTML上でディレクトリ指定をする場合は必ず最後に " / " をつけること<br>

a要素の親要素がdivを囲める要素なら、a要素はdivを囲めるようになる(HTML5からの仕様)<br>

JavaScriptファイルは `</body>` 直前に指定すること<br>
HTML内に直接JavaScriptを記述する場合はtype属性を省略可能<br>
```html
<body>
<script> xxx </script> <!-- type属性省略可 -->
 <!-- 省略 -->
<script src="○○○.js"></script> <!-- Jsファイル読み込み body直前に指定 -->
</body>
```
<br>

**クエリストリング**
```html
<!-- css更新の際に強制的にキャッシュを更新させるため( ? の後ろ自由 ) -->
<link rel="stylesheet" href=" パス及びファイル名.css?ver=1.00 ">
```
<br>

**placeholder**<br>
IE10以上でしか対応していないので、対策が必須（スクリプト埋め込む）
```html
<input type="text" placeholder="表示したいテキスト">

<!-- /body 直前に ブラウザ対策 --><script src="lib/placeholders.min.js"></script>
```
<br>

**リダイレクト（他ページへ転送、移動）**<br>
`<head>` 内に記述
```html
<meta http-equiv="refresh" content="3;URL=index.jsp"> <!-- 3 秒後に index.jsp へ遷移 -->
```
<br>

**URL正規化（SEO対策）**<br>
`<head>`内に必ずフルパスで記述<br>
```html
<link rel="canonical" href=" https://www.○○○.○○/ " /> <!-- 正規化URL -->
```
<br>

<b>アイコン設定</b><br>
`<head>`内に記述します<br>
icoはコチラで制作 https://ao-system.net/favicongenerator/<br>
`favicon.ico` , `apple-touch-icon.png`この2種類の画像を使います<br>
```html
<!-- 正規化URL -->
<link rel="icon" href="./favicon.ico" type="image/x-icon">
<link rel="apple-touch-icon" href="./apple-touch-icon.png" sizes="180x180">　
```
<br>

**要素**
```html
<!-- 最も重要な文書コンテンツ(ページ内で1つのみ使用可) -->
<main> ○○○ </main>

<!-- 日時を意味する要素 datetime 属性を使うことで機械に正確な時間を伝えることもできる -->
<time datetime="2019-01-01"> ○○○ </time>
```
<br>

**セクショニングコンテンツ** … `<article>` `<section>` `<aside>` `<nav>`<br>
セクショニングコンテンツ要素と見出し要素はセットで使用することが推奨されている<br>
```html
<nav> <!-- nav要素 リンクを含むナビゲーション（複数使用は非推奨） -->
  <ul>
    <!-- 割愛 -->
  </ul>
</nav>

<article> <!-- article要素 記事（新聞や雑誌の意）（一部分ではなく、記事の始終含める大枠）-->
  <section> <!-- section要素 記事の一部分（他のセクショニングコンテンツ以外という意で使うのが良い） -->
    <h2> 見出し2 </h2>
    <!-- 記事内容 -->
  </section>
</article>

<aside> <!-- aside要素 補足記事、補足内容、広告記事など -->
  <!-- 内容割愛 -->
</aside>
```
<br>

**強調要素**
```html
<h1>ページ内の見出し文字</h1> <!-- 見出し -->
<em>強調文字</em> <!-- 強調（斜体になったり） -->
<strong>重要文字</strong> <!-- 重要（emより上位） -->
<mark>目立たせる文字</mark> <!-- 目立たせる -->
<b>その他強調文字</b> <!-- 上記条件以外で強調したい文字 -->
```
<br>

**input** … typeが数種類存在する<br>
入力フィールド幅は `size="幅数値"` で変更可（要考察）<br>
```html
<input type="text"> <!-- 1行のテキスト入力フィールド -->

<input type="password"> <!-- パスワード用入力フィールド -->

<input type="search" name=""> <!-- 検索用入力フィールド -->

<!-- 日付選択（ブラウザ対策に難有り） -->
<!-- value … 入力欄の既定値 書式（ yyyy-mm-dd ） -->
<input type="date" value="2020-01-01">

<!-- 指定先へ遷移（ form のあるページとは相性悪い ） -->
<button onclick="location.href='./○○.html'"> ○○○ </button>

<!-- 直前のページへ戻る（ form のあるページとは相性悪い ） -->
<input type="button" onclick="history.back()" value="">
```
<br>

**label** … 要素と一体化
```html
<!-- 1パターン目 label要素で囲む -->
<label><input type="checkbox"> ラベルテキスト </label>

<!-- 2パターン目 label要素とidで関連付ける -->
<input type="checkbox" id="1">
<label for="1"> ラベルテキスト </label>
```
<br>

**table**<br>
`border="1"` で枠線表示、`border=""` で枠線非表示（1か空の二択）<br>
`<th>`要素に`rowspan="0"`を指定すると、そのセル以降のセルが1つのセルとしてまとまる<br>
`<caption>`要素は `<table>`要素の開始タグ直後に記述しなければならない<br>
```html
<table>
  <caption> テーブル見出し </caption>
  <tr>
    <th></th>
    <td></td>
  </tr>
</table>
```
<br>

aタグは `disabled` 属性を使えない<br>
`tabindex`属性を使い、値に負の整数を指定することで`TABキー`でフォーカスが当たるのを防ぐ<br>
```html
<a href="xxx" tabindex="-1"> xxx </a>
```
<br>

<b>Google icon</b><br>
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
```
<br>

**コピーライト（雛形）**<br>
3つ必須記述 … `コピーライトマーク` 、 `日付`  、 `著作者名`
```html
<footer>
  <small> &copy; 2020 html </small>
</footer>
```
<br>

**アイコンフォント** … Webページ中で表示するアイコン<br>
ベクターファイルなのでジャギーが出ない<br>
画像ではなくフォントなので、細かい変更点に簡単に対応できる（CSSで編集可）<br>
サーバへのリクエスト負担が少ない<br>

**ダミーテキスト** … 文章が未決定の箇所に挿入するテキスト<br>
Lorem ipsum dolor sit amer, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. <br>

