## Introduction  
  
 1. Delete `app_full_times_employee_epoch_unique` unique btree from `app_full_times`        
 2. Add new unique btree that will be (employee_id,epoch_time_in_sec,host_user_id) for `app_full_times`.   
 3. Delete `access_token_unique_constraint` unique btree from `access_token`  
 4. Add new unique btree that will be (bound_user_id, host_user_id, login_type, restrict_duplicate) for `access_token`.  
 5. Create a new table `payment_history`  