## Get all organizations of the user  
  
```sql  
select bound_user.id as buser_id, organization.title as org from bound_user join organization on organization.id=bound_user.organization_id join core_user on core_user.id=bound_user.user_id where core_user.email='davit.kalantaryan@gmail.com';  
```  
  
  
## Get all access tokens of the user  
  
### Only some fields  
```sql  
select access_token.id as acc_token_id, access_token.login_type from access_token join core_user on core_user.id=access_token.user_id where core_user.email='davit.kalantaryan@gmail.com';
```  
  
## All fields  
```sql  
select access_token.* from access_token join core_user on core_user.id=access_token.user_id where core_user.email='davit.kalantaryan@gmail.com';
```  
  
  
## Delete all software generated access tokens  
  
```sql  
delete from access_token using core_user where core_user.id=access_token.user_id and core_user.email='davit.kalantaryan@gmail.com' and access_token.login_type=1;
```  
  
  
## Find bound user of this session  
  
```sql  
select bound_user_id from access_token where access_token.id=25016;
```  
## Find a session where this bound_user works  
  
```sql  
select access_token.* from access_token where access_token.bound_user_id=3 and access_token.id!=25016;
```  
  
  
## Clockout bound user  
  
```sql  
UPDATE bound_user SET current_app_id = NULL WHERE id = 3;
```  
  
### Find old and clockout to insert new one  
```sql
BEGIN;

-- Lock the row in access_token to prevent other transactions from modifying it
SELECT true from core_user JOIN bound_user ON bound_user.user_id=core_user.id 
JOIN access_token ON access_token.user_id=core_user.id 
WHERE bound_user.id=3 AND access_token.id=25013 FOR UPDATE;

-- check if has permission to access this bound user (id=3)
SELECT bound_user_id FROM access_token WHERE id = 25013 FOR UPDATE;

-- Check if this bound user works from another session
SELECT access_token.id FROM access_token JOIN bound_user ON bound_user.id=access_token.bound_user_id WHERE bound_user.id=3;

-- Now, assuming you've determined bound_user_id is 10 (from application logic or the above SELECT)
-- Proceed with your updates knowing the access_token row is locked
UPDATE bound_user SET current_app_id = NULL WHERE id = 10;
UPDATE access_token SET bound_user_id = 11 WHERE id = 25013;

COMMIT;
```