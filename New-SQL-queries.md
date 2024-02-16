# Get all organizations of the user  
  
```sql  
select bound_user.id as buser_id, organization.title as org from bound_user join organization on organization.id=bound_user.organization_id join core_user on core_user.id=bound_user.user_id where core_user.email='davit.kalantaryan@gmail.com';
```  