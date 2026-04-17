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
