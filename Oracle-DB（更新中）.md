**COALESCE** … カラムnullの場合、第二引数の値を設定<br>
```sql
-- 第一引数:カラム、第二引数:nullだった場合の値
SELECT COALESCS (userId, 1) FROM sampleTable;
```
<br>

**Oracle Net リスナー（リスナー）** … クライアントからOracleDBへの接続要求を処理する<br>
listener.ora … リスナー構成（ファイルはDBサーバ側に配置）<br>
tnsnames.ora … DB接続情報（ファイルはクライアント側に配置）<br>
sqlnet.ora … プロファイル構成（ファイルはどこに配置しても問題なし）<br>

**間違えてテーブルのデータをすべて削除してしまった場合の対応**
```sql
SELECT * FROM sampleTable
AS OF TIMESTAMP TO_TIMESTAMP('2021-01-01 10:00:00'), ('YYYY-MM-DD HH24:MI:SS');
```
<br>