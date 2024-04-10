## Summary  
 1. Add a new table column `socket_disconnect_epoch` in the table `access_token` with the type BIGINT.     
 2. Add a new constraint in the table `employees_attendances_times` to have `app_full_id` NULL only for `record_type_initial` is 1 and 6 (offline and break) and for other values of `record_type_initial` the `app_full_id` is not null (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#add-new-constraint-for-the-table-employees_attendances_times).   
 3. Add a new column to the `settings` table with the name `max_idle_time` with the type BIGINT. When an employee is idle and this time has elapsed then the system will do automatic clockout   
 4. Add new table `plan` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-plan)  
 5. Add the column `plan_id` that is reference to the table `plan` in the table `client`  
 6. Create table `software` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-software)   
 7. Add a column `last_software_id` to the table `bound_user`  (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#new-column-in-the-table-bound_user)   
 8. Add table `platform_settings` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#platform_settings-table)   
 9. Make sure that `record_type_initial` column of the table `employees_attendances_times` has the same check for values like `record_type` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#record_type_initial-check)  
 10. Add a new column `socket_disconnect_epoch` with the type BIGINT to the table `access_token`   
 11. Add a new column `restrict_dublicate` with the type BOOLEAN to the table `access_token`  
 12. Remove the UNIQUE constraint (bound_user_id, login_type) and add instead a new UNIQUE constraint with the following values (bound_user_id, login_type, restrict_dublicate). This will help to have more than one login to the personal dashboard.    
  
  
## More wishes (can be skipped for now)  
 1. Make the default value for `record_type` from the table `employees_attendances_times` equal to the corresponding `record_type_initial`.  
 2. Make the default value for `current_price_with_action` from the table `plan` equal to the corresponding `current_price`.  
  
  
## table `plan`  
  
In this table, we will have all our plans.  
To understand currency codes: look https://www.iban.com/currency-codes  

```sql  
CREATE TABLE plan (
    id SERIAL PRIMARY KEY,
    currency_code VARCHAR(8) NOT NULL,  -- https://www.iban.com/currency-codes
    current_price NUMERIC(10, 2) NOT NULL, -- 8 digits before and 2 digits after the decimal point
    current_price_with_action NUMERIC(10, 2) NOT NULL, -- Less or equal than current_price
    default_settings_id INT NOT NULL,  -- default employee settings id. Also maximums for some params
    FOREIGN KEY (default_settings_id) REFERENCES settings(id)
);
```  
  
  
## table `software`  
  


```sql  
CREATE TABLE software (
    id SERIAL PRIMARY KEY,
    version VARCHAR(32) NOT NULL,
    host_unique_id VARCHAR(128) NOT NULL UNIQUE,
    host_ip VARCHAR(32) NOT NULL,
    host_name VARCHAR(64) NOT NULL,
    time_zone_iana_id VARCHAR(64) NOT NULL
);
```  
  
  
## New column in the table bound_user  
```sql
ALTER TABLE bound_user
ADD COLUMN last_software_id INT,
ADD CONSTRAINT fk_bound_user_software FOREIGN KEY (last_software_id) REFERENCES software(id) ON DELETE SET NULL;
```  
  
  
## `platform_settings` table  
```sql
CREATE TABLE platform_settings (
    id SERIAL PRIMARY KEY CHECK (id = 1), -- Ensure ID is always 1
    backend_url TEXT NOT NULL,
    second_backend_url TEXT NOT NULL
);  
```  
  
  
## `record_type_initial` check  
```sql
ALTER TABLE employees_attendances_times
ADD CONSTRAINT record_type_initial_check CHECK (record_type_initial >= 1 AND record_type_initial <= 7);
```  
  
  
## Add new constraint for the table `employees_attendances_times`   
```sql  
ALTER TABLE employees_attendances_times
ADD CONSTRAINT app_full_id_nullability_check
CHECK (
  (record_type_initial IN (1, 6) AND app_full_id IS NULL)
  OR
  (record_type_initial NOT IN (1, 6) AND app_full_id IS NOT NULL)
);
```  