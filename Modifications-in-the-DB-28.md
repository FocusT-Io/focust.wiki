## Introduction  
  
 1. Add an INT column `time_diff_with_backend` to the table `host`. This field is not nullable; the default value is `0`     

  
  
## Corresponding SQL queries  
  
#### 1. Add a column `time_diff_with_backend` to the table `host`. This field can be null  
```sql
ALTER TABLE host
ADD COLUMN time_diff_with_backend INTEGER NOT NULL DEFAULT 0;
```    
