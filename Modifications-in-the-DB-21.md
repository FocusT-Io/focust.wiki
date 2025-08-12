## Introduction  
  
 1. Add `is_video_enabled` field/column to the `settings` table    
 2. Add `has_video` field/column to the `plan` table   
 3. Create a table `llagent`    
  
  
## Corresponding SQL queries  
  
#### 1. Delete `app_full_times_employee_epoch_unique` unique btree from `app_full_times`  
```sql
DROP INDEX app_full_times_employee_epoch_unique;
```    