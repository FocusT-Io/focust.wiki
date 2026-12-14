## Introduction  
  
 1. Add a `TEXT` field `installer_file_name` to the table `installer_data`. This field shall be nullable.  
  
  
## Corresponding SQL queries  
  
#### 1. Add a `TEXT` field `installer_file_name` to the table `installer_data`    
```sql
ALTER TABLE installer_data
ADD COLUMN installer_file_name TEXT;
```  