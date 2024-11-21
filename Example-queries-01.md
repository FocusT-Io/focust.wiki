
## 1. query to find all clock records of employee  
  
#### a) query itself  
```sql  
SELECT 
  (core_user.first_name || ' ' || core_user.last_name) as fullname,
  host.hostname,
  to_timestamp(clock_records.start_epoch) as start_datetime,
  CASE 
    WHEN clock_records.end_epoch = 9223372036854775807 THEN 'ongoing'
    ELSE to_char(to_timestamp(clock_records.end_epoch), 'YYYY-MM-DD HH24:MI:SS')
  END AS end_datetime
FROM clock_records
JOIN host_user ON host_user.id=clock_records.host_user_id
JOIN host ON host.id=host_user.host_id
JOIN bound_user ON bound_user.id=clock_records.bound_user_id
JOIN core_user ON core_user.id=bound_user.user_id
WHERE clock_records.bound_user_id = 2155
ORDER BY clock_records.start_epoch;
```   
  
#### b) preparation of query  
```sql  
PREPARE employee_clock_records(int) AS
SELECT
  (core_user.first_name || ' ' || core_user.last_name) AS fullname,
  host.hostname,
  to_timestamp(clock_records.start_epoch) AS start_datetime,
  CASE
    WHEN clock_records.end_epoch = 9223372036854775807 THEN 'ongoing'
    ELSE to_char(to_timestamp(clock_records.end_epoch), 'YYYY-MM-DD HH24:MI:SS')
  END AS end_datetime
FROM clock_records
JOIN host_user ON host_user.id = clock_records.host_user_id
JOIN host ON host.id = host_user.host_id
JOIN bound_user ON bound_user.id = clock_records.bound_user_id
JOIN core_user ON core_user.id = bound_user.user_id
WHERE clock_records.bound_user_id = $1
ORDER BY clock_records.start_epoch;
```  
  
#### c) execution of query  
```sql 
EXECUTE employee_clock_records(2155);  
```  
  
#### d) deallocation of query  
```sql  
DEALLOCATE employee_clock_records;
```  