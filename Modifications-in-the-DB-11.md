After we are ready this will be continued in the https://github.com/focustm/focust/wiki/Modifications-in-the-DB-12  
  

## Summary  
 1. Add a new INT type column `hostuser_id` to the table `access_token`. This column is a relation to the table `host_user`. This will be a replacement for the field `pc_unique_id`. The field `pc_unique_id` will be deleted later when we both are ready. See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-11#1-add-a-new-int-type-column-hostuser_id-to-the-table-bound_user    
 2. Make the column `last_apperance_epoch` of the table `host_user_user_stat` nullable. See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-11#2-make-the-column-last_apperance_epoch-of-the-table-host_user_user_stat-nullable    
  
  
## 1. Add a new INT type column `hostuser_id` to the table `bound_user`   
This is the replacement for the column `pc_unique_id`.  
  
#### sql  
```sql
ALTER TABLE access_token
ADD COLUMN hostuser_id INT,
ADD CONSTRAINT fk_access_token_hostuser_id
FOREIGN KEY (hostuser_id) REFERENCES host_user(id) ON DELETE SET NULL;
```  
  
  
## 2. Make the column `last_apperance_epoch` of the table `host_user_user_stat` nullable  
Next will be to delete this column at all  
  
#### sql
```sql
ALTER TABLE public.host_user_user_stat
ALTER COLUMN last_apperance_epoch DROP NOT NULL;
```