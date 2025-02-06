## To get all bound users using the first name  
  
```sql  
SELECT 
  bound_user.id AS buid,
  (core_user.first_name || ' ' || core_user.last_name) AS full_name,
  core_user.email 
FROM core_user 
LEFT JOIN bound_user ON bound_user.user_id=core_user.id 
WHERE core_user.first_name ILIKE 'hrant%';
```  