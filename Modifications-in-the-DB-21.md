## Introduction  
  
 1. Add `is_video_enabled` field/column to the `settings` table    
 2. Add `has_video` field/column to the `plan` table   
 3. Create a table `llagent`  
 4. Add field/column `llagent_id` to the table `core_user`.    
 5. Add SMALLINT field `keep_video_days` field/column to the `settings` table (default value is 7)  
 6. Add SMALLINT field `max_keep_video_days` field/column to the `plan` table (default value is 7)  
  
  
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
  
  
#### 4. Add field/column llagent_id to the table core_user    
```sql
-- 1. Add the column (nullable by default)
ALTER TABLE core_user
ADD COLUMN llagent_id integer;

-- 2. Add the foreign key constraint with ON DELETE SET NULL
ALTER TABLE core_user
ADD CONSTRAINT fk_core_user_llagent
FOREIGN KEY (llagent_id)
REFERENCES llagent(id)
ON DELETE SET NULL;
```  
  
  
#### 5. Add SMALLINT field `keep_video_days` field/column to the `settings` table (default value is 7)      
```sql
ALTER TABLE settings
ADD COLUMN keep_video_days SMALLINT NOT NULL DEFAULT 7;
```    
  
  
#### 6. Add SMALLINT field `max_keep_video_days` field/column to the `plan` table (default value is 7)      
```sql
ALTER TABLE plan
ADD COLUMN max_keep_video_days SMALLINT NOT NULL DEFAULT 7;
```    