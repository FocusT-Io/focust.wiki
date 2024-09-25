## Introcuction 
We should add 5 fields to the table `employee_activities`. The fields are the following `fakeactivities` (int[]), `keyclickscount` (smallint), `mouseclickscount` (smallint), `mousemovescount` (smallint), `fakeactivitiescount` (smallint)  
  
  
## Summary  
 1. Add field (column) `fakeactivities` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-fakeactivities)    
 2. Add field (column) `keyclickscount` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-keyclickscount)   
 3. Add field (column) `mouseclickscount` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-mouseclickscount)  
 4. Add field (column) `mousemovescount` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-mousemovescount)  
 5. Add field (column) `fakeactivitiescount` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-13#add-field-column-fakeactivitiescount)  
  
  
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
  
#### Add field (column) `mouseclickscount`  
```sql
ALTER TABLE employee_activities 
ADD COLUMN mouseclickscount smallint NOT NULL;
```  
  
#### Add field (column) `mousemovescount`  
```sql
ALTER TABLE employee_activities 
ADD COLUMN mousemovescount smallint NOT NULL;
```  
  
#### Add field (column) `fakeactivitiescount`  
```sql
ALTER TABLE employee_activities 
ADD COLUMN fakeactivitiescount smallint NOT NULL;
```
