## Summary  
 1. Add a new column `software_id` to the table `host` (See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-04#new-column-software_id-to-the-table-host)   
 2. Add a new table `bad_software`  
 3. Remove the column `last_used_software_id` from the table `host_user`  
 4. Remove the column `roles` from the table `core_user`  
 5. Remove the column `token` from the table `core_user`  
 6. remove the column `reset_token` from the table `core_user`  
 7. Remove the column `reset_expires_at` from the table `core_user`  
 8. Remove the table `ll_ft_test04` (I think this was used by me for some tests, so remove should be safe)  
 9. Remove the table `ll_notifier` (I think this was used by me for some tests, so remove should be safe)  
 10. Remove the table `not_implemented`  
 11. Remove the column `access_token_id` from the table `bound_user`  
 12. There should be no null constraint for the column `current_attendance_time_id` of the table `bound_user`. This will lead to difficulty in creating a new bound_user. To create new bound_user, please follow this steps (https://github.com/focustm/focust/wiki/Modifications-in-the-DB-04#creating-new-bound_user), or make REST call to ``https://api.focust.io:1443/`` server for creation.  
 13. The column `noty_client_address` of the table `access_token` should have the type `BIGINGT` instead of `INT`  
 14. Make the columns `type`, `app_id`, `organization_id`, `is_confirmed` unique (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-04#make-the-columns-type-app_id-organization_id-is_confirmed-unique)   
  
  
## New column `software_id` to the table `host`  
```sql
ALTER TABLE host
ADD COLUMN software_id INT,
ADD CONSTRAINT fk_host_software FOREIGN KEY (software_id) REFERENCES software(id) ON DELETE SET NULL;
```  
  
  
## Add a new table `bad_software`    
```sql
CREATE TABLE bad_software (
    id SERIAL PRIMARY KEY,
    host_id INT NOT NULL,
    username VARCHAR(32) NOT NULL,
    user_agent VARCHAR(256) NOT NULL,
    last_access BIGINT NOT NULL,
    FOREIGN KEY (host_id) REFERENCES host(id),
    UNIQUE (host_id, username)
);
```
  
  
## Creating new `bound_user` 
 1. start transaction  
 2. Remove not null constraint for `current_attendance_time_id` of the `bound_user`  
 3. Create a new `bound_user` with null `current_attendance_time_id`  
 4. Create new `employees_attendances_times` fro this bound_user  
 5. set `current_attendance_time_id` of the recently created bound user to the id of recently created `employees_attendances_times`  
 6. Again set not null constraint for `current_attendance_time_id` of the `bound_user`  
 7. commit the transaction   
```sql
-- Start the transaction
BEGIN;

-- 1. Temporarily remove the NOT NULL constraint from `current_attendance_time_id` in `bound_user`
ALTER TABLE bound_user ALTER COLUMN current_attendance_time_id DROP NOT NULL;

-- 2. Insert a new row into `bound_user` with `current_attendance_time_id` as NULL
--    Note: Replace the values in the VALUES list with the actual data you want to insert.
INSERT INTO bound_user (organization_id, user_id, color, created_at, updated_at)
VALUES (your_org_id, your_user_id, 'your_color', NOW(), NOW())
RETURNING id INTO new_bound_user_id;

-- 3. Create a new entry in `employees_attendances_times` for this new bound user
--    Again, replace placeholders with actual data needed for your setup.
INSERT INTO employees_attendances_times (employee_id, epoch_time_in_sec, record_type, end_time, record_type_initial)
VALUES (new_bound_user_id, your_epoch_time_in_sec, your_record_type, your_end_time, your_record_type_initial)
RETURNING id INTO new_attendance_time_id;

-- 4. Update the `current_attendance_time_id` in `bound_user` with the new `employees_attendances_times` id
UPDATE bound_user
SET current_attendance_time_id = new_attendance_time_id
WHERE id = new_bound_user_id;

-- 5. Reapply the NOT NULL constraint to `current_attendance_time_id` in `bound_user`
ALTER TABLE bound_user ALTER COLUMN current_attendance_time_id SET NOT NULL;

-- 6. Commit the transaction
COMMIT;
```  
  
  
## Make the columns `type`, `app_id`, `organization_id`, `is_confirmed` unique     
```sql
ALTER TABLE public.notifications
ADD CONSTRAINT unique_type_app_org_is_confirmed
UNIQUE (type, app_id, organization_id,is_confirmed);
```
