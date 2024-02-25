```sql  
ALTER TABLE access_token2 DROP COLUMN user_id, DROP COLUMN bound_user_id;
ALTER TABLE access_token2 ADD COLUMN expires_at BIGINT;
UPDATE access_token2 set expires_at=((EXTRACT(EPOCH FROM NOW())::BIGINT)+14400);
ALTER TABLE access_token2 ALTER COLUMN expires_at SET NOT NULL;
```  