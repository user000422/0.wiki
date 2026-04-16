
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
