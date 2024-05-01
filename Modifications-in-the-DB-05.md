## Summary 
 1. Create table `notification_read_status` (see: https://github.com/focustm/focust/wiki/Modifications-in-the-DB-05#create-table-notification_read_status)     
  
  
## Create table `notification_read_status`  
```sql
CREATE TABLE notification_read_status (
    id SERIAL PRIMARY KEY,
    notification_id INT NOT NULL,
    user_id INT NOT NULL,
    read_epoch BIGINT,
    FOREIGN KEY (notification_id) REFERENCES notifications(id),
    FOREIGN KEY (user_id) REFERENCES core_user(id),
    UNIQUE (notification_id, user_id)
);
```