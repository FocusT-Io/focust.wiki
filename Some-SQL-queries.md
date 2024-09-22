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
    client.id = 24 AND core_user.is_auto_register = true
GROUP BY
    core_user.first_name, core_user.last_name
HAVING
    COUNT(*) > 1;
```
```sql
select core_user.id as uid, bound_user.id as buid, core_user.is_auto_register, core_user.email
from core_user
join bound_user on bound_user.user_id=core_user.id
where core_user.first_name='Nina' and core_user.last_name='Ghukasyan';
```
  
  
## Check versions  
  
### Check all users with software version  
```sql
UPDATE host_user
SET last_used_software_id = h.software_id
FROM host h
WHERE host_user.host_id = h.id;
```
```sql
select 
    host_user.id as huid, host.hostname, core_user.first_name as name, 
    core_user.last_name as surname, software_version.major, 
    software_version.minor, software_version.patch 
from core_user
join bound_user on bound_user.user_id=core_user.id
join host_user on host_user.id=bound_user.last_host_user_id
join host on host.id=host_user.host_id
join software on software.id=host.software_id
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
  
  
## List of users with normal software 
```sql
SELECT ROW_NUMBER() OVER (ORDER BY core_user.id) AS num,
    core_user.id AS user_id,
    host_user.id AS huser_id, 
    host_user.username AS host_username, 
    core_user.first_name, 
    core_user.last_name,
    host.hostname, 
    CASE
        WHEN core_user.is_auto_register = false THEN core_user.email
        ELSE 'autoregistered'
    END AS email,
    to_timestamp(host_user_user_stat.last_apperance_epoch) AS last_appearance
FROM host_user
JOIN host_user_user_stat ON host_user_user_stat.host_user_id = host_user.id
JOIN core_user ON core_user.id = host_user_user_stat.user_id
JOIN host ON host.id = host_user.host_id
ORDER BY core_user.id;
```
  
  
## List of software to be updated  
```sql
select 
    host.hostname, bad_software.username, 
    bad_software.user_agent, to_timestamp(bad_software.last_access) as lastAccess
from host
join bad_software on bad_software.host_id=host.id;
```
```sql
SELECT
    cu.first_name,
    cu.last_name,
    cu.is_auto_register,
    host.hostname,
    COALESCE(sv.major || '.' || sv.minor || '.' || sv.patch, 'Not Available') AS "soft version"
FROM
    core_user cu
JOIN
    bound_user bu ON bu.user_id = cu.id
JOIN
    organization org ON org.id = bu.organization_id
JOIN
    client cl ON cl.id = org.client_id
LEFT JOIN
    host_user hu ON hu.id = (SELECT host_user_id FROM host_user_user_stat WHERE user_id = cu.id ORDER BY last_apperance_epoch DESC LIMIT 1)
LEFT JOIN
    host ON host.id=hu.host_id
LEFT JOIN
    software sw ON sw.id = host.software_id
LEFT JOIN
    software_version sv ON sv.id = sw.version_id
WHERE
    cl.id = 24
    AND (sv.major IS NULL OR (sv.major || '.' || sv.minor || '.' || sv.patch < '9.0.30'));
```