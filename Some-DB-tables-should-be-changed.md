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
    noty_address INT NOT NULL,
    noty_access_code VARCHAR(32) NOT NULL,
    deletion_epoch_sec BIGINT,  -- if this is not null, then this token is unvalidated (using logout or clockout), delete after 5 minutes
    login_type SMALLINT,
    FOREIGN KEY (user_id) REFERENCES core_user(id),
    FOREIGN KEY (parent_id) REFERENCES access_token2(id),
    FOREIGN KEY (bound_user_id) REFERENCES bound_user(id),
    FOREIGN KEY (notifier_id) REFERENCES notifier(id)
);
```  
