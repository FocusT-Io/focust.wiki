To set SSH tunnel when the certificate is available locally. https://chat.openai.com/share/3e0a68b1-aecc-4125-b238-e63b54a9379c  
```bash
ssh -R *:13443:localhost:13443 -R *:14443:localhost:14443 kalantar@dev001.focust.io
```  
 Possible commands 
 1. ```ssh -R 1080:localhost:8080 armansargsyan@dev_and_test.focust.cloud```  
 2. ```ssh -R 2080:localhost:8080 armen@dev_and_test.focust.cloud```  
 3. ```ssh -R 3080:localhost:8080 kalantar@dev_and_test.focust.cloud```  
  
![image](https://github.com/focustm/p01-general/assets/22635214/f9fd2fbf-338b-40e5-9621-814754a41c7e)  