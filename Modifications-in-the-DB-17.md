
## Introduction  
  
 1. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table `app_full_times` (see [query1](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#1-remove-unique-constraint-employee_id-end_time-from-the-table-app_full_times))  
  
  
## Corresponding SQL queries  
  
#### 1. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table app_full_times   
```sql  
ALTER TABLE app_full_times 
DROP CONSTRAINT app_full_times_employee_end_time_unique;
```  
