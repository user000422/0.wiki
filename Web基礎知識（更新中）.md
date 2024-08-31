**HTTP（HyperText Transfer Protocol）**<br>
HTML文書や画像などを提供するWebサーバとテキストメッセージを送受信するためのプロトコル<br>

**HTTPS（HyperText Transfer Protocol Secure）**<br>
セキュリティを確保した通信経路上でHTTP通信を行う<br>
データを暗号化して送受信する `TLSプロトコル（SSLプロトコル）` を使用<br>
暗号化には認証局が発行した証明書が必要<br>

**SSL/TLS** … セキュリティを担保した通信を行うためのプロトコル<br>
`共通鍵暗号方式`と`公開鍵暗号方式`を組み合わせたハイブリッド方式<br>

**HTTPのリクエストメッセージ（メソッド）**<br>
`GET` `HEAD` `POST` `PUT` `OPTIONS` `DELETE` `TRACE` `CONNECT`<br>
最も利用されるメソッド `GET` と `POST`<br>
`GET` … リソースの要求<br>
`POST` … リソースの送信<br>
`PUT` … リソースの更新<br>
`HEAD` … リソースの要求<br>

**HTTPステータスコード** … リクエストの成功確認を示す数値<br>
**1xx** … 情報レスポンス<br>
100（Continue）… 現時点で問題なし、リクエストの継続が可能なことを示す<br>
**2xx** … 成功レスポンス（通常ブラウザに表示されない）<br>
200（OK）… リクエスト成功を示す<br>
**3xx** … リダイレクト<br>
301（Moved Permanently）… リクエストされたリソースが永遠に変更されたことを示す<br>
303（See Other）… 別のURIへの参照を促されることを示す<br>
**4xx** … クライアントエラー<br>
401（Unauthorrized）… 認証に失敗したことを示す<br>
403（Forbidden）… クライアントにアクセス権限がないことを示す<br>
404（Not Found）… リソースが見つからない<br>
**5xx** … サーバエラー<br>
500（Internal Server Error）… サーバ側で何らかのエラーが発生したことを示す<br>
503（Service Unavailable）… サーバがリクエストを処理をする準備ができていないことを示す<br>

<br>

**cookie**<br>
サイズ … 1つ4KB<br>
有効期限の設定必須（設定されていない場合はブラウザを閉じるタイミングで削除される）<br>
JavaScriptで設定可<br>
ブラウザ設定で無効化可<br>

| 項目 | 説明 |
| --- | --- 
| HttpOnly属性 | JavaScriptから読み書き禁止。 |
| Domain属性 | 指定することで複数ドメインでcookieの共有が可能になる。 |
| Secure属性 | HTTPS通信の場合にのみクッキーが送信されることを保証する。 |

<br>

**セッション** … Webサーバがブラウザ単位で状態を保持する仕組み<br>
Webサーバから送られてくる`セッションID`をブラウザの`HTTPクッキー`に保存する<br>

**デバイスアクセスAPI**<br>
**Geolocation API** … ユーザの位置情報を扱うAPI<br>
APIの使用にはユーザの許可が必要<br>
GPSのついていないPC等の端末でも、Wi-FiアクセスポイントやIPアドレスから位置情報の取得が可能<br>
**Device Orientation Event** … デバイスの方角や傾きが変化した時に発生するイベント<br>

**■オフライン・ストレージAPI**<br>
**Web Storage（Local Storage）** … `キー`と`値`の組み合わせでブラウザにデータを保存する仕組み。HTTPcookieより大きな容量のデータを保存できる。<br>
**Indexed Database API** … `キー`と`値`の組み合わせでブラウザにてデータベースとして利用可能にする仕組み。インデックス作成、トランザクション処理も可能。<br>
**Application cache** … マニフェストファイルをブラウザにキャッシュさせることでオフラインでのWebページ閲覧を可能にする仕組み。<br>
**Web Workers** … ブラウザでのスクリプト処理をバックグラウンドで実行する仕組み<br>
**Service Workers** … Webページとは別にバックグラウンドでスクリプトを実行できる環境<br>

**通信系API**<br>
**XMLHttpRequest** … JavaScriptでHTTP通信を実現するAPI Ajaxで使われる 画面遷移を伴わずHTTP通信を行う<br>
**WebSocket API** … JavaScriptでWebSocketプロトコル通信を実現するAPI 双方向通信を実現（ブラウザとサーバ間）<br>
**WebRTC** … リアルタイムコミュニケーションを実現する仕組み。ビデオチャット。カメラ、マイク機能。<br>

**■SPA（Single Page Applicaton）**<br>
HTMLファイルは1つでJavaScriptで動的に画面を変更する。従来は動作ごとにバックエンドがhtmlを切り替えていた<br>

**■入出力フォーマット（ファイル）**<br>
JSON … XMLに比べて軽量で多くの言語でサポートされている。<br>
csv … xxx<br>
XML … xxx<br>

<br>

# 認証
**■HTTP認証方法（2種類）**<br>
**Basic認証** … ユーザ名とパスワードを「:」で接続し、Base64でエンコードして送信（盗聴や改ざんが容易）<br>
Base64 … バイナリデータを印字可能文字に置き換える仕組み、変換後の文字列は64文字ごとに改行<br>
**Digest認証** … ユーザ名とパスワードをMD5でハッシュ化して送信（盗聴や改ざんを防ぐ）<br>

