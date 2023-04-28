未分別<br>

```sql
-- インデックス 作成
CREATE INDEX sample_index -- インデックス名
ON sample_table( -- テーブル名
  user_id -- インデックス対象カラム
);
```
<br>

**ROWNUM** … 検索結果上限指定
```sql
SELECT * FROM sample_table WHERE ROWNUM <= 1
```
<br>

## 関数
```sql
-- TO_CHAR 日付加工
SELECT TO_CHAR(sample_date, 'YYYY/MM/DD') AS sampe_date FROM sample_table;

-- CURRENT_TIMESTAMP システム時刻取得
SELECT CURRENT_TIMESTAMP FROM dual;

-- CONCAT カラム連結
SELECT CONCAT(sample_id, sample_name) FROM sample_table; -- 基本型
SELECT * FROM ORDER BY CONCAT(sample_id, sample_name) ASC; -- ORDER BY

-- REGEXP_LIKE 正規表現
SELECT * FROM sample_table WHERE REGEXP_LIKE(sample_id, '[^0-9]'); -- 数値以外を条件に

-- COALESCE カラムnullの場合、第二引数の値を設定
-- 第一引数:カラム、第二引数:nullだった場合の値
SELECT COALESCS (sample_id, 1) FROM sample_table;
```
<br>

# データディクショナリビュー
```sql
-- 実行されたSQL
SELECT * FROM V$SQL;
SELECT * FROM V$SQL ORDER BY FIRST_LOAD_TIME DESC; -- 並び替え（作成時刻）
```
<br>

## INSERT
```sql
-- INSERT ALL 複数同時にINSERT
-- 他のDBMSのようにVALUESに複数はできない
INSERT ALL
INTO sample_table(sample_col) VALUES('red')
INTO sample_table(sample_col) VALUES('blue')
SELECT * FROM DUAL;
```
<br>

## CREATE TABLE
```sql
CREATE TABLE sample_table(
  name varchar2(255)
)
ROW STORE COMPRESS BASIC; -- 表圧縮適用
```
```sql
-- テーブルをコピー
CREATE TABLE to_table AS SELECT * FROM from_table;
```
<br>

## SYSTEM
```sql
-- バージョン確認
SELECT BANNER_FULL FROM V$VERSION;

-- スキーマ一覧取得
SELECT * FROM DBA_USERS;

-- EM Express ポート番号取得
SELECT dbms_xdb_config.gethttpsport FROM DUAL;

-- 表領域 情報取得
-- カラム「TABLESPACENAME」… 表領域名
-- カラム「SEGMENT_SPACE_MANAGEMENT」… セグメント管理方法
SELECT * FROM DBA_TABLESPACES;

-- 制御ファイルのフルパス取得
SELECT name FROM V$CONTROLFILE;
```
<br>

## ALTER
**ALTER TABLE テーブル定義変更**
```sql
-- カラム追加
ALTER TABLE sample_table ADD (sample_col CHAR(10));

-- カラム削除（カッコが必須）
ALTER TABLE sample_table DROP (sample_col);

-- 制約定義 CONSTRAINT:制約名
ALTER TABLE sample_table ADD CONSTRAINT sample_pk PRIMARY KEY(sample_id);
```
<br>

**ALTER SYSTEM 初期化パラメータ変更**
```sql
-- 基本型
ALTER SYSTEM SET db_cache_size = 150M;

-- SCOPE指定 BOTH 稼働中インスタンスとSPFILE両方に適用される
-- BOTHと省略は同じ扱い
ALTER SYSTEM SET db_cache_size = 150M SCOPE = BOTH;
ALTER SYSTEM SET db_cache_size = 150M;
```
<br>

## FLASHBACK（フラッシュバック）
```sql
-- DROP TABLE を取り消す
FLASHBACK TABLE sample_table TO BEFORE DROP;
```
<br>

