## 

## ロール
```sql
-- ロール確認
SELECT * FROM pg_roles;

-- テーブルの権限をロールに付与
GRANT ALL PRIVILEGES sample_table TO sample_role;
```
<br>