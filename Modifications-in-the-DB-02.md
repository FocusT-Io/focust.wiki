## Introduction  
We have to make some more modifications in order  
 1. In the DB level make sure that there is only 1 clock-in ``access_token``  
 2. In the DB level make sure that there are only 1 open ``employees_attendances_times``  
 3. Search necessary timeslice faster in the table ``employees_attendances_times``   
  
## Add unique constraint on access_token table  
This will help to make sure that employee works only from one place  
### SQL  
```sql
ALTER TABLE access_token
ADD CONSTRAINT bound_user_id_login_type_unique UNIQUE (bound_user_id, login_type);
```   
   
## New table for employee mouse/keyboard activity  
```sql
CREATE TABLE employee_activities (
    id SERIAL PRIMARY KEY,
    keyclicks SMALLINT[] NOT NULL,
    mouseclicks SMALLINT[] NOT NULL,
    mousemoves SMALLINT[] NOT NULL,
    keystrokes VARCHAR(256) 
);
```