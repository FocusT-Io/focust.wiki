## Introduction  
  
 1. Delete column `type_id` from the table `software`  
 2. Delete the table `software_type`  
 3. Add a table `installer_data`. Preliminary, this will have 2 columns `installer_id`, `organization_id`. Both of them are INTEGER    

  
  
## Corresponding SQL queries  
  
#### 1. Delete column `type_id` from the table `software`  
```sql
ALTER TABLE software
DROP CONSTRAINT fk_77d068cfc54c8c93;
```    
  
```sql
ALTER TABLE software
DROP CONSTRAINT software_unique_version_type_os;
```  
  
```sql  
ALTER TABLE software
ADD CONSTRAINT software_unique_version_os
UNIQUE (version_id, os_id);
```  
  
```sql
ALTER TABLE software
DROP COLUMN type_id;
```  
  
  
#### 2. Delete the table `software_type`  
```sql
DROP TABLE software_type;
```  
  
#### 3. Add a table `installer_data`. Preliminary, this will have 2 columns `installer_id`, `organization_id`. Both of them are INTEGER  
```sql
CREATE TABLE IF NOT EXISTS installer_data (
    id SERIAL PRIMARY KEY,
    organization_id INT NOT NULL,
    installer_id BIGINT NOT NULL UNIQUE
);
```

