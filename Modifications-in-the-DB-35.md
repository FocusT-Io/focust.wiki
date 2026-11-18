## Introduction  
  
 1. Add a table `task_history_type` with the following fields ``SERIAL id``, ``TEXT title`` (not null). Then immediately insert the following entries into this table (1,'Create'), (2,'Modification'), (3,'Status Change'), (4,'Comment').  
 2. Add a table `project_history_type` with the following fields SERIAL id, TEXT title (not null). Then immediately insert the following entries into this table (1,'Create'), (2,'Modification'), (3,'Status Change').  
 3. Add a table `task_history` with the following fields SERIAL id, INTEGER task_id (reference to the id field of the table taks. not null), INTEGER user_id (reference to the field `id` of the table `core_user`. not null), BIGINT hist_epoch (not null), TEXT description (can be null), INTEGER parent_id (reference to parent task_history - this makes sense when we have comment to comment).  
 4. Add a table `project_history` with the following fields SERIAL id, INTEGER project_id (reference to the id field of the table project. not null), INTEGER user_id (reference to the field `id` of the table `core_user`. not null), BIGINT hist_epoch (not null).  
 
  
## Corresponding SQL queries  
  
####  1. Add a table `task_history_type`  
```sql
--- Create table
CREATE TABLE IF NOT EXISTS public.task_history_type (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL
);
--- Insert records
INSERT INTO public.task_history_type (id, title)
VALUES
    (1, 'Create'),
    (2, 'Modification'),
    (3, 'Status Change'),
    (4, 'Comment')
ON CONFLICT (id)
DO UPDATE SET
    title = EXCLUDED.title;
--- make sure that sequence for id is incremented
SELECT setval(
    pg_get_serial_sequence('public.task_history_type', 'id'),
    GREATEST(
        (SELECT MAX(id) FROM public.task_history_type),
        (SELECT last_value FROM public.task_history_type_id_seq)
    )
);
```  
  
#### 2. Add a table `project_history_type`  
```sql
--- create the table
CREATE TABLE IF NOT EXISTS public.project_history_type (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL
);
--- insert values
INSERT INTO public.project_history_type (id, title)
VALUES
    (1, 'Create'),
    (2, 'Modification'),
    (3, 'Status Change')
ON CONFLICT (id)
DO UPDATE SET
    title = EXCLUDED.title;

--- make sure that sequence for id is incremented
SELECT setval(
    pg_get_serial_sequence('public.project_history_type', 'id'),
    GREATEST(
        (SELECT MAX(id) FROM public.project_history_type),
        (SELECT last_value FROM public.project_history_type_id_seq)
    )
);
```
 