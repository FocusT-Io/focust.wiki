# Deallocate all prepared queries  
  
```sql  
DEALLOCATE ALL;
```  
  
  
# list all triggers in the DB  
  
```sql  
SELECT
  n.nspname AS schema_name,
  c.relname AS table_name,
  t.tgname AS trigger_name,
  CASE t.tgtype::integer & 66
    WHEN 2 THEN 'BEFORE'
    WHEN 64 THEN 'INSTEAD OF'
    ELSE 'AFTER'
  END as trigger_timing,
  CASE
    WHEN (t.tgtype::integer & 4) = 4 THEN 'INSERT'
    WHEN (t.tgtype::integer & 8) = 8 THEN 'DELETE'
    WHEN (t.tgtype::integer & 16) = 16 THEN 'UPDATE'
  END as trigger_event,
  pg_get_triggerdef(t.oid) as trigger_definition
FROM pg_trigger t
JOIN pg_class c ON c.oid = t.tgrelid
JOIN pg_namespace n ON n.oid = c.relnamespace
WHERE t.tgenabled = 'O' AND NOT t.tgisinternal;
```  