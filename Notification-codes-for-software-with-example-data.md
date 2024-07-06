## 2001 -> Instant screenshot request  
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 2001,
        inst_screenshot_id: "658564b2377eb1.86809384",
        inst_screenshot_reason: "screenshot"    
    }
}
```  
  
  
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
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 2009,
        is_software_visible: true,
        break_time: 3600,
        idle_time: 180,
        screenshot_limit_per_hour: 20,
        max_idle_time: -1, // -1 means infinite
        monday: true,
        tuesday: true,
        wednesday: true,
        thursday: true,
        friday: true,
        saturday: true,
        sunday: true
    }
}
```  