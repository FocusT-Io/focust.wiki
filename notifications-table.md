### SQL query to create  
  
```sql
CREATE TABLE notifications(
  id SERIAL PRIMARY KEY,
  related_notification_id INT,  -- in case if this notification is reply to other notification (employee asked for time and team lead action taken)
  type SMALLINT NOT NULL, -- see: https://github.com/focustm/focust/wiki/notifications-table#notification-types
  app_id INT, -- foreign key app table
  employee_id INT, -- an employee who created notification (manual time for example)
  user_id INT,  -- person who takes action
  organization_id INT,  -- organization related to this notification
  start_epoch  BIGINT,  -- if manual time request, then start time of this request
  end_epoch  BIGINT,  -- if manual time request
  record_type SMALLINT, -- in case notification is for manual time, record_type assigned by the coordinator
  creation_epoch BIGINT NOT NULL,  -- time when this notification
  action_done_epoch BIGINT,  -- the time when this notification confirmed or declined
  content VARCHAR(512),  -- the explanation of manual time
  is_confirmed BOOLEAN NOT NULL,
  FOREIGN KEY (app_id) REFERENCES app(id) ON DELETE CASCADE,
  FOREIGN KEY (employee_id) REFERENCES bound_user(id) ON DELETE CASCADE,
  FOREIGN KEY (user_id) REFERENCES core_user(id) ON DELETE CASCADE,
  FOREIGN KEY (organization_id) REFERENCES organization(id) ON DELETE CASCADE,
  UNIQUE (type, app_id, organization_id,is_confirmed)
);
```  
  
  
## notification types  
  
Important is that these codes should never change. We can add new codes but always in the end  
  
```js
1. ask_for_manual_time
2. reply_to_manual_time
3. new_app_for_organization  
4. app rated  
5. blacklisted application is used  
6. Reply to blackisted app used notification
```  
  
  
## notification about blacklisted application  
  
#### What we will have in the DB  
```js
type=5,
app_id= 11,   // let's assume that this is youtube
employee_id=3, // this is me
creation_epoch=1720159821,
content='employee Davit Kalantaryan used youtube - amot iran'
is_confirmed=false
```
  
#### Reply notification  
```js
type=6, 
related_notification_id=14,
employee_id=3,
user_id=1,
creation_epoch=1720259821,
content='akanjner@ dgel em'
is_confirmed=true
```  
  
@ArmenVardanyan, @armansargsyan, ես մտածում եմ, եթե `related_notification_id` null չի, ուրեմն confirmed notification է, դաժե եթե պատահմամբ `is_confirmen` false ենք թողել