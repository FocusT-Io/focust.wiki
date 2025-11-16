## Introduction  
  
 1. Add a column `os_uuid` to the table `host`. This field can be null     

  
  
## Corresponding SQL queries  
  
#### 1. Add a column `os_uuid` to the table `host`. This field can be null  
```sql
ALTER TABLE host
ADD COLUMN os_uuid TEXT;
```    
