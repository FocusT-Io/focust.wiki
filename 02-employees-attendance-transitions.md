## Introduction  
  
Here some queries to get data will be presented. As well some queries used to add new columns of some related tables are presented.  
  
  
## Adding end_time column to the table employees_attendance_transitions  
  
see: https://github.com/focustm/focust/wiki/employees-attendance-transitions-%E2%80%90-new-table-in-the-DB#creation-of-employees_attendance_transitions-table
  
### Add the column  

```sql  
ALTER TABLE employees_attendance_transitions
ADD COLUMN end_time BIGINT;
```  
  
  
### Fill new column with proper values  
  
```sql  
WITH cte AS (
    SELECT
        id,
        LEAD(epoch_time_in_sec) OVER (PARTITION BY employee_id ORDER BY epoch_time_in_sec) AS next_epoch_time_in_sec
    FROM employees_attendance_transitions
)
UPDATE employees_attendance_transitions
SET end_time = cte.next_epoch_time_in_sec
FROM cte
WHERE employees_attendance_transitions.id = cte.id;
```  
  
  
## Adding end_time column to the table employees_apps_times  
  
See: https://github.com/focustm/focust/wiki/app_full-table-creation#create-employees_apps_times-table  
  
  
### Add the column  
  
```sql  
ALTER TABLE employees_apps_times
ADD COLUMN end_time BIGINT;
```  
  
  
### Fill new column with proper values  
  
```sql  
WITH cte AS (
    SELECT
        id,
        LEAD(epoch_time_in_sec) OVER (PARTITION BY employee_id ORDER BY epoch_time_in_sec) AS next_epoch_time_in_sec
    FROM employees_apps_times
)
UPDATE employees_apps_times
SET end_time = cte.next_epoch_time_in_sec
FROM cte
WHERE employees_apps_times.id = cte.id;
```  
  
  
## Get Attendance from time1 to time2  
  
### Example queries  
  
```sql  
SELECT *
FROM employees_attendances_times
WHERE employee_id = 11
  AND end_time >= (EXTRACT(EPOCH FROM NOW()-INTERVAL '1 day')::BIGINT)
  AND epoch_time_in_sec <= (EXTRACT(EPOCH FROM NOW())::BIGINT);
```  
  
```sql  
SELECT id, employee_id, to_timestamp(epoch_time_in_sec) as start, to_timestamp(end_time) as end
FROM employees_attendances_times
WHERE end_time >= (EXTRACT(EPOCH FROM NOW()-INTERVAL '5 day')::BIGINT)
  AND epoch_time_in_sec <= (EXTRACT(EPOCH FROM NOW())::BIGINT);
```  
  
  
### Prepare query  
  
```sql  
PREPARE prep_query_all_times(BIGINT,BIGINT) AS
SELECT id, employee_id, to_timestamp(epoch_time_in_sec) as start, to_timestamp(end_time) as end
FROM employees_attendances_times
WHERE end_time >= $1
  AND epoch_time_in_sec <= $2;
```  
  
### usage of above prepared query
  
```sql  
EXECUTE prep_query_all_times(EXTRACT(EPOCH FROM NOW()-INTERVAL '5 day')::BIGINT,(EXTRACT(EPOCH FROM NOW())::BIGINT);
```