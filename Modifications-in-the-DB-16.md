
## Introduction  

 1. We will have a new table `partners_tokens` (I already created it)       
 2. add a new column `created_at_epoch` to the table `client` that has type bigint and is not nulable  
 3. add a new column `max_number_of_users` to the table `plan` that will have type int  
 4. add a new column `max_number_of_users_soft` to the table `client` that will have type int and that can not be bigger than `max_number_of_users` from corresponding plan  
 5. Add new boolean field to client the name can be `is_enabled`  
  
## Creation of the table `clock_records`  
  
```sql
CREATE TABLE partners_tokens (
    id SERIAL PRIMARY KEY,
    parent_id INT DEFAULT NULL,
    token VARCHAR(32) UNIQUE NOT NULL,
    plan_id INT NOT NULL,
    max_count INT NOT NULL CHECK (max_count > 0),
    used_count INT NOT NULL DEFAULT 0 CHECK ((used_count >= 0) AND (used_count<=max_count)),
    comment TEXT,
    FOREIGN KEY (parent_id) REFERENCES partners_tokens(id) ON DELETE CASCADE ON UPDATE CASCADE,
    FOREIGN KEY (plan_id) REFERENCES plan(id)
);
```

## Adding a new column `created_at_epoch`  to the table `client`  

```sql
ALTER TABLE client
ADD COLUMN created_at_epoch bigint;
UPDATE client
SET created_at_epoch = EXTRACT(EPOCH FROM created_at)::bigint;
ALTER TABLE client
ALTER COLUMN created_at_epoch SET NOT NULL;
```

## Adding a new column `max_number_of_users`  to the table `plan`  

```sql
ALTER TABLE plan
ADD COLUMN max_number_of_users int;
```

## Adding a new column `max_number_of_users_soft`  to the table `client`  

```sql
ALTER TABLE client
ADD COLUMN max_number_of_users_soft int;
```