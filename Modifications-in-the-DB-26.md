## Introduction  
  
 1. Add a column `daily_break_time_remaining_in_seconds` to the table `bound_user`   
 2. Add unique index  
 3. Create a new table  
 4. Add a new column to the table `core_user`
 
  
  
## Corresponding SQL queries  
  
#### 1. Add a column `max_keep_db_data_days` to the table `plan`    
```sql
ALTER TABLE plan
ADD COLUMN max_keep_db_data_days SMALLINT NOT NULL DEFAULT 180;
```    
  
  
#### 2. Add a column `max_keep_screenshots_days` to the table `plan`    
```sql  
DO $$
BEGIN
  IF NOT EXISTS (
    SELECT 1
    FROM pg_indexes
    WHERE 
      schemaname = 'public' AND 
      tablename = 'hostuser_attendances_times' AND 
      indexname = 'hu_att_times_employee_id_host_user_id_epoch_time_in_sec_unique'
  ) THEN
    CREATE UNIQUE INDEX hu_att_times_employee_id_host_user_id_epoch_time_in_sec_unique
    ON hostuser_attendances_times (employee_id, host_user_id, epoch_time_in_sec);
  END IF;
END$$;
```   
  
### 3. Create a new table  
```sql
CREATE TABLE IF NOT EXISTS db_global_settings ( 
  id SERIAL PRIMARY KEY CHECK (id=1),  
  db_version INT NOT NULL  
);
```

### 4.  
```sql
ALTER TABLE core_user
ADD COLUMN reserved_bound_user_id INTEGER;
```
  
