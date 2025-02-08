# related issues  
 1. https://github.com/focustm/p01-general/issues/318  
 2. https://github.com/focustm/p01-llbackend/issues/227  
 3. https://github.com/focustm/backend/issues/195  
  
# Steps  
 1. stop 2 servers (llbackend and backend)  
 2. manually set all actual `employees_attendances_times` to offline (record_type=1). See: https://github.com/focustm/focust/wiki/Databasa-refactoring#manually-set-all-actual-employees_attendances_times-to-offline-record_type1  
 3. dump/backup database  
 4. run pre c++ queries. See: https://github.com/focustm/p01-llbackend/issues/227#issuecomment-2633426674  
 5. run the c++ application to refactor the DB  
 6. run post c++ queries. See: https://github.com/focustm/p01-llbackend/issues/227#issuecomment-2633492697  
  
# results  
  
## before  
```psql  
focust=# select count(*) from employees_attendances_times;
  count
---------
 6375369
(1 row)

focust=#
```  
  
## after    
```psql  
focust=# select count(*) from employees_attendances_times;
  count
---------
 436575
(1 row)

focust=#
```  
  
## app_full_times now  
```psql 
focust=# select count(*) from app_full_times;
  count
---------
 6240862
(1 row)

focust=#
```
  
# corresponding SQL queries  
  
## manually set all actual `employees_attendances_times` to offline (record_type=1)  
```sql  
UPDATE employees_attendances_times SET record_type=1 WHERE end_time=9223372036854775807;
```  