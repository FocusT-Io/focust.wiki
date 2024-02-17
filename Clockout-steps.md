# Sql queries  
  
All queries are done atomically    
  
```sql  
-- 1. Lock DB  
BEGIN;

-- 2. Check whether this session has online employee working (bound_user_is IS NOT NULL) 
SELECT bound_user_id FROM access_token WHERE id=25013 AND bound_user_id IS  NOT NULL;

-- 3. After this 'ClockOutBoundUserNoLock' function is called  

-- 3.1 update 'access_token' for this employee 
UPDATE access_token SET bound_user_id = NULL WHERE bound_user_id = 11;

-- 3.2 Update 'bound_user' and insert 'employees_attendance_transitions'
UPDATE access_token SET bound_user_id = NULL WHERE bound_user_id = 11;

```  