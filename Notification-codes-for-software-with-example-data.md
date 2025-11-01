  
## 2006 -> Employee started to work from other session  
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 2006,
        boundUserId: 3    
    }
}
```  
  
  
## 2007 -> Send current log file    
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 2007
    }
}
```  
  
  
## 2008 -> Send log file with the date   
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 2008,
        date: "2024 Apr 12"
    }
}
```  

## 2009 -> New employee settings     
  
```js  
{
    "recipients": [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"}
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    "data": {
        "requestType": 2009,
        "break_time": 1800,
        "friday": true,
        "has_permission_for_manual_time_request": true,
        "has_permission_for_own_screenshots": false,
        "has_permission_for_own_screenshots_delete": false,
        "has_permission_for_own_times": true,
        "has_permission_for_own_times_delete": false,
        "has_permission_for_personal_dashboard": true,
        "id": 1,
        "idle_time": 180,
        "is_video_enabled": true,
        "keep_video_days": 7,
        "max_idle_time": 0,
        "monday": true,
        "monitoring_inform": false,
        "saturday": false,
        "screenshot_limit_per_hour": 6,
        "screenshot_quality": 2,
        "software_visible": 2,
        "sunday": false,
        "thursday": true,
        "tuesday": true,
        "wednesday": true
    }
}
```  


## 2010 -> Web client for video     
  
```js  
{
    "recipients": [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"}
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    "data": {
        "requestType": 2010
    }
}
```  

## 2011 -> No Web client for video     
  
```js  
{
    "recipients": [
        {"ua": 1436782, "uc": "EH9e4oftyB52ET8"}, 
        {"ua": 1567322, "uc": "e4BvMn2ygTqCbxM"}
        {"ua": 1657437, "uc": "dmfZp8dKIFBb1S5"}
    ], 
    "data": {
        "requestType": 2011
    }
}
```  