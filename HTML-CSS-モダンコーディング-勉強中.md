<b>発見した課題</b><br>
疑似要素（after等）を使いこなそう<br>
擬似クラスを知ろう<br>

HTML <要素名 属性="値">○○○</要素名><br>
CSS セレクタ{プロパティ:値;}<br>

要素名にスタイルを指定しない(h1等にスタイルを指定する場合はクラスを付けて指定する)<br>

<b>CSSセレクタにクラスを推奨する理由</b><br>
IDの成約 … 同じページ内では1つのIDを複数使えない<br>
詳細度の関係でIDをクラスで上書き出来ない<br>
IDをHTMLやJs用にしておくと管理が楽で保守性が上がる<br>

<b>CSSをリセット推奨する理由</b><br>
UAスタイルシートはブラウザ毎で異なり、期待している表示にならないことがあるため<br>

<b>繰り返しで表現できる背景画像の場合、画像が小さいほどデータを小さくできる</b>

<b>リスト要素を横並びにするには display: inline-block; (flexと要考察)</b><br>

<b>a要素の親要素がdivを囲める要素なら、a要素はdivを囲めるようになる(HTML5からの仕様)</b><br>

<b>CSSカウンタ</b> … カウンタを定義し、値を増やしたり表示したりできる<br>
1. カウンタの名前を決める<br>
2. カウンタの値を0に初期化 … counter-reset: カウンタ名;<br>
3. カウンタの値を表示する … content: counter(カウンタ名);<br>
4. カウンタの値を増加させる … counter-increment: カウンタ名;<br>

<b>画像には（画像のクラスには）あらかじめ高さを指定しておくことで読み込み遅延ズレを解消できる</b><br>
※あらかじめボックスモデルで画像のサイズが決まっている場合のみ<br>

<b>グレイスフルグラデーション</b> … ターゲットはモダンブラウザ、レガシーブラウザは表示レベルを落とす思想<br>
<b>プログレッシブエンハンスメント</b> … ターゲットはレガシーブラウザ、モダンブラウザは表示レベルを上げる思想<br>

backgroung-sizeプロパティはbackgroungプロパティ中で指定できるが、<br>
Android 4.3以前が対応してないため個別で記述する必要がある<br>

<b></b><br>

<b></b><br>

```css
/* te */
*, *::before, *::after {
	box-sizing: border-box;
}

/* te */
a:link, a:visited, a:hover, a:active {
	color: #d03c56;
	text-decoration: none;
}

/* safariでopacityのtransitionがちらつく現象対策(古かったらごめんなさい) */
body {
	-webkit-font-smoothing: antialiased;
}
```