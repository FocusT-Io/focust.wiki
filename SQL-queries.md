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
)
``` 
