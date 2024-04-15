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