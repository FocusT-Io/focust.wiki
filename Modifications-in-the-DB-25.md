## Introduction  
  
 1. Add a column `max_keep_db_data_days` to the table `plan`   
 2. Add a column `max_keep_screenshots_days` to the table `plan`  
  
  
## Corresponding SQL queries  
  
#### 1. Add a column `max_keep_db_data_days` to the table `plan`    
```sql
ALTER TABLE plan
ADD COLUMN max_keep_db_data_days smallint NOT NULL DEFAULT 180;
```    
  
  
#### 2. Add a column `max_keep_screenshots_days` to the table `plan`    
```sql  
ALTER TABLE plan
ADD COLUMN max_keep_screenshots_days SMALLINT NOT NULL DEFAULT 90;
```   
