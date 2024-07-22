# 概要
**WebAPI** … HTTPプロトコルを利用して呼び出すAPI<br>
【要確認】ネストがあるとレスポンス容量が増えてしまうので、無駄なネストを減らすようにレスポンスを設計する。<br>

<br>

# エンドポイント
覚えやすくどんな機能なのかひとめで分かるURIであること。<br>
短いエンドポイントであること。`http://sample.jp/v1/search`<br>
よく使われる単語を選択することがとても重要。`users``items`<br>

基本型
| 機能 | エンドポイント | メソッド |
| --- | --- | --- |
| ユーザ一覧取得 | /v1/users | GET |
| ユーザ一新規登録 | /v1/user | POST |
| 特定ユーザの情報取得 | /v1/user/:id | GET |
| ユーザ情報の更新 | /v1/user/:id | PUT |
| ユーザ情報の削除 | /v1/user/:id | DELETE |

<br>

# エラー
```
// twitter
{"erroes":[{"messages":"Bad Authentication data", "code":215}]}
```


<br>
