## 

## ロール
```sql
-- ロール確認
SELECT * FROM pg_roles;

-- テーブルの権限をロールに付与
GRANT ALL PRIVILEGES sample_table TO sample_role;
```
<br>

## その他
```sql
-- テーブルのデータをすべて削除
TRUNCATE TABLE sample_table;
```