## Summary  
 1. Add a new column `socket_disconnect_epoch` in the table `access_token` with the type BIGINT.     
 2. Add a new constraint in the table `employees_attendances_times` to have `app_full_id` NULL only for `record_type_initial` is 1 and 6 (offline and break) and for other values of `record_type_initial` the `app_full_id` is not null (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#add-new-constraint-for-the-table-employees_attendances_times).   
 3. Add new columns to the `settings` table with the names `max_idle_time` with the type BIGINT and `data_keep_duration_in_seconds` again with the type BIGINT (this column should not be nullable). When an employee is idle and more than `max_idle_time` time has elapsed then the system will do automatic lockout. Second filed is responsible for deleting old data.     
 4. Add new table `plan` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-plan)  
 5. Add the column `plan_id` that is reference to the table `plan` in the table `client`. This column should not be nullable.    
 6. Create table `software_version` (https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-software_version)   
 7. Create table `os` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-os)  
 8. Create table `software_type` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-software_type)   
 9. Create table `software` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-software)   
 10. Create table `host` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-host)  
 11. Create table `host_user` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-host_user)  
 12. Add a column `last_host_user_id` to the table `bound_user`  (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#new-column-in-the-table-bound_user)   
 13. Add table `platform_settings` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#platform_settings-table)   
 14. Make sure that `record_type_initial` column of the table `employees_attendances_times` has the same check for values like `record_type` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#record_type_initial-check)  
 15. Add a new column `restrict_dublicate` with the type BOOLEAN to the table `access_token`  
 16. Remove the UNIQUE constraint (bound_user_id, login_type) and add instead a new UNIQUE constraint with the following values (bound_user_id, login_type, restrict_dublicate). This will help to have more than one login to the personal dashboard per employee.    
 17. Add table `installer_url`  (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-installer_url)  
 18. Remove the `settings_id` column from the table `client`. Instead of this use `plan_id`->`settings_id`.  
 19. Create table `host_user_user_stat` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-host_user_user_stat)  
  
  
## More wishes (can be skipped for now)  
 1. Make the default value for `record_type` from the table `employees_attendances_times` equal to the corresponding `record_type_initial`.  
 2. Make the default value for `current_price_with_action` from the table `plan` equal to the corresponding `current_price`.  
  
  
## table `plan`  
  
In this table, we will have all our plans.  
To understand currency codes: look https://www.iban.com/currency-codes  

```sql  
CREATE TABLE plan (
    id SERIAL PRIMARY KEY,
    duration_in_seconds BIGINT,
    name VARCHAR(32) NOT NULL, -- for example 'basic'
    currency_code VARCHAR(8) NOT NULL,  -- https://www.iban.com/currency-codes
    current_price NUMERIC(10, 2) NOT NULL, -- 8 digits before and 2 digits after the decimal point
    current_price_with_action NUMERIC(10, 2) NOT NULL, -- Less or equal than current_price
    default_settings_id INT NOT NULL,  -- default employee settings id. Also maximums for some params
    FOREIGN KEY (default_settings_id) REFERENCES settings(id)
);
```  
  
  
## table `software_version`  
```sql  
CREATE TABLE software_version (
    id SERIAL PRIMARY KEY,
    major INT NOT NULL,
    minor INT NOT NULL,
    patch INT NOT NULL,
    comment VARCHAR(128),
    commit_hash VARCHAR(64),
    note VARCHAR(64),
    UNIQUE (major,minor,patch)
);
```  
  
  
## table `os`  
```sql  
CREATE TABLE os (
    id INT PRIMARY KEY,
    name VARCHAR(32) NOT NULL UNIQUE
);

INSERT INTO os (id, name)
VALUES
  (1, 'win_x64'),
  (2, 'macos'),
  (3, 'deb_linux');
```  
  
  
## table `software_type`  
```sql  
CREATE TABLE software_type (
    id INT PRIMARY KEY,
    name VARCHAR(32) NOT NULL UNIQUE
);

INSERT INTO software_type (id, name)
VALUES
  (1, 'dev_version'),
  (2, 'manual_login'),
  (3, 'auto_login'),
  (4, 'auto_login_minimal'),
  (5, 'auto_login_hidden');
```  
  
  
## table `software`  
```sql  
CREATE TABLE software (
    id SERIAL PRIMARY KEY,
    version_id INT NOT NULL,
    type_id INT NOT NULL, -- dev_version = 1, manual_login = 2, auto_login = 3, auto_login_minimal = 4, auto_login_hidden = 5
    os_id INT NOT NULL, -- win_x64 = 1, macos = 2, deb_linux = 3
    FOREIGN KEY (version_id) REFERENCES software_version(id),
    FOREIGN KEY (type_id) REFERENCES software_type(id),
    FOREIGN KEY (os_id) REFERENCES os(id),
    UNIQUE (version_id,type_id,os_id)
);
```  
  
  
## table `host`  
```sql  
CREATE TABLE host (
    id SERIAL PRIMARY KEY,
    unique_id VARCHAR(128) NOT NULL UNIQUE,
    ipv4 VARCHAR(64) NOT NULL,
    ipv6 VARCHAR(64) NOT NULL,
    hostname VARCHAR(64) NOT NULL,
    os_id INT NOT NULL,
    time_zone_iana_id VARCHAR(64) NOT NULL,
    client_id INT,
    FOREIGN KEY (os_id) REFERENCES os(id),
    FOREIGN KEY (client_id) REFERENCES client(id)
);
```  
  
  
## table `host_user`  
```sql  
CREATE TABLE host_user (
    id SERIAL PRIMARY KEY,
    host_id INT NOT NULL,
    last_used_software_id INT NOT NULL,
    is_network  BOOLEAN NOT NULL,
    user_sid VARCHAR(128) NOT NULL,
    username VARCHAR(32) NOT NULL,
    full_name VARCHAR(128) NOT NULL,
    last_apperance_epoch BIGINT NOT NULL,
    organization_id INT,
    FOREIGN KEY (host_id) REFERENCES host(id),
    FOREIGN KEY (last_used_software_id) REFERENCES software(id),
    FOREIGN KEY (organization_id) REFERENCES organization(id),
    UNIQUE (host_id, user_sid)
);
```  
  
  
## New column in the table bound_user  
```sql
ALTER TABLE bound_user
ADD COLUMN last_host_user_id INT,
ADD CONSTRAINT fk_bound_user_host_user FOREIGN KEY (last_host_user_id) REFERENCES host_user(id) ON DELETE SET NULL;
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
  
  
## table `installer_url`  
```sql  
CREATE TABLE installer_url (
    id SERIAL PRIMARY KEY,
    file_path VARCHAR(1024) NOT NULL,
    url_path VARCHAR(128) NOT NULL,
    expire_epoch  BIGINT NOT NULL
);
```  
  
  
## table `host_user_user_stat`  
```sql  
CREATE TABLE host_user_user_stat (
    id SERIAL PRIMARY KEY,
    host_user_id INT NOT NULL,
    user_id INT NOT NULL,
    last_apperance_epoch BIGINT NOT NULL,
    FOREIGN KEY (host_user_id) REFERENCES host_user(id),
    FOREIGN KEY (user_id) REFERENCES core_user(id)
);
```
  
  
## column `plan_id` in the table `client`  
```sql
ALTER TABLE client ADD COLUMN plan_id INT;

ALTER TABLE client
ADD CONSTRAINT fk_client_plan_id
FOREIGN KEY (plan_id) REFERENCES plan(id) ON DELETE SET NULL;
```