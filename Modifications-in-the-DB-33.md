## Introduction  
  
 1. Add INTEGER `organization_id` to the table `project`. This field is a reference to the `id` field of the table `organization`. This field can not be null. For now, for all existing entries, set this field equal to 1  
 2. Add INTEGER `parent_id` to the table `project`. This field is a reference to the `id` field of the table `project`. This field can be NULL, which means that this is a root project.  
 3. Add BOOLEAN field `can_be_used_by_child_organizations`. Better that this is not nullable. This can have a default value true  
 4. Add a table `task_priority` with the following fields SERIAL id, TEXT title (not null), TEXT color (not null), TEXT description (can be null). Then immediately insert the following entries into this table (1,'Low','#1F883D'), (2,'Medium','#9A6700'), (3,'High','#CF222E'), (4,'Urgent','#BF3989').  
 5. Add a table `task_type` with the following fields SERIAL id, TEXT title (not null), TEXT color (not null), TEXT description (can be null). Then immediately insert the following entries into this table (1,'Task','#9A6700'), (2,'Bug','#CF222E'), (3,'Feature','#0969DA').  
 6. Add INTEGER `project_id` to the table `task`. This field is a reference to the `id` field of the table `project`. This field can not be null. For now, for all existing entries, set this field equal to 1. And if necessary create a dummpy project with id=1.  
 7. Add INTEGER `priority_id` to the table `task`. This field is a reference to the `id` field of the table `task_priority`. This field can not be null. For now, for all existing entries, set this field equal to 1 (Low priority)  
 8. Add INTEGER `type_id` to the table `task`. This field is a reference to the `id` field of the table `task_type`. This field can not be null. For now, for all existing entries, set this field equal to 1 (Task)
 9. Add a TEXT field `color` to the table `task_status`.  
 10. For the beginning, make `organization_id` in the table `task` nullable.  
 11. For the beginning, make `can_be_used_by_child_organizations` in the table `task` nullable.  
 12. Delete the table `issue`  
 13. Delete the table `issue_priority`  
 14. Delete the table `issue_status`  
 15. Delete the table `issue_type`  
 16. Delete the table `bad_software`  
 17. Delete the table `clock_records`  
  
  
## Corresponding SQL queries  
  
#### 1. Add INTEGER `video_agent_id` to the table `host`    
```sql
ALTER TABLE public.host
ADD COLUMN video_agent_id INTEGER,
ADD CONSTRAINT fk_host_video_agent
    FOREIGN KEY (video_agent_id)
    REFERENCES public.llagent(id);
```    
```sql
UPDATE public.host
SET video_agent_id = (SELECT id FROM public.llagent LIMIT 1)
WHERE video_agent_id IS NULL;
```
```sql
ALTER TABLE public.host
ALTER COLUMN video_agent_id SET NOT NULL;
```
```sql
CREATE INDEX idx_host_video_agent_id
ON public.host(video_agent_id);
```