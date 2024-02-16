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