## Introduction  
  
To complete the salary calculation system we need some new tables and sometimes some new columns for already existing tables  
  
  
## Table notifications  
  
see: https://github.com/focustm/focust/wiki/notifications-table  
  
  
## table `employees_apps_times`
  
This table should be deleted  
  
  
## table `employees_attendances_times`  
  
Here we should have 2 more columns   
  
```js
1. record_type_initial SMALLINT -- in case of manual record, this record can differ from final record_type
2. notification_id INT  -- relation to notification that made this record manual (for manual records)
```
  
### SQL query  
  
```sql
ALTER TABLE employees_attendances_times 
ADD COLUMN record_type_initial SMALLINT, 
ADD COLUMN notification_id INT;

ALTER TABLE employees_attendances_times
ADD CONSTRAINT fk_notification_id
FOREIGN KEY (notification_id) REFERENCES notifications(id) ON DELETE SET NULL;
```

## access_token  
  
Here we will have 2 more extra fields  
  
```js  
1. pc_unique_id
2. noty_client_address
```  
  
### SQL query to add this column  
  
```sql  
ALTER TABLE access_token ADD COLUMN pc_unique_id TEXT;
```  
  
  
## table bound_user  
  
### columns to be deleted  
  
```js
1. current_app_id
2. current_app_full_time_id
```
  
```sql
ALTER TABLE bound_user DROP COLUMN current_app_full_time_id;
```
  
  
### Colum to add  
  
```js
1. access_token_id
```  
  
```sql
ALTER TABLE bound_user
ADD COLUMN access_token_id INT;

ALTER TABLE bound_user
ADD CONSTRAINT fk_bound_user_access_token_id
FOREIGN KEY (access_token_id) REFERENCES access_token(id) ON DELETE SET NULL;
```
  
  
## settings  
  
### add following fields  
  
```js
1. has_permission_for_personal_dashboard  BOOLEAN, -- platform default is true
2. has_permission_for_own_screenshots BOOLEAN,  -- platform default is false
3. has_permission_for_own_screenshots_delete BOOLEAN,  -- platform default is false
4. has_permission_for_own_times  BOOLEAN,    -- platform default is true
5. has_permission_to_delete_own_times  BOOLEAN,    -- platform default is true
6. has_permission_for_manual_time_request  BOOLEAN  -- platform default is true
```

