To set SSH tunnel when the certificate is available locally. https://chat.openai.com/share/3e0a68b1-aecc-4125-b238-e63b54a9379c  
```bash
ssh -R *:11443:localhost:1443 -R *:12443:localhost:2443 -R *:13443:localhost:3443 kalantar@dev001.focust.io
```  
```bash
ssh -v -L localhost:5433:localhost:5432 kalantar@api.focust.io
```

Possible commands 
 1. ```ssh -R 1080:localhost:8080 armansargsyan@dev_and_test.focust.io```  
 2. ```ssh -R 2080:localhost:8080 armen@dev_and_test.focust.io```  
 3. ```ssh -R 3080:localhost:8080 kalantar@dev_and_test.focust.io```  
  
  
We have the following:  
 1. https://api_dev001.focust.io => ``ssh -R 1080:localhost:8080 armen@dev001.focust.io``  
 2. https://frontend_dev001.focust.io => ``ssh -R 2080:localhost:8080 armansargsyan@dev001.focust.io``  
 3. https://api_dev001.focust.io:1443 => ``ssh -R 3080:localhost:8080 kalantar@dev001.focust.io``   
 4. https://noty001_dev001.focust.io => ``ssh -R 4080:localhost:8080 -R 4081:localhost:9080 kalantar@dev001.focust.io``
  
