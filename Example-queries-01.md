
## 1. query to find all clock records of employee  
  
#### a) query itself  
```sql  
SELECT
  (core_user.first_name || ' ' || core_user.last_name) AS fullname,
  host.hostname,
  CASE
    WHEN clock_records.start_epoch < 1732044190 THEN
      to_char(to_timestamp(1732044190), 'YYYY-MM-DD HH24:MI:SS') || ' (cut)'
    ELSE
      to_char(to_timestamp(clock_records.start_epoch), 'YYYY-MM-DD HH24:MI:SS')
  END AS start_datetime,
  CASE
    WHEN clock_records.end_epoch > 1732053400 THEN
      to_char(to_timestamp(1732053400), 'YYYY-MM-DD HH24:MI:SS') || ' (cut)'
    WHEN clock_records.end_epoch = 9223372036854775807 THEN 'ongoing'
    ELSE
      to_char(to_timestamp(clock_records.end_epoch), 'YYYY-MM-DD HH24:MI:SS')
  END AS end_datetime
FROM clock_records
JOIN host_user ON host_user.id = clock_records.host_user_id
JOIN host ON host.id = host_user.host_id
JOIN bound_user ON bound_user.id = clock_records.bound_user_id
JOIN core_user ON core_user.id = bound_user.user_id
WHERE bound_user_id = 2155 AND start_epoch <= 1732053400 AND end_epoch >= 1732044190
ORDER BY clock_records.start_epoch;
```   
  
#### b) preparation of query  
```sql  
PREPARE employee_clock_records(int, bigint, bigint) AS
SELECT
  (core_user.first_name || ' ' || core_user.last_name) AS fullname,
  host.hostname,
  CASE
    WHEN clock_records.start_epoch < COALESCE($2, clock_records.start_epoch) THEN 
      to_char(to_timestamp(COALESCE($2, clock_records.start_epoch)), 'YYYY-MM-DD HH24:MI:SS') || ' (cut)'
    ELSE 
      to_char(to_timestamp(clock_records.start_epoch), 'YYYY-MM-DD HH24:MI:SS')
  END AS start_datetime,
  CASE
    WHEN clock_records.end_epoch > COALESCE($3, clock_records.end_epoch) THEN 
      to_char(to_timestamp(COALESCE($3, clock_records.end_epoch)), 'YYYY-MM-DD HH24:MI:SS') || ' (cut)'
    WHEN clock_records.end_epoch = 9223372036854775807 THEN 'ongoing'
    ELSE 
      to_char(to_timestamp(clock_records.end_epoch), 'YYYY-MM-DD HH24:MI:SS')
  END AS end_datetime
FROM clock_records
JOIN host_user ON host_user.id = clock_records.host_user_id
JOIN host ON host.id = host_user.host_id
JOIN bound_user ON bound_user.id = clock_records.bound_user_id
JOIN core_user ON core_user.id = bound_user.user_id
WHERE clock_records.bound_user_id = $1
  AND (clock_records.start_epoch >= COALESCE($2, clock_records.start_epoch))
  AND (clock_records.end_epoch <= COALESCE($3, clock_records.end_epoch))
ORDER BY clock_records.start_epoch;
```  
  
#### c) execution of query  
```sql 
EXECUTE employee_clock_records(2155, NULL, NULL);  
EXECUTE employee_clock_records(2155, 1732044190, NULL);
EXECUTE employee_clock_records(2155, 1732044190, 1732053400);
```  
  
#### d) deallocation of query  
```sql  
DEALLOCATE employee_clock_records;
```  