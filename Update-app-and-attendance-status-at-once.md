```sql  
DO $$
DECLARE
  v_old_status SMALLINT;
  v_old_app_full_id INT;
  v_current_attendance_time_id INT; -- Declare variable to store current attendance time id
  v_current_app_full_time_id INT; -- Declare variable to store current app full time id
  v_new_attendance_time_id INT;
  v_new_app_full_time_id INT;
BEGIN
  -- Get the current 'record_type' for comparison
  SELECT employees_attendances_times.record_type INTO v_old_status
    FROM employees_attendances_times
    JOIN bound_user ON bound_user.current_attendance_time_id = employees_attendances_times.id
    WHERE bound_user.id = 10;

  -- Get current app id
  SELECT employees_apps_times.app_full_id INTO v_old_app_full_id
    FROM employees_apps_times
    JOIN bound_user ON bound_user.current_app_full_time_id = employees_apps_times.id
    WHERE bound_user.id = 10;

  -- Get the current_attendance_time_id and current_app_full_time_id for bound_user with id = 10
  SELECT current_attendance_time_id, current_app_full_time_id 
  INTO v_current_attendance_time_id, v_current_app_full_time_id
  FROM bound_user
  WHERE id = 10;

  -- Conditional INSERT for attendance time
  IF v_old_status IS NULL OR v_old_status != 5 THEN
    -- Update 'end_time' for the previous record
    UPDATE employees_attendances_times
    SET end_time = 1708796225
    WHERE employee_id = 10 AND id = v_current_attendance_time_id;

    -- Insert new attendance time record
    INSERT INTO employees_attendances_times (employee_id, epoch_time_in_sec, record_type)
    VALUES(10, 1708796225, 5) RETURNING id INTO v_new_attendance_time_id;
  END IF;

  -- Conditional INSERT for app time
  IF v_old_app_full_id IS NULL OR v_old_app_full_id != 707 THEN
    -- Update 'end_time' for the previous app time record
    UPDATE employees_apps_times
    SET end_time = 1708796225
    WHERE employee_id = 10 AND id = v_current_app_full_time_id;

    -- Insert new app time record
    INSERT INTO employees_apps_times (employee_id, app_full_id, epoch_time_in_sec)
    VALUES(10, 707, 1708796225) RETURNING id INTO v_new_app_full_time_id;
  END IF;

  -- Update 'bound_user' table with new IDs if necessary
  UPDATE bound_user
    SET current_attendance_time_id = COALESCE(v_new_attendance_time_id, current_attendance_time_id),
        current_app_full_time_id = COALESCE(v_new_app_full_time_id, current_app_full_time_id),
        current_app_id=957
    WHERE id = 10;
END $$;
```  


```sql  
DO $$
DECLARE
  v_old_status SMALLINT;
  v_old_app_full_id INT;
  v_new_attendance_time_id INT;
  v_new_app_full_time_id INT;
BEGIN
  -- Get the current 'record_type' for comparison
  SELECT employees_attendances_times.record_type INTO v_old_status 
    FROM employees_attendances_times 
    JOIN bound_user ON bound_user.current_attendance_time_id = employees_attendances_times.id 
    WHERE bound_user.id = 11;

  -- Get current app id
  SELECT employees_apps_times.app_full_id INTO v_old_app_full_id 
    FROM employees_apps_times 
    JOIN bound_user ON bound_user.current_app_full_time_id = employees_apps_times.id 
    WHERE bound_user.id = 11;
    
  -- Conditional INSERT for attendance time
  IF v_old_status IS NULL OR v_old_status != 2 THEN
    -- Update 'end_time' for the previous record
    UPDATE employees_attendances_times 
    SET end_time = 1708760472 
    WHERE employee_id = 11 AND id = bound_user.current_attendance_time_id;

    -- Insert new attendance time record
    INSERT INTO employees_attendances_times (employee_id, epoch_time_in_sec, record_type) 
    VALUES(11, 1708760472, 2) RETURNING id INTO v_new_attendance_time_id;
  END IF;

  -- Conditional INSERT for app time
  IF v_old_app_full_id IS NULL OR v_old_app_full_id != 123 THEN
    -- Update 'end_time' for the previous app time record
    UPDATE employees_apps_times 
    SET end_time = 1708760472 
    WHERE employee_id = 11 AND id = bound_user.current_app_full_time_id;

    -- Insert new app time record
    INSERT INTO employees_apps_times (employee_id, app_full_id, epoch_time_in_sec) 
    VALUES(11, 123, 1708760472) RETURNING id INTO v_new_app_full_time_id;
  END IF;
  
  -- Update 'bound_user' table with new IDs if necessary
  UPDATE bound_user 
    SET current_attendance_time_id = COALESCE(v_new_attendance_time_id, current_attendance_time_id),
        current_app_full_time_id = COALESCE(v_new_app_full_time_id, current_app_full_time_id),
        current_app_id=24
    WHERE id = 11;
END $$;
```  
