## 1110 -> New notification for employee     

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 1110,   # Let's assume that 1110 means New notification for a employee
        related_notification_id: 1000, # in case there is no related notification, this field can be missing or negative
        type: 1, # let's assume that notification type 1 is for manual time request
        app: {
            id: 1023, 
            title: "chrome"
        }  # This is necessary in case of unknown (not graded) app notification. In case this is not necessary this can be missing or id negative
        boundUserId: 3,     # This is  employee_id 
        user_id: 2,  # This can be missing or negative if not needed
        organization_id: 2, 
        creation_epoch: 1712369917, 
        start_epoch: 1712359917,
        end_epoch: 1712364917,
        content: "For the selected time [start_epoch-end_epoch] I was on call with client, please make my time productive",
        action_done_epoch: -1, # negative means no action done, or this field should be missing from json (if no action done)
        is_confirmed: false  # or this should be missing from JSON if no action done
    }
}
```