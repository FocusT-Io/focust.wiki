## Introduction  
  
 1. Delete column `is_auto_employee_set` from the table `host_user`   
 2. Delete column `organization_id` from the table `host_user`  
 3. Add INT `app_full_id` field/column to the `screenshot` table. This is referance to the table `app_full`. This field will replace `attendance_id` field when we are ready. This field finally will be not nulable.  
 4. Make the column `attendance_id` of the table `screenshot` nullable and on delete set this column null   
  
  
## Corresponding SQL queries  
  
#### 1 & 2. Dropping columns    
```sql
ALTER TABLE host_user
DROP COLUMN is_auto_employee_set,
DROP COLUMN organization_id;
```    
  
  
#### 3. Add INT `app_full_id` field/column to the `screenshot` table  
```sql  
ALTER TABLE screenshot
ADD COLUMN app_full_id integer REFERENCES app_full(id) ON DELETE SET NULL;
```   
###### Filling new column with data  
```sql
UPDATE screenshot s
SET app_full_id = aft.app_full_id
FROM app_full_times aft
WHERE s.attendance_id = aft.id;
```