## Introduction  
  
 1. Delete column `is_auto_employee_set` from the table `host_user`   
 2. Delete column `organization_id` from the table `host_user`  
 3. Add INT `app_full_id` field/column to the `screenshot` table. This is referance to the table `app_full`  
  
  
## Corresponding SQL queries  
  
#### 1 & 2. Dropping columns    
```sql
ALTER TABLE host_user
DROP COLUMN is_auto_employee_set,
DROP COLUMN organization_id;
```    
  
  
