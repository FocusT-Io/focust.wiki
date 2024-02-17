# Sql queries  
  
All queries are done atomically    
  
```sql  
-- 1. Check whether this session has online employee working (bound_user_is IS NOT NULL) 
SELECT bound_user_id FROM access_token WHERE id=25013 AND bound_user_id IS  NOT NULL;
```  