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
DO $$
DECLARE
    v_old_status SMALLINT;
BEGIN
    -- Get the current 'current_attendance_status' for comparison
    SELECT current_attendance_status INTO v_old_status FROM bound_user WHERE id = 11 FOR UPDATE;

    -- Update 'bound_user' table
    UPDATE bound_user
    SET last_attendance_switch_epoch_time_in_sec = CASE
                                                       WHEN v_old_status != 1 THEN 1708212197
                                                       ELSE last_attendance_switch_epoch_time_in_sec
                                                   END,
        current_app_id = NULL,
        current_attendance_status = 1
    WHERE id = 11;

    -- If 'current_attendance_status' changes, insert into 'employees_attendance_transitions'
    IF v_old_status != 1 THEN
        INSERT INTO employees_attendance_transitions(employee_id, epoch_time_in_sec, record_type)
        VALUES (11, 1708212197, 1);
    END IF;
END $$;

```  