## Dublicates  
```sql
SELECT
    core_user.first_name,
    core_user.last_name,
    COUNT(*) AS duplicate_count
FROM
    core_user
JOIN
    bound_user ON bound_user.user_id = core_user.id
JOIN
    organization ON organization.id = bound_user.organization_id
JOIN
    client ON client.id = organization.client_id
WHERE
    client.id = 24
GROUP BY
    core_user.first_name, core_user.last_name
HAVING
    COUNT(*) > 1;
```
  
  
## Check versions  
  
### Check all users with software version  
```sql
select host_user.id as huid, core_user.first_name as name, core_user.last_name as surname, software_version.major, software_version.minor, software_version.patch from core_user
join bound_user on bound_user.user_id=core_user.id
join host_user on host_user.id=bound_user.last_host_user_id
join software on software.id=host_user.last_used_software_id
join software_version on software_version.id=software.version_id
join organization on organization.id=bound_user.organization_id
join client on client.id=organization.client_id
where client.id=24;
```
  
### All employees with normal software 
```sql
select core_user.first_name as name, core_user.last_name as surname, bound_user.last_host_user_id
from core_user
join bound_user on bound_user.user_id=core_user.id
join organization on organization.id=bound_user.organization_id
join client on client.id=organization.client_id
where client.id=24 and bound_user.last_host_user_id is not null;
```  
  
  
## Users with different SIDs  
```sql
select * from host_user;
```