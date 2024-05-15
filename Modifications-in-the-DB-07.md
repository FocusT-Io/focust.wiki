## Summary  
 1. Add a new column `attendance_id` to the table `screenshot`. This will be related to the table `employees_attendances_times`. This field will be used by @ArmenVardanyan to implement screenshots filter by attendance category. (See: [1](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-07#add-attendance_id-column-to-the-table-screenshot))  
  
  
## 1. Add `attendance_id` column to the table `screenshot`  
#### add the column  
```sql
ALTER TABLE screenshot
ADD COLUMN attendance_id INT,
ADD CONSTRAINT fk_screenshot_employees_attendances_times_id FOREIGN KEY (attendance_id) REFERENCES employees_attendances_times(id) ON DELETE SET NULL;
```  
  
#### Fill the column  
```sql
UPDATE screenshot SET attendance_id = (
    SELECT e.id
    FROM employees_attendances_times e
    WHERE e.employee_id = screenshot.bound_user_id
      AND EXTRACT(EPOCH FROM screenshot.date) >= e.epoch_time_in_sec
      AND EXTRACT(EPOCH FROM screenshot.date) <= e.end_time
    LIMIT 1  -- Limits to the first found record if multiple are possible
)
WHERE EXISTS (
    SELECT 1
    FROM employees_attendances_times e
    WHERE e.employee_id = screenshot.bound_user_id
      AND EXTRACT(EPOCH FROM screenshot.date) >= e.epoch_time_in_sec
      AND EXTRACT(EPOCH FROM screenshot.date) <= e.end_time
);
```
```sql
UPDATE screenshot
SET app_full_id = 3840  -- this is fictive app with the name 'unknown'
WHERE app_full_id IS NULL;
```  
  
#### Make column not nulable  
```sql
ALTER TABLE screenshot
ALTER COLUMN app_full_id SET NOT NULL;
```