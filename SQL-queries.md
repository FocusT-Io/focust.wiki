## Deallocate all prepared queries  
  
```sql  
DEALLOCATE ALL;
```  
  
  
## get organizations with parents. LEFT JOIN example    
  
  
```sql  
select childo.id as org_id, childo.parent_id, childo.title as org_name, parento.title as parent_name  from organization childo left join  organization parento on childo.parent_id=parento.id  join client on client.id=childo.client_id where client.id=24;
```  
  
  
## To get whether the user has permission to download client specific installer  
  
#### Prepare query  
   
```sql
PREPARE client_admin_query(text) AS
-- Query for client admin
SELECT client.code, client.default_organization_id 
FROM client 
JOIN client_role ON client_role.client_id = client.id 
JOIN core_user ON core_user.id = client_role.user_id 
JOIN access_token ON access_token.user_id = core_user.id 
WHERE client.id = 1 AND client_role.role > 1 AND access_token.token = $1
UNION
-- Query for platform admin
SELECT client.code, client.default_organization_id  
FROM platform_role
JOIN core_user ON core_user.id = platform_role.user_id 
JOIN access_token ON access_token.user_id = core_user.id 
CROSS JOIN client 
WHERE client.id = 1 AND platform_role.role >= 2 AND access_token.token = $1;
```  
  
#### Execute prepared query  
  
```sql 
EXECUTE client_admin_query('valid_token_here');
```  
  
#### Clean prepared query  
  
When we are done with tests  
  
```sql
DEALLOCATE client_admin_query;
```
  
## Get all interested frontends for given bound_user 
  
```sql  
WITH RECURSIVE organization_hierarchy AS (
  SELECT id, parent_id
  FROM organization
  WHERE id = 81 -- Replace :given_organization_id with the specific organization ID you're starting from
  UNION ALL
  SELECT o.id, o.parent_id
  FROM organization o
  INNER JOIN organization_hierarchy oh ON o.id = oh.parent_id
)
SELECT c.*
FROM connection c
INNER JOIN organization_hierarchy oh ON c.organization_id = oh.id;
```  
  
## Unknown  
  
```sql  
with recursive ancestors as (
    select
        organization.id as org_id,
        organization.parent_id,
        connection.access_token_id
    from
        organization
    inner join
        connection on connection.organization_id = organization.id
    where
       organization.id = 87   -- this corresponds to organization_id of bound user being changed
    union all

    select
        m.id as org_id,
        m.parent_id,
        c.access_token_id
    from 
        organization m
    inner join
        ancestors a on m.id = a.parent_id
    inner join
        connection c on c.organization_id = m.id
)
select
    *
from
    ancestors;
``` 
  
  
## get all bases  
  
```sql
SELECT 
    0 AS is_client, organization_role.role, organization_role.organization_id, organization.title 
FROM organization_role 
JOIN core_user ON core_user.id = organization_role.user_id 
JOIN access_token ON access_token.user_id=core_user.id 
JOIN organization ON organization.id = organization_role.organization_id 
WHERE access_token.token = 'valid_token'

UNION

SELECT 
    1 AS is_client, client_role.role, organization.id, organization.title 
FROM client_role 
JOIN core_user ON core_user.id = client_role.user_id 
JOIN client ON client.id = client_role.client_id 
JOIN access_token ON access_token.user_id=core_user.id 
JOIN organization ON organization.client_id = client.id 
WHERE organization.parent_id IS NULL AND access_token.token = 'valid_token';
```
  
  
## autoregister users of the client  
  
```sql
select core_user.id as coreus_id, bound_user.id as buser_id, organization.title as organization, core_user.first_name as name, core_user.last_name as surname from core_user join bound_user on bound_user.user_id=core_user.id join organization on organization.id=bound_user.organization_id join client on client.id=organization.client_id where client.id=24 and core_user.is_auto_register = true;
```
  
  
## delete bound user  
  
```sql
delete from bound_user where id = 110;
```
  
  
## delete all sessions of the user  
  
```sql
delete from access_token using core_user where core_user.id=access_token.user_id and core_user.id = 95;
```  
  
  
## Organization of user currently working on  
  
### Organization  
  
```sql  
select access_token.id as token_id, organization.title as organization, core_user.first_name as user_name, core_user.last_name as user_surname from access_token join bound_user on bound_user.id=access_token.bound_user_id join core_user on core_user.id=access_token.user_id join organization on organization.id=bound_user.organization_id where core_user.email='davit.kalantaryan@dev.focust.ai';
```
  
  
## employee_times table  
  
### Creation of the table  
  
```sql  
CREATE TABLE employee_times (
    id SERIAL PRIMARY KEY,
    employee_id INT NOT NULL,
    epoch_time_in_sec BIGINT NOT NULL,
    record_type INT NOT NULL CHECK (record_type BETWEEN 1 AND 4),
    FOREIGN KEY (employee_id) REFERENCES bound_user(id)
);
```  
  