## ユーザー
**ユーザー作成**
```sql
CREATE USER sample_user
  IDENTIFIED BY samplepass      -- パスワード
  DEFAULT TABLESPACE sample_tbs -- デフォルト表領域
  TEMPORARY TABLESPACE temp     -- デフォルト一時領域
;
```

**アンロック**
```sql
ALTER USER sample_user ACCOUNT UNLOCK;
```

**ユーザーの削除**<br>
オブジェクトを所持しているユーザーを削除する場合は、`CASCADE`オプションが必要
```sql
DROP USER sample_user CASCADE;
```
<br>

## 表領域（TABLESPACE）
**TABLESPACE 確認**
```sql
SELECT * FROM DBA_TABLESPACES; -- 表領域の情報を確認（データディクショナリビュー）

SELECT * FROM DBA_FREE_SPACE; -- 表領域の空き領域を確認（データディクショナリビュー）
```
<br>

**TABLESPACE 作成**
```sql
CREATE TABLESPACE sample_tablespace
DATAFILE '$ORACLE_BASE/sample_path/sample_tablespace.dbf' -- データファイル（既存ファイルと同様に配置推奨）
SIZE 100M -- データファイルサイズ
AUTOEXTEND ON -- 自動拡張
NEXT 100M -- 自動拡張時追加サイズ
MAXSIZE UNLIMITED; -- 最大サイズ
```
<br>

**TABLESPACE 拡張**
```sql
-- 既存のデータファイルを手動で拡張
ALTER DATABASE DATAFILE 'sample_path/sample_tablespace.dbf'
RESIZE 1G; -- 拡張サイズ

-- 既存のデータファイルに自動拡張設定
ALTER DATABASE DATAFILE 'sample_path/sample_tablespace.dbf'
AUTOEXTEND ON
NEXT 512k MAXSIZE 500M;
```
```sql
-- TABLESPACE 削除
ALTER TABLESPACE sample_tablespace OFLINE; -- 表領域がアクティブの場合、オフラインに
DROP TABLESPACE sample_tablespace INCLUDING CONTENTS;
```
```sql
-- ユーザのデフォルトTABLESPACE変更
ALTER USER sample_user DEFAULT TABLESPACE sample_tablespace;
```
<br>

## PL/SQL（拡張SQL）
**DECLARE** … 宣言部 変数などを定義<br>
**BEGIN～END** … 処理部<br>

**SELECT INTO** … SELECT結果を変数に代入（主にMAXやCOUNTで使う）<br>
結果が0件、複数件の場合はエラー<br>
```sql
-- SELECT INTO 基本型
DECLARE
 c_userId sample_table.userId%TYPE; -- 変数宣言（SELECT結果を代入）
BEGIN
  SELECT userId
  INTO c_userId -- 
  FROM sample_table;
END
```
<br>

**CASE** … 分岐<br>
WHEN … 条件式、THEN … 結果<br>
単純CASE式では複雑な条件が指定できない<br>
IFより簡潔に記述できる<br>
ORDER BYに対しても使える<br>
```sql
-- 単純CASE式 基本型
SELECT
  userId,
  CASE color -- 対象カラム
    WHEN 'red' THEN 'apple' -- 条件
    ELSE 'no fruits' -- 条件に一致しなかった場合
  END AS result -- 出力カラム（自身で定義）
FROM sample_table;

-- 検索CASE式 基本型
SELECT
  userId,
  CASE
    WHEN age < 19 THEN 'young' -- 条件
    ELSE 'old' -- 条件に一致しなかった場合
  END
FROM sample_table;
```
<br>

**WHILE LOOP（応用）**
```sql
DECLARE
  i NUMBER := 0;
  WHILE i < 10
  LOOP
    SELECT * INTO sample FROM sample_table; -- INTO句 必須
    i := i + 1;
  END LOOP
END
```
<br>

## リスナー制御ユーティリティ（lsnrctl）
リスナー名がデフォルトの場合はリスナー名省略可
```bat
rem リスナーを起動
lsnrctl start

rem リスナーを停止
lsnrctl stop
```
<br>

## その他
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