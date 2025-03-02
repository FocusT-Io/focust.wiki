## Introduction  
  
 1. Add INT `record_type` column in the table `bound_user`. The default value is 1.    
 2. The `current_attendance_time_id` column of the table `bound_user` should be nullable  
 3. Add SMALLINT `color` column to the table `app_full_times`. The default value is 4.  
 4. Add BOOL `is_dirty` column to the `employees_attendances_times` table. The default value is for the time being true    
 5. Add BOOL `is_dirty` column to the `app_full_times` table. The default value is false  
 6. Add INT `organization_id` to the table `host_user`.  
 7. Add BIGINT `socket_disconnect_epoch` to the table `access_token`  
 8. Add INT `employee_activities_id` to the table `app_full_times`  
  
The last 3 modifications [6-8] are temporary.  
  
  
## Corresponding SQL queries  
  
#### 1. Add INT `record_type` column in the table `bound_user`. For now, it should be nullable.  
```sql 
ALTER TABLE bound_user 
ADD COLUMN record_type INTEGER DEFAULT 1;
``` 
  
#### 2. The `current_attendance_time_id` column of the table `bound_user` should be nullable  
```sql  
ALTER TABLE bound_user 
ALTER COLUMN current_attendance_time_id DROP NOT NULL;
```  
  
#### 3. Add SMALLINT `color` column to the table `app_full_times`. For the time being, it will be nullable.  
```sql  
ALTER TABLE app_full_times 
ADD COLUMN color SMALLINT DEFAULT 4 NOT NULL;
```  
  
#### 4. Add BOOL `is_dirty` column to the `employees_attendances_times` table. The default value is true (for the time being)    
```sql  
ALTER TABLE employees_attendances_times 
ADD COLUMN is_dirty BOOL DEFAULT true NOT NULL;
```  
  
#### 5. Add BOOL `is_dirty` column to the `app_full_times` table. The default value is false  
```sql  
ALTER TABLE app_full_times 
ADD COLUMN is_dirty BOOL DEFAULT false NOT NULL;
``` 
  
#### 6. Add INT `organization_id` to the table `host_user`.  
```sql  
ALTER TABLE host_user 
ADD COLUMN organization_id INTEGER;
```  
  
#### 7. Add BIGINT `socket_disconnect_epoch` to the table `access_token`  
```sql  
ALTER TABLE access_token 
ADD COLUMN socket_disconnect_epoch BIGINT;
``` 
  
#### 8. Add INT `employee_activities_id` to the table `app_full_times`  
```sql  
ALTER TABLE app_full_times
ADD COLUMN employee_activities_id INT;
```  
