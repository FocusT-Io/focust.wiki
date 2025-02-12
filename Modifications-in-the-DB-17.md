
## Introduction  
  
 1. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table `app_full_times`  
  
  
## Corresponding SQL queries  
  
#### Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table app_full_times   
```sql  
ALTER TABLE app_full_times 
DROP CONSTRAINT app_full_times_employee_end_time_unique;
```  
