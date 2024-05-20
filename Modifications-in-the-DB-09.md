## Summary  
 1. Add a new column `client_id` in the table `core_user`. See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-09#1-add-a-new-column-client_id-in-the-table-core_user   
  
  
## 1. Add a new column `client_id` in the table `core_user`  
  
#### Introduction  
This will be a nullable table. For the users not being null there is no possibility to add them as bound_user (employee) to other clients.  
All autoregistered users should have this field  
When a client is deleted all related users should be deleted  
  
#### sql  
```sql  
ALTER TABLE core_user
ADD COLUMN client_id INT,
ADD CONSTRAINT fk_core_user_client_id FOREIGN KEY (client_id) REFERENCES client(id) ON DELETE CASCADE;
```  