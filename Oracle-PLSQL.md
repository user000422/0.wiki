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
WHEN … 条件式、THEN … 処理文<br>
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

## SQLをループ実行
実行後かならずジョブを削除すること。
```sql
BEGIN
  DBMS_SCHEDULER.CREATE_JOB (
    job_name        => 'SAMPLE_JOB',
    job_type        => 'PLSQL_BLOCK',
    job_action      => q'[
      BEGIN
        EXECUTE IMMEDIATE 'UPDATE sample_table SET sample_col = 100 WHERE test_col = 10';
      END;
    ]',
    start_date      => SYSTIMESTAMP,
    repeat_interval => 'FREQ=SECONDLY;INTERVAL=10', -- 10秒ごとに
    enabled         => TRUE
  );
END;
/
```
<br>

## JOB 運用
```sql
-- JOB 無効化
BEGIN
  DBMS_SCHEDULER.DISABLE('SAMPLE_JOB');
END;
/

-- JOB 削除
BEGIN
  DBMS_SCHEDULER.DROP_JOB('SAMPLE_JOB');
END;
/

-- JOB 確認
SELECT job_name, enabled, state FROM user_scheduler_jobs WHERE job_name = 'SAMPLE_JOB';
```
<br>
