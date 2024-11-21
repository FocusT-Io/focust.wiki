```sql  
SELECT 
    id,
    bound_user_id,
    host_user_id,
    CASE 
        WHEN start_epoch = 9223372036854775807 THEN 'ongoing'
        ELSE to_char(to_timestamp(start_epoch), 'YYYY-MM-DD HH24:MI:SS')
    END AS start_datetime,
    CASE 
        WHEN end_epoch = 9223372036854775807 THEN 'ongoing'
        ELSE to_char(to_timestamp(end_epoch), 'YYYY-MM-DD HH24:MI:SS')
    END AS end_datetime
FROM clock_records
WHERE bound_user_id = 2155
ORDER BY start_epoch;
```  