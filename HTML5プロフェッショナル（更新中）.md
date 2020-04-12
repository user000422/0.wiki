

`<main>` … メインコンテンツ（他ページで共有するコンテンツは入れないこと）<br>
IE（最新バージョンも含む）に対応させるには `<main role="main">` と記述する必要がある<br>

`<address>` … 問い合わせ先情報（著作権情報は入れてはいけない）<br>

`<a>`<br>
`<a href="/">` … リンク<br>
`<a href="/" target="_blank">` … リンク先表示方法を指定（"_blank"は別タブで表示）<br>

`<sup>` … 上付き文字（べき乗など）<br>
`<sub>` … 下付き文字（化学式記号など）<br>

HTML5では、width属性とheight属性の値を「%」で指定することはできない<br>

`<img>` … 奥が深すぎるため割愛<br>

`<picture>` … 画像の条件による候補指定特化要素<br>
`<img>`要素は最下部に記述すること（sourceが効かなくなるため）<br>
CSSでメディアクエリを使うレスポンシブ対応より表示速度が早い<br>
```html
<picture>
  <source media="(min-width: 50em)" srcset=".jpg"> <!-- デバイス幅が50em以下の場合この画像を表示 -->
  <img src="" alt=""> <!-- 基本はこの画像を表示 -->
</picture>
```
<br>

**label** … 要素と一体化
```html
<!-- 1パターン目 label要素で囲む -->
<label><input type="checkbox"> ラベルテキスト</label>

<!-- 2パターン目 label要素とidで関連付ける -->
<input type="checkbox" id="1">
<label for="1"> ラベルテキスト </label>
```
<br>

**table**<br>
`border="1"` で枠線表示、`border=""` で枠線非表示（1か空の二択）<br>
`<th>`要素に`rowspan="0"`を指定すると、そのセル以降のセルが1つのセルとしてまとまる<br>

**figure** … 図、図表、挿絵などのコンテンツを囲む<br>
`<figcaption>` … figure要素で示すキャプション<br>

**details** … 詳細情報を開いたり閉じたりする要素<br>
`open`属性を指定すると最初から詳細情報が開いた状態になる<br>
```html
<details open>
  <summary> 詳細情報の見出し </summary> <!-- summary属性は先頭にしか配置できない -->
  <p> 詳細情報A </p>
</details>
```
<br>

