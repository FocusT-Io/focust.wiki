## Introduction  
  
 1. Delete the field `organization_id` from the table `task`   
 2. Delete the field `can_be_used_by_child_organizations` from the table `task`    
 3. Delete the field `updated_user_id` from the table `project`  
 4. Delete the field `created_at` from the table `project`  
 5. Delete the field `updated_at` from the table `project`  
 6. Add a `BIGINT` field `creation_epoch` to the table `task`. This field shall not be null, for existing tasks set this to current epoch.  
 7. Add an `INTEGER` field `created_user_id` to the table `task`. This field shall not be null, for existing tasks set this to 1.  
 8. Add a `BIGINT` field `creation_epoch` to the table `project`. This field shall not be null, for existing projects set this to the current epoch.  
 9. Add a `BOOLEAN` field `can_clockin_from_web` to the table `settings`. This field shall not be null. Default value is true.   
 
  
## Corresponding SQL queries  
  
#### 1. Delete the field `organization_id` from the table `task`  
```sql
ALTER TABLE task
DROP COLUMN IF EXISTS organization_id;
```  
 
#### 2. Delete the field `can_be_used_by_child_organizations` from the table `task`  
```sql
ALTER TABLE task
DROP COLUMN IF EXISTS can_be_used_by_child_organizations;
```
  
