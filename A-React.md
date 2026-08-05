# 概要
フロントエンドUI構築用JavaScriptライブラリ。<br>
2019年（React16.8） `Hooks`の導入にりコードの記述が簡潔になり学習ハードルが下がった。<br>
前はクラスベースが主流だったがフックベース主流になった。<br>
Webページをコンポーネントという小さな部品に分けて管理する。小さな部品を組み立てる。<br>
ページ全体をリロードせずに必要な部分だけ更新するのでページの動作がスムーズになります。<br>
コードの再利用性が高い。<br>

参考書: モダンJavaScriptの基本から始める React実践の教科書<br>

| ver | releas |
| --- | --- |
| 17 | 2020/10 |
| 18 | 2022/03 |
| 19 | ? 2025年1月 安定版になりました。 |

**■vs Vue**<br>
処理速度がVueより速い。<br>
学習コストがVueより高い。<br>
TypeScriptと相性が良いのはReact。Vueより相性が良い。<br>

動的なページにおすすめ。静的なページには向かない。<br>

Webデザイナーよりバックエンドエンジニア向け。<br>
Reactは段階的に導入することが可能である。<br>
小規模のみ導入や大規模に導入することが可能である。<br>

軸となるキーワード「SPA（Single Page Application）」<br>

・ファンクション（関数）コンポーネント<br>
関数コンポーネントの使用が推奨される傾向にあります。<br>
簡潔で軽量なため、最近のReact開発では主に使われます。<br>
簡潔で理解しやすく、フックを使用することで強力な機能をシンプルな形で提供できる。<br>
stateやライフサイクルを持たないコンポーネントです。← 要確認<br>

数年前までは「Create React App」が主流であったが、2023年にサポートが終了したため今は「Vite」が主流。<br>


React Hooks<br>
コンポーネントに機能を追加するための仕組みです。<br>
useState - 画面の状態を管理<br>
useEffect - 外部との連携を管理<br>

<br>

## 環境構築
```shell
# Viteの導入
npm create vite@latest sample-project -- --template react-ts

cd sample-project

npm install # 依存関係をインストール

npm run dev # サーバの起動
```

<br>

## ディレクトリ構成
おすすめ https://zenn.dev/nosuke15/articles/2ea7884fd41cc3<br>

| ディレクトリ | 詳細 |
| --- | --- |
| src/components | コンポーネント 下位にサブディレクトリを作成することが多い |
| src/utils | |
| src/hooks | |
| src/pages | |

<br>

## TSX（JSX）
TypeScriptの中にHTMLのような記述を埋め込むことができます。<br>
TSXはブラウザが直接理解できないため、ビルド時にJavaScriptに変換されます。<br>

```TypeScript
// src/Sample.tsx

function CallHello() {
  return <div>Hello!</div>
}

// 関数コンポーネント
function Sample() {
  return (
    <>
      {/* class属性 */}
      <div className="sample"></div>

      {/* コンポーネント呼び出し */}
      <CallHello />
    </>
  );
}

export default Sample
```

<br>

## エントリーポイント（src/main.tsx）

```TypeScript
```

<br>

## React Router
React製のSPAで非常に一般的なルーティングライブラリです。<br>
React本体には画面とURLを対応させる機能がないため、その部分を担当します。<br>
URLに応じて、表示するReactコンポーネントを切り替える仕組みです。<br>

```shell
# インストール
npm install react-router
```

```TypeScript
// App.tsx

// ルート定義
function App() {
  return (
    <Routes>
      <Route path="/" element={<Home />} />
      <Route path="/users" element={<Users />} />
      <Route path="*" element={<NotFound />} />
    </Routes>
  );
}
```

<br>

## useState
Reactの関数コンポーネントで使われる代表的なAPIの1つで、シンプルかつ便利。<br>
状態とはコンポーネントのレンダリング間で保持され、変更することで再レンダリングが起きるような値のことを指します。<br>
ReactのuseStateについて丁寧に理解する https://qiita.com/k8o/items/c16a8daf03acdbd6c911<br>
```TypeScript

```

<br>

# On Laravel

**■ディレクトリ構成（例）**<br>
`app.js`<br>
`resources/js/components`<br>
`resources/js/pages`<br>
`resources/js/services`<br>
`resources/js/store`<br>

<br>
