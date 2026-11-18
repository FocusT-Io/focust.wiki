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
 11. Make the field `employee_id` of the table `hostuser_attendances_times` not nullable  
 12. Create a new unique constraint for the table `hostuser_attendances_times` that will work for the case when `host_user_id` is null. Some extra housekeeping shall be done (see: [sql queries](https://github.com/FocusT-Io/focust/wiki/Modifications-in-the-DB-34#11-12-make-the-field-employee_id-of-the-table-hostuser_attendances_times-not-nullable-))  
 13. Add a field `task_id` to the table `bound_user`. This field is nullable. This field is a reference to the field `id` of the table `task`  
 
  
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
  
#### 11-12. Make the field `employee_id` of the table `hostuser_attendances_times` not nullable ...  
```sql
--- First delete entries with null
DELETE FROM public.hostuser_attendances_times
WHERE employee_id IS NULL;
--- then make it not nullable
ALTER TABLE public.hostuser_attendances_times
ALTER COLUMN employee_id SET NOT NULL;
--- let's create second unique coinstarant
CREATE UNIQUE INDEX IF NOT EXISTS 
hu_att_times_employee_epoch_when_host_null_unique 
ON public.hostuser_attendances_times 
(employee_id, epoch_time_in_sec) 
WHERE host_user_id IS NULL;
--- because now employee_id is not nullable we have to change the behavior of corresponding bound_user delete
--- first drop ON DELETE SET NULL
ALTER TABLE public.hostuser_attendances_times
DROP CONSTRAINT fk_c4025ebc8c03f15c;
--- then add ON DELETE CASCADE;
ALTER TABLE public.hostuser_attendances_times 
ADD CONSTRAINT fk_c4025ebc8c03f15c 
FOREIGN KEY (employee_id) 
REFERENCES public.bound_user(id) 
ON DELETE CASCADE;
```  
  
#### 13. Add a field `task_id` to the table `bound_user`  
```sql
ALTER TABLE public.bound_user 
ADD COLUMN task_id INTEGER;

ALTER TABLE public.bound_user 
ADD CONSTRAINT fk_bound_user_task_id 
FOREIGN KEY (task_id) 
REFERENCES public.task(id) 
ON DELETE SET NULL;

CREATE INDEX idx_bound_user_task_id 
ON public.bound_user(task_id);
```
  
