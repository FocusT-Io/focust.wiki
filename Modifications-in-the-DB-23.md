## Introduction  
  
 1. Delete column `is_auto_employee_set` from the table `host_user`   
 2. Delete column `organization_id` from the table `host_user`  
 3. Add INT `app_full_id` field/column to the `screenshot` table. This is referance to the table `app_full`. This field will replace `attendance_id` field when we are ready. This field finally will be not nulable.  
 4. Make the column `attendance_id` of the table `screenshot` nullable and on delete set this column null   
 5. We have to have predefined entry in the table `app`  
 6. We have to have predefined entry in the table `app_full`  
  
  
## Corresponding SQL queries  
  
#### 1 & 2. Dropping columns    
```sql
ALTER TABLE host_user
DROP COLUMN is_auto_employee_set,
DROP COLUMN organization_id;
```    
  
  
#### 3. Add INT `app_full_id` field/column to the `screenshot` table  
```sql  
ALTER TABLE screenshot
ADD COLUMN app_full_id integer REFERENCES app_full(id) ON DELETE SET NULL;
```   
###### Filling new column with data  
```sql
UPDATE screenshot s
SET app_full_id = aft.app_full_id
FROM app_full_times aft
WHERE s.attendance_id = aft.id;
```  
  
  
#### 4. Make the column `attendance_id` of the table `screenshot` nullable and on delete set this column null  
```sql  
-- 1. Make the column nullable (if it isn't already)
ALTER TABLE screenshot
ALTER COLUMN attendance_id DROP NOT NULL;

-- 2. Drop the existing foreign key constraint
ALTER TABLE screenshot
DROP CONSTRAINT fk_58991e41163dda15;

-- 3. Recreate the foreign key with ON DELETE SET NULL
ALTER TABLE screenshot
ADD CONSTRAINT fk_58991e41163dda15
FOREIGN KEY (attendance_id)
REFERENCES app_full_times(id)
ON DELETE SET NULL;
```  
  
  
#### 5.  predefined entry in the table `app`  
```sql  
INSERT INTO app (id, title)
VALUES (1, '___special___');
```  
  
  
#### 6. predefined entries in the table `app_full`  
```sql  
INSERT INTO app_full (id, app_id, image_path)
VALUES (1, 1, '___special___');
```   
  
  
  
## Some extra SQL queries we need  
  
#### temporary remove the column `attendance_id` from the table `screenshot`  
```sql
ALTER TABLE screenshot
DROP COLUMN attendance_id;
``` 
  
#### Drop the `app_full_times` table  
```sql  
DROP TABLE app_full_times;
```   
  
#### Recreate the `app_full_times` table  
```sql  
CREATE TABLE app_full_times (
    id                     SERIAL PRIMARY KEY,
    employee_id            INTEGER NOT NULL,
    epoch_time_in_sec      BIGINT  NOT NULL,
    end_time               BIGINT  NOT NULL DEFAULT 9223372036854775807,
    app_full_id            INTEGER NOT NULL,
    host_user_id           INTEGER,
    employee_activities_id INTEGER,
    color                  SMALLINT NOT NULL DEFAULT 4,
    is_dirty               BOOLEAN  NOT NULL DEFAULT false
);

-- Recreate indexes
CREATE UNIQUE INDEX app_full_times_employee_start_epoch_host_user_id_unique
    ON app_full_times (employee_id, epoch_time_in_sec, host_user_id);

CREATE INDEX idx_3e2301719092ffa4 ON app_full_times(host_user_id);
CREATE INDEX idx_app_full_times_app_full_id ON app_full_times(app_full_id);
CREATE INDEX idx_app_full_times_employee_id ON app_full_times(employee_id);
CREATE INDEX idx_app_full_times_endtime ON app_full_times(end_time);
CREATE INDEX idx_app_full_times_epochtimeinsec ON app_full_times(epoch_time_in_sec);

-- Recreate foreign key constraints
ALTER TABLE app_full_times
ADD CONSTRAINT fk_735fed6f8c03f15c FOREIGN KEY (employee_id) REFERENCES bound_user(id) ON DELETE CASCADE;

ALTER TABLE app_full_times
ADD CONSTRAINT fk_735fed6f778a744b FOREIGN KEY (app_full_id) REFERENCES app_full(id) ON DELETE CASCADE;

ALTER TABLE app_full_times
ADD CONSTRAINT fk_3e2301719092ffa4 FOREIGN KEY (host_user_id) REFERENCES host_user(id) ON DELETE SET NULL;
```  
  
#### Add `attendance_id` back to `screenshot` with foreign key  
```sql  
ALTER TABLE screenshot
ADD COLUMN attendance_id INTEGER;

ALTER TABLE screenshot
ADD CONSTRAINT fk_58991e41163dda15
FOREIGN KEY (attendance_id) REFERENCES app_full_times(id) ON DELETE SET NULL;

CREATE INDEX idx_58991e41163dda15 ON screenshot(attendance_id);
```  
  
  
  
## Some extra notes  
 1. color for offline is 16  
 2. color for break is 96  
 3. color in case of idle is  (112 + current_app_color)  
