## Introduction  
  
To complete the salary calculation system we need some new tables and sometimes some new columns for already existing tables  
  
  
## table `employees_apps_times`
  
This table should be deleted  
  
  
## table `employees_attendances_times`  
  
Here we should have 2 more columns   
  
```js
1. record_type_initial  -- in case if manual record, this record can differ from final record_type
2. notification_id   -- relation to notification that made this record manual (for manual records)
```

## access_token  
  
Here we will have one more extra field `pc_unique_id`  
  
### SQL query to add this column  
  
```sql  
ALTER TABLE access_token ADD COLUMN pc_unique_id TEXT;
```  
  
  
## Table notifications  
  
see: https://github.com/focustm/focust/wiki/notifications-table  
  
  
## table bound_user  
  
### columns to be deleted  
  
```js
1. current_app_id
2. current_app_full_time_id
```
  
  
### Colum to add  
  
```js
1. access_token_id
```

