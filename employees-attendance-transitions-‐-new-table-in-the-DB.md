# Introduction  
  
Currently in our system an employee (that is bound_user table in the DB) can have the following attendance statuses:  
 1. clocked-in and working (code is equal to 1)  
 2. clocked-out  (code is equal to 2)  
 3. clocked-in but in break (code is equal to 3)  
  
The commands to make a transition between this states the following 4 commands should be executed:  
 1. make clock-in (code is equal to 1)  
 2. make clock-out (code is equal to 2)  
 3. start break (code is equal to 3)  
 4. finish break (code is equal to 4)  
  
The history of these 4 commands will be kept in the table `employees_attendance_transitions`. This table should have the following columns:  
 1. id SERIAL PRIMARY KEY    
 2. employee_id INT NOT NULL  -- relation to bound_user  
 3. epoch_time_in_sec BIGINT NOT NULL  
 4. record_type INT NOT NULL CHECK (record_type BETWEEN 1 AND 4)  
  
Insertion to `employees_attendance_transitions` will be performed from "Bound User Check" REST call callback (current path in URL is: "api/bound-user-check"). Insertion to `employees_attendance_transitions` will have some restrictions. The following list is the restrictions:  
 1. make clock-in is possible if employees (bound_users) attendance status is clocked-out (code=2)  
 2. make clock-out is possible if employees (bound_users) attendance status is clocked-in (code=1) or in-break (code=3).  
 3. start break command is possible if employees (bound_users) attendance status is clocked-in (code=1)  
 4. stop break command is possible if employees (bound_users) attendance status is in-break (code=3)  
 5. any insertion to `employees_times` is possible if `epoch_time_in_sec` (that is the UNIX time of the command execution) is bigger or equal to employees (bound_users) last command execution epoch.  
  
We have to have these restrictions at the level of the DB. Here the corresponding queries are provided to have them at the level of DB.  
Another important notice each employee should have 2 additional fields responsible for the employee's current attendance status as well there should be a BIGINT field responsible for the last attendance status transition command.   
  
  
# Creation of employees_attendance_transitions table  
  
```sql  
CREATE TABLE employees_attendance_transitions (
    id SERIAL PRIMARY KEY,
    employee_id INT NOT NULL,
    epoch_time_in_sec BIGINT NOT NULL,
    record_type INT NOT NULL CHECK (record_type BETWEEN 1 AND 4),
    FOREIGN KEY (employee_id) REFERENCES bound_user(id)
);
```  
  
  
# Adding 2 extra fields (columns) fro employee (bound_user table)  
  
```sql  
ALTER TABLE bound_user 
ADD COLUMN current_attendance_status INT, 
ADD COLUMN last_attendance_switch_epoch_time_in_sec BIGINT;
```  
  
  
# Set the correct value for newly added columns (current_attendance_status and last_attendance_epoch_time_in_sec)  
  
```sql  
UPDATE bound_user
SET last_attendance_switch_epoch_time_in_sec = EXTRACT(EPOCH FROM NOW())::BIGINT, 
    current_attendance_status = CASE
        WHEN current_app_id IS NULL THEN 2  -- Clocked out
        ELSE 1  -- Clocked in
    END;
```  
  
  
# Add constraint on the new columns  
  
```sql  
BEGIN;

ALTER TABLE bound_user
ALTER COLUMN current_attendance_status SET NOT NULL;

ALTER TABLE bound_user
ADD CONSTRAINT check_attendance_status CHECK (current_attendance_status BETWEEN 1 AND 3);

ALTER TABLE bound_user
ALTER COLUMN last_attendance_switch_epoch_time_in_sec SET NOT NULL;

COMMIT;
```  
  
  
# Indexing of bound_user id  
  
```sql  
CREATE INDEX bound_user_id_idx ON bound_user(id);  -- for now this is optional
```  
  
  
# Function to check that a correct insertion to employees_attendance_transitions table is done  
  
```sql  
CREATE OR REPLACE FUNCTION check_employees_attendance_transitions_insertion()
RETURNS TRIGGER AS $$
DECLARE
    current_status INT;
BEGIN
    -- Retrieve the current attendance status for the employee
    SELECT current_attendance_status INTO current_status
    FROM bound_user
    WHERE id = NEW.employee_id;

    IF NEW.record_type = 1 AND current_status = 2 THEN
        -- Clockin (from clocked out only)
        UPDATE bound_user
        SET current_attendance_status = 1, last_attendance_switch_epoch_time_in_sec = NEW.epoch_time_in_sec 
        WHERE id = NEW.employee_id;
    ELSIF NEW.record_type = 2 AND (current_status = 1 OR current_status = 3) THEN
        -- Update status to clocked out
        UPDATE bound_user
        SET current_attendance_status = 2, last_attendance_switch_epoch_time_in_sec = NEW.epoch_time_in_sec 
        WHERE id = NEW.employee_id;
    ELSIF NEW.record_type = 3 AND current_status = 1 THEN
        -- Go to break (from working)
        UPDATE bound_user
        SET current_attendance_status = 3, last_attendance_switch_epoch_time_in_sec = NEW.epoch_time_in_sec 
        WHERE id = NEW.employee_id;
    ELSIF NEW.record_type = 4 AND current_status = 3 THEN
        -- End break (return to working)
        UPDATE bound_user
        SET current_attendance_status = 1, last_attendance_switch_epoch_time_in_sec = NEW.epoch_time_in_sec 
        WHERE id = NEW.employee_id;
    ELSE
        -- If none of the conditions match, raise an exception
        RAISE EXCEPTION 'Invalid operation for employee % based on current attendance status %', NEW.employee_id, current_status;
        RETURN NULL; -- Stop the function execution and prevent the insert
    END IF;

    -- If all checks pass and operations succeed, allow the insert to proceed
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```  
  
  
# Trigger creation to be called before insertion into employees_attendance_transitions  
  
```sql  
CREATE TRIGGER trigger_on_before_insert_employees_attendance_transitions
BEFORE INSERT ON employees_attendance_transitions 
FOR EACH ROW EXECUTE FUNCTION check_employees_attendance_transitions_insertion();
```  
  
  
# example of new user attendance transition insertion to employees_attendance_transitions table  
  
```sql  
INSERT INTO employees_attendance_transitions (employee_id, epoch_time_in_sec, record_type)
VALUES (102, 1704129992, 1);
```  
  
  
# example of getting employee attendance transitions records  
  
```sql  
SELECT *
FROM employees_attendance_transitions 
WHERE employee_id = 102 
  AND epoch_time_in_sec BETWEEN (EXTRACT(EPOCH FROM NOW())::BIGINT -3600) AND EXTRACT(EPOCH FROM NOW())::BIGINT
ORDER BY epoch_time_in_sec ASC;
```  
  
  
  
# prepare/execute/remove query for getting employee attendance transitions records  
  
## preparee
```sql  
PREPARE find_employees_attendance_transitions (BIGINT, BIGINT, INT) AS
SELECT *
FROM employees_attendance_transitions 
WHERE employee_id = $3
  AND epoch_time_in_sec BETWEEN $1 AND $2
ORDER BY epoch_time_in_sec ASC;
```  
  
## execute  
```sql  
EXECUTE find_employees_attendance_transitions((EXTRACT(EPOCH FROM NOW())::BIGINT -3600), EXTRACT(EPOCH FROM NOW())::BIGINT, 102);
```  
  
## free prepared query  
```sql  
DEALLOCATE find_employees_attendance_transitions;
```