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
```
