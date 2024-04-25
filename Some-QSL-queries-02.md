```
SELECT
    id,
    employee_id,
    record_type_initial,
    record_type,
    to_timestamp(epoch_time_in_sec) AS time_in,
    CASE 
        WHEN end_time > 9223372036854775000 THEN end_time
        ELSE to_timestamp(end_time) 
    END AS time_out
FROM
    employees_attendances_times
WHERE
    record_type_initial != record_type;
```