初期からあるデータベースは文字コードの設定が不適切な場合があるため<br>
作成したデータベースで作業を行うこと（日本語が文字化けするデータベースになっていたりする）<br>
Oracleは文字列を示す場合はシングルクォーテーションで囲む必要がある<br>

**char と varchar の違い**<br>
**char** … 固定長（設定文字数に足りない場合空白を詰める）<br>
**varchar** … 可変長（設定文字数に足りない場合は空白を詰めない）<br>

**コマンドプロント基本操作**
```sql
mysql -u root -p -- ログイン
mysql -- パスワード入力
show databases; -- データベース一覧を表示
drop database データベース名; -- データベース削除
use データベース名; -- 使用するデータベースを決定

show variables like 'char%'; -- 文字コード確認
```
<br>

```sql
show tables; -- テーブル一覧表示（ 存在しない場合は Empty set ）

desc テーブル名; -- テーブル定義確認

drop table テーブル名; -- テーブル削除

-- テーブル作成
CREATE TABLE テーブル名(
フィールド1 データ型,
フィールド2 データ型
);

-- テーブル データ登録
INSERT INTO テーブル名(フィールド1, フィールド2)
VALUES(フィールド1のデータ, フィールド2のデータ);
```
<br>

**SELECT（ 選択、検索 ）**
```sql
-- 基本型
SELECT * FROM sample_table;

-- カラムを指定して検索 複数条件指定はカンマで区切る
SELECT id FROM sample_table;
SELECT id, password FROM sample_table;

-- 条件つき検索（ point が 80 以上 の データ ）
SELECT * FROM テーブル名 WHERE point >= 80;

-- 条件つき検索（ point が 60 以上かつ 80 以下 の データ ）
SELECT * FROM テーブル名 WHERE point between 60 AND 80;

-- 条件つき検索（ team が red と green の データ ）
SELECT * FROM テーブル名 WHERE team IN ('red','green');

-- 条件つき検索（ team が red と green 以外の データ ）
SELECT * FROM テーブル名 WHERE team NOT IN ('red','green');

-- 条件つき検索（ 名前 の 頭文字 が T で 始まる データ ）
SELECT * FROM テーブル名 WHERE name like 'T%';

-- 条件つき検索（ NULL 以外 ）
SELECT * FROM テーブル名 WHERE name IS NOT NULL;

-- LIMIT 検索結果取得件数の上限を設定（1件でもヒットすればよいという場合に使う）
SELECT * FROM sample_table WHERE color='red' LIMIT 1;
```
<br>

<b>並び替え</b>
```sql
-- 昇順
SELECT * FROM テーブル名 ORDER BY 基準フィールド;

-- 降順
SELECT * FROM テーブル名 ORDER BY 基準フィールド DESC;

-- 複数指定
SELECT * FROM テーブル名 ORDER BY 基準フィールドA DESC, 基準フィールドB DESC;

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

-- 集計名設定（件数）
SELECT COUNT(*) AS レコード件数 FROM テーブル名;
```
<br>

<b>更新</b>
```sql
-- テーブル の データ を 更新
UPDATE テーブル名 SET フィールド名 = 値 WHERE 条件句;

-- 更新（ id が 1 の point の データを 100 に 更新 ）
UPDATE テーブル名 SET point = 100 WHERE id = 1;
```
<br>

<b>DELETE（ 削除 ）</b>
```sql
-- 削除
DELETE FROM テーブル名 WHERE 条件句;

-- 削除（ point が 60 未満 の データ を 削除 ）
DELETE FROM テーブル名 WHERE point < 60;

-- 削除（ 指定 テーブル の データ を 全て 削除 ）
DELETE FROM テーブル名;
```
<br>

<b>構造変更</b>
```sql
-- 構造変更（ フィールド1 の 後 に 新フィールド を 追加 ）
ALTER TABLE テーブル名 ADD 新フィールド名 AFTER フィールド1;

-- 構造変更（ フィールド1 の 名称 を 新フィールド名 に 変更 ）
ALTER TABLE テーブル名 CHANGE フィールド1 新フィールド;

-- 構造変更（ 既存フィールド に オプション を 追加 ）（ primary key 等 ）
ALTER TABLE テーブル名 ADD オプション名(フィールド名);

-- 構造変更（ 既存フィールド に オプション を 追加 ）（ auto_increment 等 ）
ALTER TABLE テーブル名 CHANGE フィールド名 フィールド名 データ型 not null オプション名;

-- 構造変更（ フィールドオプション を 削除 ）
ALTER TABLE テーブル名 DROP オプション名;
```
<br>

<b>テーブル結合</b><br>
select 後 に「 * 」も 使える
```sql
-- 内部結合（ テーブルA の フィールド2 と テーブルB の フィールド2 が 一致する テーブルA の フィールド1 と テーブルB の フィールド2を 結合表示 ）
SELECT テーブルA.フィールド1, テーブルB.フィールド1
FROM テーブルA JOIN テーブルB
ON テーブルA.フィールド2 = テーブルB.フィールド2;

-- 外部結合 LEFT（）
SELECT テーブルA.フィールド1,テーブルB.フィールド1
FROM テーブルA LEFT JOIN テーブルB
ON テーブルA.フィールド2 = テーブルB.フィールド2;

-- 外部結合 LEFT（）
SELECT * FROM テーブルA LEFT JOIN テーブルB
ON テーブルA.フィールド1 = テーブルB.フィールド2;
```
<br>
