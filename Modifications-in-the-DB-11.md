## Summary  
 1. Add a new INT type column `hostuser_id` to the table `bound_user`. This column is a relation to the table `host_user`. This will be a replacement for the field `pc_unique_id`. The field `pc_unique_id` will be deleted later when we both are ready.  
  
  
## 1. Add a new INT type column `hostuser_id` to the table `bound_user`   
  
#### sql  
```sql
ALTER TABLE access_token
ADD COLUMN hostuser_id INT,
ADD CONSTRAINT fk_access_token_hostuser_id
FOREIGN KEY (hostuser_id) REFERENCES host_user(id) ON DELETE SET NULL;
```