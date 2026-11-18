## Introduction  
  
 1. Delete the field `organization_id` from the table `task`   
 2. Delete the field `can_be_used_by_child_organizations` from the table `task`    
 3. Delete the field `updated_user_id` from the table `project`  
 4. Delete the field `created_at` from the table `project`  
 5. Delete the field `updated_at` from the table `project`  
 6. Add a `BIGINT` field `creation_epoch` to the table `task`. This field shall not be null, for existing tasks set this to current epoch.  
 7. Add an `INTEGER` field `created_user_id` to the table `task`. This field shall not be null, for existing tasks set this to 1  
 8. Add a `BIGINT` field `creation_epoch` to the table `project`. This field shall not be null, for existing projects set this to the current epoch.  
 9. Add a `BOOLEAN` field `can_clockin_from_web` to the table `settings`. This field shall not be null. Default value is true.   
 10. Make the field `host_user_id` of the table `hostuser_attendances_times` nullable    
 
  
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
  
#### 3. Delete the field `updated_user_id` from the table `project`  
```sql
ALTER TABLE project
DROP COLUMN IF EXISTS updated_user_id;
```  
  
#### 4. Delete the field `created_at` from the table `project`  
```sql  
ALTER TABLE project
DROP COLUMN IF EXISTS created_at;
```  
  
#### 5. Delete the field `updated_at` from the table `project`  
```sql
ALTER TABLE project
DROP COLUMN IF EXISTS updated_at;
```  
  
#### 6. Add a `BIGINT` field `creation_epoch` to the table `task`.  
```sql
ALTER TABLE task
ADD COLUMN IF NOT EXISTS creation_epoch BIGINT;

UPDATE task
SET creation_epoch = EXTRACT(EPOCH FROM NOW())::BIGINT
WHERE creation_epoch IS NULL;

ALTER TABLE task
ALTER COLUMN creation_epoch SET NOT NULL;
```  
  
#### 7. Add an `INTEGER` field `created_user_id` to the table `task`.  
```sql
ALTER TABLE task
ADD COLUMN IF NOT EXISTS created_user_id INTEGER;

UPDATE task
SET created_user_id = 1
WHERE created_user_id IS NULL;

ALTER TABLE task
ALTER COLUMN created_user_id SET NOT NULL;

ALTER TABLE task
ADD CONSTRAINT fk_task_created_user_id
FOREIGN KEY (created_user_id)
REFERENCES core_user(id);
```  
  
#### 8. Add a `BIGINT` field `creation_epoch` to the table `project`.  
```sql
ALTER TABLE project
ADD COLUMN IF NOT EXISTS creation_epoch BIGINT;

UPDATE project
SET creation_epoch = EXTRACT(EPOCH FROM NOW())::BIGINT
WHERE creation_epoch IS NULL;

ALTER TABLE project
ALTER COLUMN creation_epoch SET NOT NULL;
```  
  
#### 9. Add a `BOOLEAN` field `can_clockin_from_web` to the table `settings`.  
```sql
ALTER TABLE settings
ADD COLUMN IF NOT EXISTS can_clockin_from_web BOOLEAN NOT NULL DEFAULT TRUE;
```  
  
#### 10. Make the field `host_user_id` of the table `hostuser_attendances_times` nullable  
```sql
ALTER TABLE hostuser_attendances_times
ALTER COLUMN host_user_id DROP NOT NULL;
```
  
