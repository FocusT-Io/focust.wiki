## Summary  
 1. Add a new table `employee_activities` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-02#new-table-for-employee-mousekeyboard-activity)  
 2. Add a new unique constraint on (bound_user_id, login_type)  for the table `access_token` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-02#add-unique-constraint-on-access_token-table)  
 3. Add a new column `employee_activities_id` to the table `employees_attendances_times` that will be relation to the newly added table `employee_activities`  
 4. Make default value 9223372036854775807 for the column `end_time` of the table `employees_attendances_times`  
 5. Make the column `end_time` of the table `employees_attendances_times` not nulable  
 6. Make the column `record_type_initial` of the table `employees_attendances_times` not nulable  
 7. Add a new unique constraint on (employee_id, end_time)  for the table `employees_attendances_times`   
 8. make the field `current_attendance_time_id` of the table `bound_user` not nulable. This means that creating new bound user means creating one offline attendance time for this bound user.  

## Introduction  
We have to make some more modifications in order  
 1. In the DB level make sure that there is only 1 clock-in ``access_token``  
 2. In the DB level make sure that there are only 1 open ``employees_attendances_times``  
 3. Search necessary timeslice faster in the table ``employees_attendances_times``   
  
## Add unique constraint on access_token table  
This will help to make sure that employee works only from one place  
### SQL  
```sql
ALTER TABLE access_token
ADD CONSTRAINT bound_user_id_login_type_unique UNIQUE (bound_user_id, login_type);
```   
   
## New table for employee mouse/keyboard activity  
```sql
CREATE TABLE employee_activities (
    id SERIAL PRIMARY KEY,
    keyclicks SMALLINT[] NOT NULL,
    mouseclicks SMALLINT[] NOT NULL,
    mousemoves SMALLINT[] NOT NULL,
    keystrokes VARCHAR(256) 
);
```
  
## Modifications of ``employees_attendances_times`` table  
 1. Add a new column `employee_activities_id` that is reference to `employee_activities` table  
 2. Make all NULL `record_type_initial` equal to the corresponding `record_type` and make `record_type_initial` not nulable.  
 3. Make all NULL `end_time` equal to 9223372036854775807 and make `end_time` not nulable  
 4. Make unique constraint for (employee_id,end_time) combination. This will make sure that we do not have more than one open attendance time per employee.  
  
### SQL queries
```sql
-- adding new column
ALTER TABLE employees_attendances_times
ADD COLUMN employee_activities_id INTEGER;
-- marking it as relation to employee_activities
ALTER TABLE employees_attendances_times
ADD CONSTRAINT fk_employee_activities_id
FOREIGN KEY (employee_activities_id)
REFERENCES employee_activities (id)
ON DELETE SET NULL;

-- assign value to all record_type_initia
UPDATE employees_attendances_times
SET record_type_initial = record_type
WHERE record_type_initial IS NULL;

-- assign values to all null end_times
UPDATE employees_attendances_times
SET end_time = 9223372036854775807
WHERE end_time IS NULL;

-- check for bad publications
SELECT employee_id, end_time, COUNT(*)
FROM employees_attendances_times
GROUP BY employee_id, end_time
HAVING COUNT(*) > 1;

-- some cleanup
DELETE FROM employees_attendances_times
WHERE epoch_time_in_sec >= end_time;

-- get rid of (employee_id,end_time) publications
DELETE FROM employees_attendances_times
WHERE id NOT IN (
  SELECT MAX(eat.id)
  FROM employees_attendances_times eat
  GROUP BY eat.employee_id, eat.end_time
  HAVING eat.end_time = 9223372036854775807
)
AND end_time = 9223372036854775807;

-- mark (employee_id,end_time) as unique
ALTER TABLE employees_attendances_times
ADD CONSTRAINT employee_end_time_unique UNIQUE (employee_id, end_time);

-- assign default value for end_time
ALTER TABLE employees_attendances_times
ALTER COLUMN end_time SET DEFAULT 9223372036854775807;

-- declare end_time as not null
ALTER TABLE employees_attendances_times
ALTER COLUMN end_time SET NOT NULL;

-- mark record_type_initial as not null
ALTER TABLE employees_attendances_times
ALTER COLUMN record_type_initial SET NOT NULL;
```
