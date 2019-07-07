「*」･･･は全てを意味します。<br>
```sql
-- テーブルのデータを検索
SELECT * FROM テーブル名;

-- フィールド指定して検索 複数条件指定はカンマで区切る
SELECT フィールド名 FROM テーブル名;

-- 条件つき検索
SELECT フィールド名 FROM テーブル名 WHERE 条件;

-- 条件つき検索（ point が 80 以上 の データ ）
SELECT * FROM テーブル名 WHERE point >= 80;

-- 条件つき検索（ point が 60 以上かつ 80 以下 の データ ）
SELECT * FROM テーブル名 WHERE point between 60 AND 80;

-- 条件つき検索（ team が red と green の データ ）
SELECT * FROM テーブル名 WHERE team IN ('red','green');

-- 条件つき検索（ 名前 の 頭文字 が T で 始まる データ ）
SELECT * FROM テーブル名 WHERE name like 'T%';
```
<br>

<b>並び替え</b>
```sql
-- 昇順
SELECT * FROM テーブル名 ORDER BY 基準フィールド;

-- 降順
SELECT * FROM テーブル名 ORDER BY 基準フィールド desc;

-- 件数指定
SELECT * FROM テーブル名 LIMIT 件数;
```
<br>

<b>集計</b>
```sql
-- 件数
SELECT COUNT(*) FROM テーブル名;

-- 合計値
SELECT SUM(フィールド名) FROM テーブル名;

-- 最高値
SELECT MAX(フィールド名) FROM テーブル名;

-- 平均値
SELECT AVG(フィールド名) FROM テーブル名;
```
<br>
