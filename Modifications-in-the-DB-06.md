## Summary  
 1. Add a new column `app_full_id` to the table `screenshot` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-06#add-a-new-column-app_full_id-to-the-table-screenshot)    
  
  
## Add a new column `app_full_id` to the table `screenshot`  
#### add the column  
```sql
ALTER TABLE screenshot
ADD COLUMN app_full_id INT,
ADD CONSTRAINT fk_screenshot_app_full_id FOREIGN KEY (app_full_id) REFERENCES app_full(id) ON DELETE SET NULL;
```  
  
#### Fill the column  
```sql
WITH screenshots AS (
    SELECT *
    FROM screenshot
)
UPDATE screenshots
SET app_full_id = COALESCE(
    (
        SELECT e.employee_id
        FROM employees_attendances_times e
        JOIN bound_user b ON e.employee_id = b.id
        WHERE b.id = screenshots.bound_user_id
        AND EXTRACT(EPOCH FROM TIMESTAMP screenshots.date) BETWEEN e.epoch_time_in_sec AND e.end_time
        LIMIT 1
    ),
    3840  -- Set to 3840 if no corresponding app_full_id is found
)
WHERE EXISTS (
    SELECT 1
    FROM (
        SELECT *
        FROM employees_attendances_times e
        JOIN bound_user b ON e.employee_id = b.id
    ) AS subquery
    WHERE subquery.id = screenshots.bound_user_id
    AND EXTRACT(EPOCH FROM TIMESTAMP screenshots.date) BETWEEN subquery.epoch_time_in_sec AND subquery.end_time
);
```