## Summary  
 1. Add a new table column `socket_disconnect_epoch` in the table `access_token`    
 2. Add trigger function and trigger to have `app_full_id`   in the table `employees_attendances_times` NULL only for `record_type_initial` is 1 and 7 (offline and break) and in this function make sure that for other values of `record_type_initial` `app_full_id` is not null. This trigger will be called during insertion and update to `employees_attendances_times`.  
 3. Make default value for `record_type` from the table `employees_attendances_times` equal to corresponding `record_type_initial`.    
