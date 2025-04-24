## Introduction  
  
 1. Delete `app_full_times_employee_epoch_unique` unique btree from `app_full_times`        
 2. Add new unique btree that will be (employee_id,epoch_time_in_sec,host_user_id)  
    
  
## Corresponding SQL queries  
  
#### 1. Delete `app_full_times_employee_epoch_unique` unique btree from `app_full_times`  
```sql
DROP INDEX app_full_times_employee_epoch_unique;
```    

#### 2. Add new unique btree that will be (employee_id,epoch_time_in_sec,host_user_id)   
```sql  
CREATE UNIQUE INDEX app_full_times_employee_epoch_hostuser_unique
ON app_full_times (employee_id, epoch_time_in_sec, host_user_id);
```  
