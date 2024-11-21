
## Introduction  

 1. We will have a new table `partners_tokens` (I already created it)       
 2. add new column created_at_epoch that has type bigint and is not nulable  
  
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

## Adding a new column `created_at_epoch`  to the table `client`  

```sql
ALTER TABLE client
ADD COLUMN created_at_epoch bigint;
UPDATE client
SET created_at_epoch = EXTRACT(EPOCH FROM created_at)::bigint;
ALTER TABLE client
ALTER COLUMN created_at_epoch SET NOT NULL;
```