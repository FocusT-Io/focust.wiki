```sql
SELECT
    id,
    employee_id,
    record_type_initial,
    record_type,
    to_timestamp(epoch_time_in_sec) AS time_in,
    CASE
        WHEN end_time > 9223372036854775000 THEN end_time::text
        ELSE to_char(to_timestamp(end_time), 'YYYY-MM-DD HH24:MI:SS TZ')
    END AS time_out
FROM
    employees_attendances_times
WHERE
    record_type_initial != record_type;
```


```sql
SELECT
    employees_attendances_times.id as att_id,
    core_user.first_name,
    core_user.last_name,
    employees_attendances_times.record_type_initial,
    employees_attendances_times.record_type,
    to_timestamp(employees_attendances_times.epoch_time_in_sec) AS time_in,
    CASE
        WHEN employees_attendances_times.end_time > 9223372036854775000 THEN employees_attendances_times.end_time::text
        ELSE to_char(to_timestamp(employees_attendances_times.end_time), 'YYYY-MM-DD HH24:MI:SS TZ')
    END AS time_out
FROM
    employees_attendances_times 
JOIN bound_user ON bound_user.id=employees_attendances_times.employee_id 
JOIN core_user ON core_user.id=bound_user.user_id
WHERE
    record_type_initial != record_type;
```