## Introduction  
  
 1. Add table task with following fields (int id, int organization_id [owner organization], short int status [will be predefined enum or can be extended])  
 2. Add table task_employee_assignees (int id, int employee_id [reference to bound_user, bound user cann be from organization], int task_id [reletaion to task], int time_done_by_this_employee)  
 3. host_user_attendance_time (int task_id nullable)
 4. access_token   -> add int task_id (relation and nullable)
  
  
## Corresponding SQL queries  
  
#### 1. Delete column `type_id` from the table `software`  
```sql
```    
  
```sql
```  
  
```sql  
```  
  
```sql
```  
  
