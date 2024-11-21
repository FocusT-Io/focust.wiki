
## Introduction  

 1. We will have a new table `partners_tokens` (I already created it)       
 2. add a new unique constraint (user_id, login_type, restrict_duplicate, host_user_id) in the table `access_token` (I already did it, take into account on your code)  
 2. delete the field `last_host_user_id` from the `bound_user` table  
  
## Creation of the table `clock_records`  
  
```sql
CREATE TABLE partners_tokens (
    id SERIAL PRIMARY KEY,
    parent_id INT DEFAULT NULL,
    token VARCHAR(32) UNIQUE NOT NULL,
    plan_id INT NOT NULL,
    max_count INT NOT NULL CHECK (max_count > 0),
    used_count INT NOT NULL DEFAULT 0 CHECK (used_count >= 0),
    FOREIGN KEY (parent_id) REFERENCES partners_tokens(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (plan_id) REFERENCES plan(id)
);
```

## Adding a new unique constraint in the access_token field  

```sql
ALTER TABLE access_token
ADD CONSTRAINT access_token_user_login_host_unique
UNIQUE (user_id, login_type, restrict_duplicate, host_user_id);
```