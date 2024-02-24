# Introduction  
  
This table contains full info about an app used by employees.  
  
  
# Queries  
  
  
## Create app_full table  
  
```sql  
CREATE TABLE app_full (
    id SERIAL PRIMARY KEY, 
    app_id INT NOT NULL,
    app_image_path TEXT NOT NULL,
    app_main_wnd_text TEXT NOT NULL,
    app_url TEXT NOT NULL,
    FOREIGN KEY (app_id) REFERENCES app(id),
    UNIQUE(app_id, app_image_path, app_main_wnd_text,app_url) -- This ensures that the combination is unique
);
```  
  
  
## Indexing app_id  
  
```sql  
CREATE INDEX idx_app_full_app_id ON app_full(app_id);
```  
  
  
## Create employees_apps_times table  
  
see: https://github.com/focustm/focust/wiki/02-employees-attendance-transitions#adding-end_time-column-to-the-table-employees_apps_times  
  
```sql  
CREATE TABLE employees_apps_times (
    id SERIAL PRIMARY KEY,
    employee_id INT NOT NULL,
    app_full_id INT NOT NULL,
    epoch_time_in_sec BIGINT NOT NULL,
    end_time BIGINT,
    FOREIGN KEY (employee_id) REFERENCES bound_user(id),
    FOREIGN KEY (app_full_id) REFERENCES app_full(id)
);
```  
  
  
## Indexing employee_id and app_full_id  
  
```sql  
CREATE INDEX idx_employees_apps_times_employee_id ON employees_apps_times(employee_id);
CREATE INDEX idx_employees_apps_times_app_full_id ON employees_apps_times(app_full_id);
CREATE INDEX idx_employees_apps_times_index01
ON employees_apps_times (employee_id, app_full_id,epoch_time_in_sec, end_time);
```  
  
  
## Create a function that will be executed during removal from employees_apps_times  
  
```sql  
CREATE OR REPLACE FUNCTION delete_app_full_if_unreferenced()
RETURNS TRIGGER AS $$
BEGIN
    -- Check if there are no more references in employees_apps_times to the app_full_id
    IF NOT EXISTS (SELECT 1 FROM employees_apps_times WHERE app_full_id = OLD.app_full_id) THEN
        -- Delete the unreferenced app_full entry
        DELETE FROM app_full WHERE id = OLD.app_full_id;
    END IF;
    RETURN OLD;
END;
$$ LANGUAGE plpgsql;
``` 
  
  
## Create a trigger that will call above function  
  
```sql  
CREATE TRIGGER after_employee_app_time_delete
AFTER DELETE ON employees_apps_times
FOR EACH ROW
EXECUTE FUNCTION delete_app_full_if_unreferenced();
```  
  
  
# Example of using these tables  
  
## Insert into app_full  
  
```sql  
INSERT INTO app_full (app_id, app_image_path, app_main_wnd_text, app_url) 
VALUES (61, '/path/to/image.jpg', 'wnd text', 'https://facebook.com');
```  
  
  
## Insert into employees_apps_times  
  
```sql  
INSERT INTO employees_apps_times (employee_id, app_full_id, epoch_time_in_sec) 
VALUES (11, 1, EXTRACT(EPOCH FROM NOW())::BIGINT);
```  
  
  
## Example of getting employees apps for the last hour  
  
```sql  
SELECT *
FROM employees_apps_times  
WHERE employee_id = 11 
  AND epoch_time_in_sec BETWEEN (EXTRACT(EPOCH FROM NOW())::BIGINT -3600) AND EXTRACT(EPOCH FROM NOW())::BIGINT
ORDER BY epoch_time_in_sec ASC;
```   
  
or  
  
```sql  
SELECT to_timestamp(employees_apps_times.epoch_time_in_sec), 
    app_full.image_path, app_full.main_wnd_text, app_full.url
FROM employees_apps_times  
JOIN app_full ON app_full.id=employees_apps_times.app_full_id 
WHERE employees_apps_times.employee_id = 11 
  AND employees_apps_times.epoch_time_in_sec BETWEEN (EXTRACT(EPOCH FROM NOW())::BIGINT -3600) AND EXTRACT(EPOCH FROM NOW())::BIGINT
ORDER BY employees_apps_times.epoch_time_in_sec ASC;
``` 