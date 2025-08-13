## Introduction  
  
 1. Add `is_video_enabled` field/column to the `settings` table    
 2. Add `has_video` field/column to the `plan` table   
 3. Create a table `llagent`  
 4. Add field/column `llagent_id` to the table `core_user`.    
  
  
## Corresponding SQL queries  
  
#### 1. Add `is_video_enabled` field/column to the `settings` table    
```sql
ALTER TABLE settings
ADD COLUMN is_video_enabled boolean NOT NULL DEFAULT false;
```    
  
  
#### 2. Add `has_video` field/column to the `plan` table      
```sql
ALTER TABLE plan
ADD COLUMN has_video boolean NOT NULL DEFAULT false;
```   
  
  
#### 3. Create a table `llagent`        
```sql
CREATE TABLE llagent (
    id  SERIAL PRIMARY KEY,
    url TEXT UNIQUE NOT NULL
);
```   