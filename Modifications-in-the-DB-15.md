
## Introduction  

 1. We will have a new table `clock_records` (I already created it)       
 2. delete the field `last_host_user_id` from the `bound_user` table  
  
## Creation of the table `clock_records`  
  
```sql
CREATE TABLE clock_records (
    id SERIAL PRIMARY KEY,
    host_user_id INT NOT NULL, 
    bound_user_id INT NOT NULL,
    start_epoch BIGINT NOT NULL, 
    end_epoch BIGINT NOT NULL DEFAULT 9223372036854775807, -- Corrected DEFAULT syntax
    FOREIGN KEY (host_user_id) REFERENCES host_user(id),
    FOREIGN KEY (bound_user_id) REFERENCES bound_user(id),
    UNIQUE (bound_user_id, end_epoch)
);
```