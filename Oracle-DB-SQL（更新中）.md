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

## その他
**COALESCE** … カラムnullの場合、第二引数の値を設定<br>
```sql
-- 第一引数:カラム、第二引数:nullだった場合の値
SELECT COALESCS (userId, 1) FROM sampleTable;
```
<br>