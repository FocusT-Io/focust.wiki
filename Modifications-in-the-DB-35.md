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
  
#### 3. Add a table `task_history`  
```sql
CREATE TABLE IF NOT EXISTS public.task_history (
    id SERIAL PRIMARY KEY,

    task_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    hist_epoch BIGINT NOT NULL,
    description TEXT,
    parent_id INTEGER,

    CONSTRAINT fk_task_history_task
        FOREIGN KEY (task_id)
        REFERENCES public.task(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_task_history_user
        FOREIGN KEY (user_id)
        REFERENCES public.core_user(id),

    CONSTRAINT fk_task_history_parent
        FOREIGN KEY (parent_id)
        REFERENCES public.task_history(id)
        ON DELETE CASCADE
);
CREATE INDEX IF NOT EXISTS idx_task_history_task_id
    ON public.task_history(task_id);

CREATE INDEX IF NOT EXISTS idx_task_history_user_id
    ON public.task_history(user_id);

CREATE INDEX IF NOT EXISTS idx_task_history_parent_id
    ON public.task_history(parent_id);

CREATE INDEX IF NOT EXISTS idx_task_history_hist_epoch
    ON public.task_history(hist_epoch);
```  
  
#### 4. Add a table `project_history`  
```sql
CREATE TABLE IF NOT EXISTS public.project_history (
    id SERIAL PRIMARY KEY,
    project_id INTEGER NOT NULL,
    user_id INTEGER NOT NULL,
    hist_epoch BIGINT NOT NULL,

    CONSTRAINT fk_project_history_project
        FOREIGN KEY (project_id)
        REFERENCES public.project(id)
        ON DELETE CASCADE,

    CONSTRAINT fk_project_history_user
        FOREIGN KEY (user_id)
        REFERENCES public.core_user(id)
);
CREATE INDEX IF NOT EXISTS idx_project_history_project_id
    ON public.project_history(project_id);

CREATE INDEX IF NOT EXISTS idx_project_history_user_id
    ON public.project_history(user_id);

CREATE INDEX IF NOT EXISTS idx_project_history_hist_epoch
    ON public.project_history(hist_epoch);
```
 