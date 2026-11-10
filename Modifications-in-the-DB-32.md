## Introduction  
  
 1. Add INTEGER `video_agent_id` to the table `host`. This field is a reference to the `id` field of the table `llagent` 
  
  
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