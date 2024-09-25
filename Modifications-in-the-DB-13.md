## Introcuction 
We should add 5 fields to the table `employee_activities`. The fields are the following `fakeactivities` (int[]), `keyclickscount` (smallint), `mouseclickscount` (smallint), `mousemovescount` (smallint), `fakeactivitiescount` (smallint)  
  
  
## Summary  
 1. Add field (column) `fakeactivities`  
 2. Delete the column `last_apperance_epoch` of the table `host_user_user_stat`.   
  
  
## SQL queries  
  
#### Add field (column) `fakeactivities`  
```sql
ALTER TABLE employee_activities 
ADD COLUMN fakeactivities integer[] NOT NULL;
```
  
