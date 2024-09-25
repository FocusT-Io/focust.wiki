## Introcuction 
We should add 5 fields to the table `employee_activities`. The fields are the following `fakeactivities` (int[]), `keyclickscount` (smallint), `mouseclickscount` (smallint), `mousemovescount` (smallint), `fakeactivitiescount` (smallint)  
  
  
## Summary  
 1. Add field (column) `fakeactivities` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-fakeactivities)    
 2. Add field (column) `keyclickscount` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-fakeactivities)   
  
  
## SQL queries  
  
#### Add field (column) `fakeactivities`  
```sql
ALTER TABLE employee_activities 
ADD COLUMN fakeactivities integer[] NOT NULL;
```  
  
#### Add field (column) `keyclickscount`  
```sql
ALTER TABLE employee_activities 
ADD COLUMN keyclickscount smallint NOT NULL;
```
  
