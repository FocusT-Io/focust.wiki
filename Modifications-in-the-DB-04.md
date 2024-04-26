## Summary  
 1. Add a new column `software_id` to the table `host` (See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-04#new-column-software_id-to-the-table-host)   
 2. Add a new table `bad_software`  
 3. Remove the column `last_used_software_id` from the table `host_user`  
 4. Remove the column `roles` from the table `core_user`  
 5. Remove the column `token` from the table `core_user`  
 6. remove the column `reset_token` from the table `core_user`  
 7. Remove the column `reset_expires_at` from the table `core_user`  
 8. Remove the table `ll_ft_test04` (I think this was used by me for some tests, so remove should be safe)  
 9. Remove the table `ll_notifier` (I think this was used by me for some tests, so remove should be safe)  
 10. Remove the table `not_implemented`  
 11. Remove the column `access_token_id` from the table `bound_user`  
  
  
## New column `software_id` to the table `host`  
```sql
ALTER TABLE host
ADD COLUMN software_id INT,
ADD CONSTRAINT fk_host_software FOREIGN KEY (software_id) REFERENCES software(id) ON DELETE SET NULL;
```  
  
  
## Add a new table `bad_software`    
```sql
CREATE TABLE bad_software (
    id SERIAL PRIMARY KEY,
    host_id INT NOT NULL,
    username VARCHAR(32) NOT NULL,
    user_agent VARCHAR(256) NOT NULL,
    last_access BIGINT NOT NULL,
    FOREIGN KEY (host_id) REFERENCES host(id),
    UNIQUE (host_id, username)
);
```
