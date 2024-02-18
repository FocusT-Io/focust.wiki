# Introduction  
  
For the time being, I'll keep the name old_name2, after the backend is changed accordingly, we will rename the tables.  
  
  
# A new 'app_categorization' table  
  
For the time being the name will be 'app_categorization2'  
See:  https://github.com/focustm/focust/wiki/employees-attendance-transitions-%E2%80%90-new-table-in-the-DB#creation-of-a-new-app-categorization-table   
  
  
# A new 'access_token' table  
  
For the time being the name will be 'access_token2'. This will be a replacement of the 'access_token' and 'second_token'.  
  
## Creation of this table  
  
```sql  
CREATE TABLE access_token2 (
    id SERIAL PRIMARY KEY,
    parent_id INT,
    user_id INT NOT NULL,
    bound_user_id INT,
    notifier_id INT,
    user_noty_address INT NOT NULL,
    user_noty_access_code VARCHAR(32) NOT NULL,
    deletion_epoch_sec BIGINT,  -- not null means this token is unvalidated (using logout or clockout)
    login_type SMALLINT,
    FOREIGN KEY (parent_id) REFERENCES access_token2(id) ON DELETE CASCADE,
    FOREIGN KEY (user_id) REFERENCES core_user(id) ON DELETE CASCADE,
    FOREIGN KEY (bound_user_id) REFERENCES bound_user(id),
    FOREIGN KEY (notifier_id) REFERENCES notifier(id)
);
```  
  
  
## Insert entry to this table  
  
```sql  
INSERT INTO access_token2 
(user_id, bound_user_id, notifier_id, noty_address, noty_access_code, deletion_epoch_sec, login_type, parent_id) 
VALUES (
 1, -- user_id: An integer representing the ID of the user associated with this token
 NULL, -- bound_user_id: An optional integer for the bound_user_id, NULL if not applicable
 NULL, -- notifier_id: An optional integer for the notifier_id, NULL if not applicable
 12345, -- noty_address: An integer representing the notification address (must be a non-null value)
 'exampleAccessCode', -- noty_access_code: A string representing the access code (must be a non-null value)
 NULL, -- deletion_epoch_sec: An optional bigint for the deletion epoch sec, NULL if the token is validated
 NULL, -- login_type: An optional smallint for the login type, NULL if not applicable
 NULL  -- parent_id: An optional integer for the parent token ID, NULL if this token has no parent
);
```  
