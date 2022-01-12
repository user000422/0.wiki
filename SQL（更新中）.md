<b>雛形</b>
```sql
set names utf8;
set foreign_key_checks = 0;
```
<br>

<b>データベースを削除 , 作成 , 選択</b>
```sql
drop database if exists データベース名 ; -- データベースを削除
create database if not exists データベース名 ; -- データベースを作成
use データベース名 ; -- 使用するデータベースを選択
```
<br>

<b>テーブルを作成</b> `create table テーブル名 ( … );`<br>
テーブル名は複数形で `---s`<br>
```sql
create table テーブル名(
	id int, -- id を 整数型の int で作成
	password varchar(16), -- password を 文字列16文字以下の varchar(16) で作成
	type int DEFAULT 1, -- type の 初期値（指定されない場合のデフォルト値）設定
	update_date datetime -- 更新日用のカラム
);
```
<br>

`id int primary key not null auto_increment` … ID連番のテンプレート<br>

**テーブルへデータを挿入**<br>
`INSERT INTO テーブル名 ( データA, データB ) VALUES(A挿入データ, B挿入データ) ;`<br>
```sql
-- 単一
INSERT INTO blueteam(id, password) VALUES(1, "123");

-- 複数
INSERT INTO blueteam(id, password) VALUES(1, "123"),(2, "456");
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