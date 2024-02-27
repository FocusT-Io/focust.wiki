```sql
create table notifications(
   id PRIMARY KEY SERIAL,
   type SMALLINT, -- not categorized app 1, 2, 
   app_id INT, -- foreign key app table
   organization_id INT, -- a foreign  key to organization
   action_done_epoch BIGINT
);
```