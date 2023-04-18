**■Oracle Silver**<br>
1章アーキテクチャ…SGA、PGA、REDO、初期化パラメータ<br>
2章各種ツール…DBCA、SQLPLUS、DEV、EMEXPRESS<br>
Oracle Silver 再受験無料 5月31日まで https://www.oracle.com/jp/education/news-172121-ja.html#20230301-1<br>

**■応用情報過去問道場（掲示板**<br>
https://www.ap-siken.com/apbbs.php<br>
（回答）社内SE : https://syanaise-soudan.com/2023r05ap-answer-spring/#<br>
システム監査 設問3）ウ 設問4）ア（自動統制）設問5 g）在庫データ<br>
情報セキュリティ ネットワークから切り離す<br>
午前 52問 アが正解<br>


■
https://www.saisoncard.co.jp/credictionary/bussinesscard/soho-tax-payment.html

**■正規**<br>
` sample@sample0588.onmicrosoft.com `<br>
`ClientID : 56f52416-4163-4506-8163-bbfdfb8cae7d`<br>
`Tenant : ae1e091e-60ca-4837-821b-60bb28273207`<br>


**■アカウント**<br>
https://www.microsoft.com/ja-jp/microsoft-365/enterprise/office-365-e3?activetab=pivot:overviewtab<br>

**■APIアクセス許可**<br>
AuditLog.Read.All<br>
Directory.Read.All<br>
Mail.ReadBasic（委任）<br>
Mail.ReadBasic.All<br>
User.Read（委任）<br>
User.Read.All（委任）<br>

**■工数見積指南**<br>
・導入予定のライブラリは環境に適合しているか（バージョンによってインストール不可）<br>
・設計書、DBテーブル定義書は更新されているか、存在しているか<br>
・画面数で考える（ファンクションポイント法）<br>
・xxx<br>

Java, C#<br>
JavaScript ( Node.js ・ React)<br>
Javascriptに関しては、フロントエンド用と割り切って勉強するのがいい<br>
Node.js（バックエンド）用としての勉強の優先度は落とす<br>

CaschBusting ブラウザキャッシュ対策<br>

`企画構想` -> `基本設計` -> `詳細設計（入出力・EDP）` -> `プログラミング` -> `テスト`<br>
**単体テスト** … ソースではなく、設計書から仕様書を作成すること。ソースは見るな。

**コントロールパネル出し方**<br>
`Winキー（右クリックじゃない）` -> `Windowsシステムツール` -> `コントロールパネル`<br>

VScode<br>
複数行インデント … `ctrl` + `]`<br>

**FFFTP**<br>
`Shift`押しながらキー押下で、現ディレクトリ内のそのキーから始まるファイル名の位置まで移動<br>

**リモート先のリモート先でwindowsパスワードを変える方法**<br>
最終リモート先の画面を最小化し、手前のリモート環境でスクリーンボードを起動し「ctrl」+「alt」+「end」<br>

フィールド変数へのアクセスは`this`を使うこと（ローカル変数と混ざらないようにするため）<br>
コマンドからJavaを実行<br>

**シーケンス**<br>
nextval > CURRVAL > nextval と三段階行わないとだめみたい<br>
```sql
SELECT シーケンス名.CURRVAL FROM DUAL; // 現在の値を取得
SELECT シーケンス名.nextval FROM DUAL; // 次の値を得る。
```
<br>

プロジェクト用のテーブル定義書のみを集めたブックを作る<br>
開発リソース用シートを作成すると便利。パス、ファイル名、画面名、機能名などの<br>

業務知識を叩き込むのは有用。お客様とスムーズなやり取り、信頼を得る。
<br>


『現代思想の教科書』112頁～117頁

■文化の概念
https://docs.microsoft.com/ja-jp/azure/active-directory/develop/scenario-daemon-acquire-token?tabs=python<br>
https://dev.classmethod.jp/articles/microsoft-graph-python/<br>
https://docs.microsoft.com/ja-jp/graph/api/message-get?view=graph-rest-1.0&tabs=http<br>

```python
import json
import requests
import msal
import traceback

CLIENT_ID = '56f52416-4163-4506-8163-bbfdfb8cae7d'
CLIENT_SECRET = '---'
TENANT_ID = 'ae1e091e-60ca-4837-821b-60bb28273207'
AUTHORITY = 'https://login.microsoftonline.com/' + TENANT_ID
SCOPE = ["https://graph.microsoft.com/.default"]
GRAPH_URL = 'https://graph.microsoft.com'

# xxx
app = msal.ConfidentialClientApplication(
    CLIENT_ID,
    authority=AUTHORITY,
    client_credential=CLIENT_SECRET
)

# クライアント（アクセス）トークン取得
CLIENT_TOKEN = app.acquire_token_for_client(SCOPE)

# HTTP HEADER
http_headers = {
    'Authorization': 'Bearer ' + CLIENT_TOKEN['access_token'],
    'Accept': 'application/json',
    'Content-Type': 'application/json'}

# USER OBJECT ID
USER_OBJECT_ID = '6c4c6d57-e784-4160-acf2-b0b512aa233d'

# END POINT
END_POINT = GRAPH_URL + '/v1.0/' + ''

# Request
data = requests.get(GRAPH_URL + '/v1.0/' + 'users' + '/' + USER_OBJECT_ID + '/messages', headers=http_headers, stream=False).json()
```

<br>

**■2023/1**<br>
php4ダウンロードコマンド（※カレントにダウンロードされる）<br>
https://qiita.com/kooohei/items/2d590c617ec9ded02701<br>
※「--no-check-certificate」つけないとエラー<br>
事前に実態をダウンロードしてもいいかも「http://museum.php.net/php4」<br>
`wget http://museum.php.net/php4/php-4.4.9.tar.gz --no-check-certificate`<br>

**20230417**<br>
データプロバイダは配列そのまま<br>
テストメソッドのVOに`voinstance->diid[0] = データプロバイダ配列[diid]`<br>
