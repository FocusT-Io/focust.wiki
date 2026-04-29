## Extra info  
  
https://docs.google.com/presentation/d/1Y6hNrMKv12x-M7hAtdZ45BMp77OoX8SHkKS2GDq3W6E/edit#slide=id.g2b9e4a895bc_0_0  
  
## 100 -> employee started to work  
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 100,   # Let's assume that 100 means a new bound user goes online  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2,  # values are in the range [1,7], 2 means productive
        notyfierURL: "https://noty001.focust.io",
        addressInNotifierSpace:  5555,
        codeToAccessFromNotifier: "fafaffdkfff",
        app: {
            appCategoryInt: 1,  # values are in the range [1,4], 1 means productive 
            app: "youtube",
            package: "Google Chrome",
            mainWndText: "(193) Charlie Puth, Ed Sheeran, Martin Garrix & Kygo, The Chainsmokers Style������Summer Nostalgia Mix #005 - YouTube - Google Chrome",
            url: "https://youtube.com/watch?v=pXG0kiLOekg"
        }
    }
}
```  
  
  
## 101 -> employee finished work  
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 101,   # Let's assume that 101 means the bound user goes offline  
        boundUserId: 3      # Here we should provide information, that the frontend can find ...  
    }
}
```  
  
  
## 102 -> New app by employee  
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 102,   # Let's assume that 102 means new app by employee  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2,  # values are in the range [1,7], 2 means productive
        app: {
            appCategoryInt: 1,  # values are in the range [1,4], 1 means productive 
            app: "youtube",
            package: "Google Chrome",
            mainWndText: "(193) Charlie Puth, Ed Sheeran, Martin Garrix & Kygo, The Chainsmokers Style������Summer Nostalgia Mix #005 - YouTube - Google Chrome",
            url: "https://youtube.com/watch?v=pXG0kiLOekg"
        }
    }
}
```    
  
  
## 103 -> Employee goes to break  

```sql  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 103,   # Let's assume that 103 means the employee started break  
        boundUserId: 3      # Here we should provide information, that the frontend can find ...  
    }
}
```  
  
  
## 104 -> employee finishes break (data is similar to clockin data without notifications details)   
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 104,   # Let's assume that 104 means finishing break by employee  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2,  # values are in the range [1,7], 2 means productive
        app: {
            appCategoryInt: 1,  # values are in the range [1,4], 1 means productive 
            app: "youtube",
            package: "Google Chrome",
            mainWndText: "(193) Charlie Puth, Ed Sheeran, Martin Garrix & Kygo, The Chainsmokers Style������Summer Nostalgia Mix #005 - YouTube - Google Chrome",
            url: "https://youtube.com/watch?v=pXG0kiLOekg"
        }
    }
}
``` 
  
  
## 105 -> Employee goes to idle    

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 105,   # Let's assume that 105 means the employee goes to idle  
        boundUserId: 3      # Here we should provide information, that the frontend can find ...  
    }
}
```  
  
  
## 106 -> Employee exits from idle    

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 106,   # Let's assume that 106 means the employee exits idle  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2 # values are in the range [1,7], 2 means productive
    }
}
```  

## 107 -> Employee attendance status is changed    

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 107,   # Let's assume that 106 means Employee attendance status is changed  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2 # values are in the range [1,7], 2 means productive
    }
}
```  
  
## 110 -> New notification for organization     

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 110,   # Let's assume that 110 means New notification for organization  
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
  
## 111 -> Socket disconnected   
```jwt  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 111,   # Let's assume that 103 means the employee started break  
        boundUserId: 3      # Here we should provide information, that the frontend can find ...
        addressInNoty: 476741372028
    }
}
```  

## 112 -> Socket connected   
```jwt  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 112,   # Let's assume that 103 means the employee started break  
        boundUserId: 3      # Here we should provide information, that the frontend can find ...  
        notifierUrl: "https://api.focust.io:2443",
        addressInNoty: 476741372028,
        host: "znmugato43"
    }
}
```  
  
## 121 -> Merge started   
```jwt  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 121,  
        mainBoundUserId: 3,     
        beingMergedBoundUsersIds: [7,5,12]
    }
}
```  
  
## 122 -> Merge finished   
```jwt  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 122,   
        mainBoundUserId: 3,      
        beingMergedBoundUsersIds: [7,5,12]
    }
}
```  
  
## 131 -> Employee goes to break in the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 131, 
        "boundUserId": 3,
        "hostUserId": 100
    }
}
```  