### Adding new column (field) to bound_user  
  
```sql  
ALTER TABLE bound_user
ADD COLUMN employees_current_attendance_status INT;
```  
  
### Set the correct value for newly added   
  
```sql  
UPDATE bound_user
SET employees_current_attendance_status = CASE
    WHEN current_app_id IS NULL THEN 2  -- Clocked out
    ELSE 1  -- Clocked in
END;
```  
### Add constraint on the new field  
  
```sql  
ALTER TABLE bound_user
ALTER COLUMN employees_current_attendance_status SET NOT NULL,
ADD CONSTRAINT check_attendance_status
CHECK (employees_current_attendance_status BETWEEN 1 AND 3);  -- 1<->clockedIn, 2<->clockedOut, 3<->InBreak
```  
  
### Function to check that a correct insertion is done  
  
```sql  
CREATE OR REPLACE FUNCTION check_employee_time_insertion()
RETURNS TRIGGER AS $$
DECLARE
    current_status INT;
BEGIN
    -- Retrieve the current attendance status for the employee
    SELECT employees_current_attendance_status INTO current_status
    FROM bound_user
    WHERE id = NEW.employee_id;

    IF NEW.record_type = 1 AND current_status = 2 THEN
        -- Clockin (from clocked out only)
        UPDATE bound_user
        SET employees_current_attendance_status = 1
        WHERE id = NEW.employee_id;
    ELSIF NEW.record_type = 2 AND (current_status = 1 OR current_status = 3) THEN
        -- Clockout (from working or break)
        IF current_status = 3 THEN
            -- Insert a break end record before clocking out if in break
            INSERT INTO employee_times(employee_id, epoch_time_in_sec, record_type)
            VALUES (NEW.employee_id, NEW.epoch_time_in_sec, 4);
        END IF;
        -- Update status to clocked out
        UPDATE bound_user
        SET employees_current_attendance_status = 2
        WHERE id = NEW.employee_id;
    ELSIF NEW.record_type = 3 AND current_status = 1 THEN
        -- Go to break (from working)
        UPDATE bound_user
        SET employees_current_attendance_status = 3
        WHERE id = NEW.employee_id;
    ELSIF NEW.record_type = 4 AND current_status = 3 THEN
        -- End break (return to working)
        UPDATE bound_user
        SET employees_current_attendance_status = 1
        WHERE id = NEW.employee_id;
    ELSE
        -- If none of the conditions match, raise an exception
        RAISE EXCEPTION 'Invalid operation for employee % based on current attendance status %', NEW.employee_id, current_status;
        RETURN NULL; -- Stop the function execution and prevent the insert
    END IF;

    -- If all checks pass and operations succeed, allow the insert to proceed
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```  
  
### Trigger creation to be called before insertion into employee_times  
  
```sql  
CREATE TRIGGER before_employee_time_insert
BEFORE INSERT ON employee_times
FOR EACH ROW EXECUTE FUNCTION check_employee_time_insertion();
```  
  
  
### example of new user time insertion  
  
```sql  
INSERT INTO employee_times (employee_id, epoch_time_in_sec, record_type)
VALUES (102, 1704129992, 1);
```  
  
### example of getting employee time records  
  
```sql  
SELECT *
FROM employee_times
WHERE employee_id = 102 
  AND epoch_time_in_sec BETWEEN 1704129990 AND 1707326790
ORDER BY epoch_time_in_sec ASC;
```  
  
### prepare query etc.  
  
#### prepare  
```sql  
PREPARE find_employee_times (BIGINT, BIGINT, INT) AS
SELECT *
FROM employee_times
WHERE employee_id = $3
  AND epoch_time_in_sec BETWEEN $1 AND $2
ORDER BY epoch_time_in_sec ASC;
```  
  
#### execute  
```sql  
EXECUTE find_employee_times(1672444800, 1675123199, 123);
```  
  
#### free prepared query  
```sql  
DEALLOCATE find_employee_times;
```  
  
## Other  
  
```sql  
select access_token.id as acc_tok_id from access_token join core_user on core_user.id = access_token.user_id where core_user.id = 93; 
```  
  
```sql  
select core_user.id as user_id, bound_user.id as buser_id, core_user.email, core_user.first_name as name, core_user.last_name as lastName, organization.title as departament, organization.id as org_id, core_user.is_auto_register from core_user join bound_user on bound_user.user_id = core_user.id
join organization on organization.id=bound_user.organization_id join client on client.id = organization.client_id where client.id=24 and core_user.is_auto_register=true; 
```  
  
```sql  
select organization.id as org_id, organization.title as org_name from organization join client on client.id=organization.client_id where client.id=24; 
```  
  
```sql
select client.id as client_id, client.title as client, client_role.role, core_user.email from client join client_role on client_role.client_id=client.id join core_user on core_user.id=client_role.user_id;
```
