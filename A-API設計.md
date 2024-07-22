# 概要
**WebAPI** … HTTPプロトコルを利用して呼び出すAPI<br>

<br>

# 設計
**■エンドポイント**<br>
覚えやすくどんな機能なのかひとめで分かるURIであること。<br>
短いエンドポイントであること。`http://sample.jp/v1/search`<br>
よく使われる単語を選択することがとても重要。`users``items`<br>

【要確認】ネストがあるとレスポンス容量が増えてしまうので、無駄なネストを減らすようにレスポンスを設計する。<br>

<br>

# エラー
```
// twitter
{"erroes":[{"messages":"Bad Authentication data", "code":215}]}
```


<br>
