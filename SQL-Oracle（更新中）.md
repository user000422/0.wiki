**並べ替えした検索結果の件数指定（ORDER BY したものを ROWNUM）**
```sql
SELECT * 
FROM (
  SELECT * 
  FROM sample_table
  ORDER BY sample_column
)
WHERE ROWNUM <= 1
```
<br>

**ROWNUM** … OracleSQLの検索結果上限指定
```sql
SELECT * FROM sample_table WHERE ROWNUM <= 1
```
<br>