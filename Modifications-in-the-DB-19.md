## Introduction  
  
 1. Notifications will be used to handle bug reporting. Any modification is necessary take into account.        
 2. In all tables where we have boolean field `is_enabled`, add a new BIGINT column `disable_time`. This should be nullable. If this field is null, then the corresponding entry is not disabled, if this is null, then it is disabled.  
    
  
## Corresponding SQL queries  
  
#### 1. Add a table `bug_reports`    

  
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
  
#### 3. In all places `is_enabled` assign default value  
 For example in the core_user table