## 132 -> Employee exits break in the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 132, 
        "boundUserId": 3,
        "hostUserId": 100,
        "attendanceStatus": 5,
        "app":{
           "app": "WhatsApp",
           "appCategoryInt": 4,
           "package": "C:\\WhatsApp",
           "mainWndText": "WhatsApp call with Grig",
           "url": "",
           "is_url": false
        }
    }
}
```  

## 133 -> Employee goes offline in the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 133, 
        "boundUserId": 3,
        "hostUserId": 100
    }
}
```  

## 134 -> Employee socket disconnected for the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 134, 
        "disconnectTime": 1761208414, // FROM ARMAN, Is this socket disconnect epoch? 
        "boundUserId": 3,
        "hostUserId": 100,
        "addressInNoty": "",  -- newly added // (I need unique identifier of my notifier data item, if Rest API will start to send hostUserId I think it also could work as unique identifier)               
    }
}
``` 

## 135 -> Employee socket connected for the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 135, 
        "boundUserId": 3,
        "hostUserId": 100,
        "host": "Name of the host",  -- newly added
        "notifierUrl": "",  -- newly added
        "addressInNoty": "",  -- newly added
    }
}
``` 

## 136 -> Employee started work on the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 136, 
        "boundUserId": 3,
        "hostUserId": 100,
        "attendanceStatus": 5,
        "app":{
           "app": "WhatsApp",
           "appCategoryInt": 4,
           "package": "C:\\WhatsApp",
           "mainWndText": "WhatsApp call with Grig",
           "url": "",
           "is_url": false
        }
    }
}
``` 

## 137 -> Idle started on the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 137, 
        "boundUserId": 3,
        "hostUserId": 100,
        "attendanceStatus": 7,
        "app":{
           "app": "WhatsApp",
           "appCategoryInt": 4,
           "package": "C:\\WhatsApp",
           "mainWndText": "WhatsApp call with Grig",
           "url": "",
           "is_url": false
        }
    }
}
``` 


## 138 -> Idle finished on the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 138, 
        "boundUserId": 3,
        "hostUserId": 100,
        "attendanceStatus": 5,
        "app":{
           "app": "WhatsApp",
           "appCategoryInt": 4,
           "package": "C:\\WhatsApp",
           "mainWndText": "WhatsApp call with Grig",
           "url": "",
           "is_url": false
        }
    }
}
``` 
  
## 139 -> A new app on the host  

```sql  
{
    recipients: [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"},
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        "requestType": 139, 
        "boundUserId": 3,
        "hostUserId": 100,
        "attendanceStatus": 5,
        "app":{
           "app": "WhatsApp",
           "appCategoryInt": 4,
           "package": "C:\\WhatsApp",
           "mainWndText": "WhatsApp call with Grig",
           "url": "",
           "is_url": false
        }
    }
}
``` 


## 140 -> Employee attendance status changed on the host  

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 140,   # Let's assume that 140 means Employee attendance status is changed  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2, # values are in the range [1,7], 2 means productive
        "hostId": 100,
        "hostName": "znmugato30",
        "hostUserId": 200,
        "hostUserName": "kalantar"
    }
}
```  

  
## Vector notification  
```js 
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"},
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: [
        {
            requestType: 110,   # Let's assume that 110 means New notification for organization  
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
        },
        {
            requestType: 100,   # Let's assume that 100 means a new bound user goes online  
            boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
            attendanceStatus: 2,  # values are in the range [1,7], 2 means productive
            app: {
                appCategoryInt: 1,  # values are in the range [1,4], 1 means productive 
                app: "youtube",
                package: "Google Chrome",
                mainWndText: "(193) Charlie Puth, Ed Sheeran, Martin Garrix & Kygo, The Chainsmokers Style������Summer Nostalgia Mix #005 - YouTube - Google Chrome",
                url: "https://youtube.com/watch?v=pXG0kiLOekg"
            }
        }
    ]
}
```
