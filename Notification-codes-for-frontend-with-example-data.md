## Extra info  
  
https://docs.google.com/presentation/d/1Y6hNrMKv12x-M7hAtdZ45BMp77OoX8SHkKS2GDq3W6E/edit#slide=id.g2b9e4a895bc_0_0  
  
## 100 -> employee started to work  
  
```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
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
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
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
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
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
}
```    
  
  
## 103 -> Employee goes to break  

```sql  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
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
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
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
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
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
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 106,   # Let's assume that 106 means the employee exits idle  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2 # values are in the range [1,7], 2 means productive
    }
}
```  
  
## 110 -> Employee created manual time request     

```js  
{
    recipients: [
        {ua: 1436782, uc: "EH9e4oftyB52ET8"}, 
        {ua: 1567322, uc: "e4BvMn2ygTqCbxM"}
        {ua: 1657437, uc: "dmfZp8dKIFBb1S5"}
    ], 
    data: {
        requestType: 110,   # Let's assume that 110 means that the employee created a manual time request  
        boundUserId: 3,     # Here we should provide information, that the frontend can find ...  
        attendanceStatus: 2 # values are in the range [1,7], 2 means productive
    }
}
```  