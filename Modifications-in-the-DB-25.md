## Introduction  
  
 1. Add a column `max_keep_db_data_days` to the table `plan`   
 2. Add a column `max_keep_screenshots_days` to the table `plan`  
 3. Add a column `is_software_enabled` to the table `host_user`  
 4. Add a column `is_online` to the table `access_token`  
  
  
## Corresponding SQL queries  
  
#### 1. Add a column `max_keep_db_data_days` to the table `plan`    
```sql
ALTER TABLE plan
ADD COLUMN max_keep_db_data_days SMALLINT NOT NULL DEFAULT 180;
```    
  
  
#### 2. Add a column `max_keep_screenshots_days` to the table `plan`    
```sql  
ALTER TABLE plan
ADD COLUMN max_keep_screenshots_days SMALLINT NOT NULL DEFAULT 90;
```   
  
  
#### 3. Add a column `is_software_enabled` to the table `host_user`  
```sql
ALTER TABLE host_user
ADD COLUMN is_software_enabled BOOLEAN NOT NULL DEFAULT true;
```  
  
  
#### 4. Add a column `is_online` to the table `access_token`  
```sql
ALTER TABLE access_token
ADD COLUMN is_online boolean NOT NULL DEFAULT true;
```
