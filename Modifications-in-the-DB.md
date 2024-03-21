## Introduction  
  
To complete salary calculation system we need some new tables and sometimes some new columns for already existing tables  
  
  
## access_token  
  
Here we will have one more extra field `pc_unique_id`  
  
### SQL query to add this column  
  
```sql  
ALTER TABLE access_token ADD COLUMN pc_unique_id TEXT;
```  
  
  
## Table notifications  
  
see: https://github.com/focustm/focust/wiki/notifications-table  
