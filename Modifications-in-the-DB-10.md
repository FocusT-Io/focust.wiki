## Summary  
 1. Change the ranges for the columns `record_type` and `record_type_initial` in the table `employees_attendances_times`. See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-10#1-change-the-ranges-for-the-columns-record_type-and-record_type_initial-in-the-table-employees_attendances_times   
 2. Add the field `is_software_visible` in the table `settings`. See: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-10#2-add-the-field-is_software_visible-in-the-table-settings   
 3. Add a new `BIGINT` field `creation_epoch` in the table `screenshot` this will be a replacement for the field `date`.   
  
  
## 1. Change the ranges for the columns `record_type` and `record_type_initial` in the table `employees_attendances_times`  
  
#### Introduction  
we need to have [1-11]   instead of [1-7]
  
#### sql  
```sql  
-- Drop the existing check constraints
ALTER TABLE employees_attendances_times DROP CONSTRAINT employees_attendance_transitions_record_type_check;
ALTER TABLE employees_attendances_times DROP CONSTRAINT record_type_initial_check;

-- Add the new check constraints
ALTER TABLE employees_attendances_times
ADD CONSTRAINT employees_attendance_transitions_record_type_check CHECK (record_type >= 1 AND record_type <= 11);

ALTER TABLE employees_attendances_times
ADD CONSTRAINT record_type_initial_check CHECK (record_type_initial >= 1 AND record_type_initial <= 11);
```  
  
  
## 2. Add the field `is_software_visible` in the table `settings`   
  
```sql
ALTER TABLE settings
ADD COLUMN is_software_visible boolean;
```