## Summary  
 1. Add a new column `software_id` to the table `host` (See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-04#new-column-software_id-to-the-table-host)   
 2. Remove the column `last_used_software_id` from the table `host_user`  
 3. Remove the column `roles` from the table `core_user`  
 4. Remove the column `token` from the table `core_user`  
 5. remove the column `reset_token` from the table `core_user`  
 6. Remove the column `reset_expires_at` from the table `core_user`  
  
  
## New column `software_id` to the table `host` 
