# Introduction  
  
See: https://docs.google.com/presentation/d/1Y6hNrMKv12x-M7hAtdZ45BMp77OoX8SHkKS2GDq3W6E/edit#slide=id.g2b9e4a895bc_0_0  
Currently in our system an employee (that is bound_user table in the DB) can have the following attendance statuses:  
 1. $\color{#c2bfbb}{\textsf{offline}}$      light grey  (RGB[194,191,187], #c2bfbb)  
 2. $\color{#5dd05d}{\textsf{productive}}$   green       (RGB[93,208,93], #5dd05d)  
 3. $\color{#f47a70}{\textsf{unproductive}}$ red         (RGB[244,122], #f47a70)  
 4. $\color{#ffdb4d}{\textsf{neutral}}$      yellow      (RGB[255,219,77], #ffdb4d)  
 5. $\color{#add8e6}{\textsf{unknown}}$      light blue  (RGB[173,216], #add8e6)  
 6. $\color{#cfb5db}{\textsf{in break}}$     soft purple (RGB[207,181,219], #cfb5db)  
 7. $\color{#ffc107}{\textsf{idle}}$         amber       (RGB[255,193,7], #ffc107)  
  
We will have a new table in our DB, that will keep employees' attendance statuses switch time and the status that was started after the switch  
  
  
# Creation of a new app categorization table  
  
We have the following categories for apps (@ArmenVardanyan I kept old values)   
  
 1. $\color{#5DD05D}{\textsf{productive}}$   green       (RGB[93,208,93], #5DD05D)  
 2. $\color{#FFDB4D}{\textsf{neutral}}$      yellow      (RGB[255,219,77], #FFDB4D)  
 3. $\color{#F47A70}{\textsf{unproductive}}$ red         (RGB[244,122], #F47A70)  
 4. $\color{#ADD8E6}{\textsf{unknown}}$      light blue  (RGB[173,216], #ADD8E6)  

  
See: https://github.com/focustm/focust/wiki/app_full-table-creation  
  
  
```sql  
CREATE TABLE app_categorization2 (
    id SERIAL PRIMARY KEY, 
    app_id INT NOT NULL,
    organization_id INT NOT NULL,
    category SMALLINT NOT NULL CHECK (category BETWEEN 1 AND 4),
    UNIQUE(app_id, organization_id) -- This ensures that the combination of app_id and organization_id is unique
);

-- Create an index on the app_id column for efficient searches and joins
CREATE INDEX idx_app_categorization2_app_id ON app_categorization2(app_id);

-- Create an index on the organization_id column for efficient searches and joins
CREATE INDEX idx_app_categorization2_organization_id ON app_categorization2(organization_id);

-- Optionally, create an index on the category column for efficient sorting
CREATE INDEX idx_app_categorization2_category ON app_categorization2(category);


```  
   
  
# Creation of employees_attendance_transitions table  
  
See: https://github.com/focustm/focust/wiki/02-employees-attendance-transitions#adding-end_time-column-to-the-table-employees_attendance_transitions  
  
```sql  
CREATE TABLE employees_attendance_transitions (
    id SERIAL PRIMARY KEY,
    employee_id INT NOT NULL,
    epoch_time_in_sec BIGINT NOT NULL,
    end_time BIGINT,
    record_type SMALLINT NOT NULL CHECK (record_type BETWEEN 1 AND 7),
    FOREIGN KEY (employee_id) REFERENCES bound_user(id)
);
```  
  
```sql  
CREATE INDEX idx_employees_attendance_transitions_index01
ON employees_attendance_transitions (employee_id, epoch_time_in_sec, end_time);
```  
  
  
# Creation of 'employee_attendance_state' table  
  
```sql  
CREATE TABLE employee_attendance_state (
    int_value SMALLINT PRIMARY KEY CHECK (int_value BETWEEN 1 AND 7),
    name VARCHAR(20) NOT NULL UNIQUE,
    color VARCHAR(10) NOT NULL UNIQUE
);
``` 

## Insert all data to the table 'employee_attendance_state'
  
```sql  
INSERT INTO employee_attendance_state (int_value, name, color) VALUES 
(1, 'offline', '#c2bfbb'), 
(2, 'productive', '#5dd05d'), 
(3, 'unproductive', '#f47a70'), 
(4, 'neutral', '#ffdb4d'), 
(5, 'unknown', '#add8e6'), 
(6, 'in break', '#cfb5db'),
(7, 'idle', '#ffc107');
```  
  
  
# Adding 3 extra fields (columns) for employee ('bound_user' table)  
  
## Adding 3 extra fields and marking 'current_app_full_id' as reference to app_full
  
```sql  
ALTER TABLE bound_user 
ADD COLUMN current_attendance_status INT, 
ADD COLUMN last_attendance_switch_epoch_time_in_sec BIGINT,
ADD COLUMN current_app_full_id INT,
ADD CONSTRAINT fk_bound_user_app_full
FOREIGN KEY (current_app_full_id) 
REFERENCES app_full(id); 
```  
  
instead of this we will add 2 fields  
  
```sql  
ALTER TABLE bound_user 
ADD COLUMN current_attendance_time_id INT, 
ADD COLUMN current_app_full_time_id INT,
ADD CONSTRAINT fk_bound_user_employees_attendances_times
FOREIGN KEY (current_attendance_time_id) 
REFERENCES employees_attendances_times(id),
ADD CONSTRAINT fk_bound_user_employees_apps_times
FOREIGN KEY (current_app_full_time_id) 
REFERENCES employees_apps_times(id);
```  
  
## Set the correct value for newly added columns  
  
```sql  
UPDATE bound_user
SET last_attendance_switch_epoch_time_in_sec = EXTRACT(EPOCH FROM NOW())::BIGINT, 
    current_attendance_status = CASE
        WHEN current_app_id IS NULL THEN 1  -- offline
        ELSE 5  -- unknown
    END;
```  
  
  
## Add constraints on the new columns  
  
```sql  
BEGIN;

ALTER TABLE bound_user
ALTER COLUMN current_attendance_status SET NOT NULL;

ALTER TABLE bound_user
ADD CONSTRAINT check_attendance_status CHECK (current_attendance_status BETWEEN 1 AND 7);

ALTER TABLE bound_user
ALTER COLUMN last_attendance_switch_epoch_time_in_sec SET NOT NULL;

COMMIT;
```  
  
  
# Indexing of bound_user id (optional)  
  
```sql  
CREATE INDEX bound_user_id_idx ON bound_user(id);  -- for now this is optional
```  
  
  
# Function to check that a correct insertion to employees_attendance_transitions table    
  
```sql  
CREATE OR REPLACE FUNCTION check_employees_attendance_transitions_insertion()
RETURNS TRIGGER AS $$
DECLARE
    last_switch_time BIGINT;
BEGIN
    -- Retrieve the last attendance switch epoch time for the employee
    SELECT last_attendance_switch_epoch_time_in_sec INTO last_switch_time
    FROM bound_user
    WHERE id = NEW.employee_id;

    -- Check that the new record's epoch time is not before the last switch time
    IF NEW.epoch_time_in_sec < last_switch_time THEN
        RAISE EXCEPTION 'Invalid operation for employee %: new record time is before the last attendance switch time.', NEW.employee_id;
        RETURN NULL; -- Prevent the insert
    ELSE
        -- Update the bound_user table with the new attendance status and time
        UPDATE bound_user
        SET current_attendance_status = NEW.record_type, 
            last_attendance_switch_epoch_time_in_sec = NEW.epoch_time_in_sec
        WHERE id = NEW.employee_id;
    END IF;

    -- Allow the insert to proceed if no exceptions were raised
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```  
  
  
# Trigger to be called before insertion into employees_attendance_transitions  
  
```sql  
CREATE TRIGGER trigger_on_before_insert_employees_attendance_transitions
BEFORE INSERT ON employees_attendance_transitions 
FOR EACH ROW EXECUTE FUNCTION check_employees_attendance_transitions_insertion();
```  
  
  
# Example of new user attendance transition insertion to employees_attendance_transitions table  
  
```sql  
INSERT INTO employees_attendance_transitions (employee_id, epoch_time_in_sec, record_type)
VALUES (102, 1704129992, 1);
```  
  
  
# Example of getting employee attendance transitions records  
  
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