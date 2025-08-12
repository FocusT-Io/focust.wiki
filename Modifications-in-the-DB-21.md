## Introduction  
  
 1. Add `is_video_enabled` field/column to the `settings` table    
 2. Add `has_video` field/column to the `plan` table   
 3. Create a table `llagent`    
  
  
## Corresponding SQL queries  
  
#### 1. Add `is_video_enabled` field/column to the `settings` table    
```sql
ALTER TABLE settings
ADD COLUMN is_video_enabled boolean NOT NULL DEFAULT false;
```    