## Introduction  
  
 1. ~~Add a table `bug_reports`.~~      
 2. In all tables where we have boolean field `is_enabled`, add a new BIGINT column `disable_time`. This should be nullable. If this field is null, then the corresponding entry is not disabled, if this is null, then it is disabled.  
    
  
## Corresponding SQL queries  
  
#### 1. Add a table `bug_reports`    
```sql  
CREATE TABLE bug_reports (
    id SERIAL PRIMARY KEY,
    created_user_id INT NOT NULL REFERENCES core_user(id) ON DELETE CASCADE,
    type SMALLINT NOT NULL,
    creation_time BIGINT NOT NULL,
    employee_id INT REFERENCES bound_user(id) ON DELETE CASCADE,
    start_time BIGINT,
    end_time BIGINT,
    notification_id INT REFERENCES notifications(id) ON DELETE SET NULL
);
```  
  
#### 2. Add field `disable_time` 
```sql  
ALTER TABLE bound_user 
ADD COLUMN disable_time BIGINT;
```  
```sql  
ALTER TABLE core_user 
ADD COLUMN disable_time BIGINT;
```  
```sql  
ALTER TABLE client 
ADD COLUMN disable_time BIGINT;
```  
  
...   anything else?  
