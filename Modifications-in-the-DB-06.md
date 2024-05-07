## Summary  
 1. Add a new column `app_full_id` to the table `screenshot` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-06#add-a-new-column-app_full_id-to-the-table-screenshot)    
  
  
## Add a new column `app_full_id` to the table `screenshot`  
```sql
ALTER TABLE screenshot
ADD COLUMN app_full_id INT,
ADD CONSTRAINT fk_screenshot_app_full_id FOREIGN KEY (app_full_id) REFERENCES app_full(id) ON DELETE SET NULL;
```