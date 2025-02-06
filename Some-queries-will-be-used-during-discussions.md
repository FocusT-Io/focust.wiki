## To get all bound users using the first name    
```sql  
SELECT 
  bound_user.id AS buid,
  (core_user.first_name || ' ' || core_user.last_name) AS full_name,
  core_user.email 
FROM core_user 
LEFT JOIN bound_user ON bound_user.user_id=core_user.id 
WHERE core_user.first_name ILIKE 'hrant%';
```  
  
## To get all PCs used by the bound user  
```sql  
SELECT DISTINCT 
  host.hostname, 
  host_user.username,
  host.time_zone_iana_id AS timezone  
FROM clock_records 
JOIN host_user ON host_user.id = clock_records.host_user_id 
JOIN host ON host.id=host_user.host_id 
WHERE clock_records.bound_user_id=2145;
```  
  
## Get all records for 2025 January (GMT timezone) for the given employee  
```sql  
SELECT 
  record_type_initial,
  record_type, 
  epoch_time_in_sec,
  end_time
FROM employees_attendances_times 
WHERE (epoch_time_in_sec<=1738367999) AND (end_time>=1735689601) AND (employee_id=2145);
```  