## Summary  
 1. Add a new table column `socket_disconnect_epoch` in the table `access_token` with the type BIGINT.     
 2. Add trigger function and trigger to have `app_full_id`   in the table `employees_attendances_times` NULL only for `record_type_initial` is 1 and 7 (offline and break) and in this function make sure that for other values of `record_type_initial` `app_full_id` is not null. This trigger will be called during insertion and update to `employees_attendances_times`.  
 3. Make default value for `record_type` from the table `employees_attendances_times` equal to corresponding `record_type_initial`.    
 4. Add a new column to the `settings` table with the name `max_idle_time` with the type BIGINT. When an employee is idle and this time is elapsed then system will do automatic clockout   
 5. Add new table `plan` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-03#table-plan)  
 6. Add the column `plan_id` that is reference to the table `plan` in the table `client`  
  
  
## table `plan`  
  
In this table, we will have all our plans.  
To understand currency codes: look https://www.iban.com/currency-codes  

```sql  
CREATE TABLE plan (
    id SERIAL PRIMARY KEY,
    currency_code VARCHAR(8) NOT NULL,  -- https://www.iban.com/currency-codes
    current_price NUMERIC(10, 2) NOT NULL, -- numbers with up to 8 digits before and 2 digits after the decimal point
    current_price_with_action NUMERIC(10, 2) NOT NULL, -- This can be less than current_price, will be set via a trigger
    default_settings_id INT NOT NULL,
    FOREIGN KEY (default_settings_id) REFERENCES settings(id)
);
```  
