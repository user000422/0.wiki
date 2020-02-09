<b>発見した課題</b><br>
疑似要素（after等）を使いこなそう<br>
擬似クラスを知ろう<br>
Saas 等（CSSプリプロセッサ）で、効率の良いシングルクラス記述を<br>

CSS セレクタ{プロパティ:値;}<br>

<b>リスト要素を横並びにするには display: inline-block; (flexと要考察)</b><br>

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

<b>ゴーストボタン</b> … 背景が透明か半透明で、枠線と文字のみが浮き上がっているようにみえるボタン<br>

<b></b><br>

<b>CSSスプライト</b> … 複数の画像を結合して1つにし、ずらして使い回すことでサーバへのリクエスト負担を減らす<br>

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