## Introduction  
  
 1. Add SMALLINT `color` column to the table `app_full_times`. The default value is 4.  
 2. Add BOOL `is_dirty` column to the `employees_attendances_times` table. The default value is for the time being true    
 3. Add BOOL `is_dirty` column to the `app_full_times` table. The default value is false  
 4. Change the type of the column `mousemovescount` of the table `employee_activities` from SMALLINT to INT  
 5. Add INT `organization_id` to the table `host_user`.  
 6. Add BIGINT `socket_disconnect_epoch` to the table `access_token`  
 7. Add INT `employee_activities_id` to the table `app_full_times`  
  
The last 3 modifications [5-7] are temporary.  
  
  
## Corresponding SQL queries  
  
#### 1. Add SMALLINT `color` column to the table `app_full_times`. For the time being, it will be nullable.  
```sql  
ALTER TABLE app_full_times 
ADD COLUMN color SMALLINT DEFAULT 4 NOT NULL;
```  
  
#### 2. Add BOOL `is_dirty` column to the `employees_attendances_times` table. The default value is true (for the time being)    
```sql  
ALTER TABLE employees_attendances_times 
ADD COLUMN is_dirty BOOL DEFAULT true NOT NULL;
```  
  
#### 3. Add BOOL `is_dirty` column to the `app_full_times` table. The default value is false  
```sql  
ALTER TABLE app_full_times 
ADD COLUMN is_dirty BOOL DEFAULT true NOT NULL;
``` 
  
#### 4. Change the type of the column `mousemovescount` of the table `employee_activities` from SMALLINT to INT    
```sql  
ALTER TABLE employee_activities 
ALTER COLUMN mousemovescount SET DATA TYPE INTEGER;
```  
  
#### 5. Add INT `organization_id` to the table `host_user`.  
```sql  
ALTER TABLE host_user 
ADD COLUMN organization_id INTEGER;
```  
  
#### 6. Add BIGINT `socket_disconnect_epoch` to the table `access_token`  
```sql  
ALTER TABLE access_token 
ADD COLUMN socket_disconnect_epoch BIGINT;
``` 
  
#### 7. Add INT `employee_activities_id` to the table `app_full_times`  
```sql  
ALTER TABLE app_full_times
ADD COLUMN employee_activities_id INT;
```  
