
## Introduction  
  
 1. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table `app_full_times` (see [query1](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#1-remove-unique-constraint-employee_id-end_time-from-the-table-app_full_times))  
 2. Add UNIQUE CONSTRAINT (employee_id, epoch_time_in_sec) to the table `app_full_times` (see [query2](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#2-add-unique-constraint-employee_id-epoch_time_in_sec-to-the-table-app_full_times))  
 3. Remove UNIQUE CONSTRAINT (bound_user_id, end_epoch) from the table `clock_records` (see [query3](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#3-remove-unique-constraint-bound_user_id-end_epoch-from-the-clock_records))  
 4. Add UNIQUE CONSTRAINT (bound_user_id, start_epoch) to the table `clock_records` (see [query4](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#4-add-unique-constraint-bound_user_id-start_epoch-to-the-table-clock_records))  
 5. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table `employees_attendances_times` (see [query5](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#5-remove-unique-constraint-employee_id-end_time-from-the-table-employees_attendances_times))  
 6. Add UNIQUE CONSTRAINT (employee_id, epoch_time_in_sec) to the table `employees_attendances_times` (see [query6](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#2-add-unique-constraint-employee_id-epoch_time_in_sec-to-the-table-app_full_times))  
 7. Add column `organization_id` to the table `host`, that is a reference to the column `id` of the table `organization` (see: see [query7](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#7-add-column-organization_id-to-the-table-host))  
 8. Add column `core_user_id` to the table `host`, that is a reference to the column `id` of the table `core_user` (see: see [query8](https://github.com/focustm/focust/wiki/Modifications-in-the-DB-17#8-add-column-core_user_id-to-the-table-host))  
 9. add `host_user_id` integer column to the table `app_full_times`, that is relation to `host_user` table  
10. add `host_user_id` integer column to the table `employees_attendances_times`, that is relation to `host_user` table  
11. add `host_user_id` integer column to the table `screenshot`, that is relation to `host_user` table  
12. delete `socket_disconnect_epoch` from `access_token` table  
  
  
## Some explanations  
  
 1. In case `core_user_id` of the `host` is not null, then the owner of the PC is that `core_user`  
 2. In case `core_user_id` is null, and `organization_id` is not null, then the owner of PC is organization, this means all admins of the organization can access/modify/administrate or change owner of the host/PC.  
 3. In case `core_user_id` and `organization_id` are null, but `client_id` is not null, then the PC belongs to client and only client admins can access/modify/administrate or change the owner of the PC.  
 4. In case  `core_user_id`, `organization_id` and `client_id` are null, then all employees that used the host are the owners of the PC and they are able access/modify/administrate or change the owner of the PC.  
  
  
## Corresponding SQL queries  
  
#### 1. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table `app_full_times`   
```sql  
ALTER TABLE app_full_times 
DROP CONSTRAINT app_full_times_employee_end_time_unique;
```  
  
#### 2. Add UNIQUE CONSTRAINT (employee_id, epoch_time_in_sec) to the table `app_full_times`    
```sql  
ALTER TABLE app_full_times 
ADD CONSTRAINT app_full_times_employee_epoch_time_unique 
UNIQUE (employee_id, epoch_time_in_sec);
```  
  
#### 3. Remove UNIQUE CONSTRAINT (bound_user_id, end_epoch) from the `clock_records`     
```sql  
ALTER TABLE clock_records 
DROP CONSTRAINT clock_records_bound_user_id_end_epoch_key;
```  
  
#### 4. Add UNIQUE CONSTRAINT (bound_user_id, start_epoch) to the table `clock_records`    
```sql  
ALTER TABLE clock_records 
ADD CONSTRAINT clock_records_bound_user_id_start_epoch_unique 
UNIQUE (bound_user_id, start_epoch);
```  
  
#### 5. Remove UNIQUE CONSTRAINT (employee_id, end_time) from the table `employees_attendances_times`   
```sql  
ALTER TABLE employees_attendances_times 
DROP CONSTRAINT attendances_employee_end_time_unique;
```  
  
#### 6. Add UNIQUE CONSTRAINT (employee_id, epoch_time_in_sec) to the table `employees_attendances_times`    
```sql  
ALTER TABLE employees_attendances_times 
ADD CONSTRAINT employees_attendances_times_employee_id_employees_attendances_times_unique 
UNIQUE (employee_id, epoch_time_in_sec);
```  
  
#### 7. Add column `organization_id` to the table `host`  
```sql  
ALTER TABLE host 
ADD COLUMN organization_id INT REFERENCES organization(id) ON DELETE SET NULL;
```  
  
#### 8. Add column `core_user_id` to the table `host`  
```sql  
ALTER TABLE host 
ADD COLUMN core_user_id INT REFERENCES core_user(id) ON DELETE SET NULL;
```  
  
#### 12. aa  
```sql  
ALTER TABLE access_token DROP COLUMN socket_disconnect_epoch;
```  
