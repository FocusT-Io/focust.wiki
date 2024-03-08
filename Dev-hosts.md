## To set SSH tunnel when the certificate is not available locally 
  
See:  https://chat.openai.com/share/3e0a68b1-aecc-4125-b238-e63b54a9379c   
We have the following:  
 1. https://api_dev001.focust.io => ``ssh -R 1080:localhost:8080 armen@dev001.focust.io``  
 2. https://frontend_dev001.focust.io => ``ssh -R 2080:localhost:8080 armansargsyan@dev001.focust.io``  
 3. https://api_dev001.focust.io:1443 => ``ssh -R 3080:localhost:8080 kalantar@dev001.focust.io``   
 4. https://noty001_dev001.focust.io => ``ssh -R 4080:localhost:8080 -R 4081:localhost:9080 kalantar@dev001.focust.io``  
  
  
## Other possibilities  
  
  
### Reverse SSH to have our DB locally  
  
```bash
ssh -L localhost:5433:localhost:5432 kalantar@api.focust.io
```
  
### Make possible remote desktop globally  
  
```bat
ssh -R *:13389:localhost:3389 kalantar@dev001.focust.io   :: 1abcd ports can be used by @davitkalantaryan  
```  
```bat
ssh -R *:23389:localhost:3389 armen@dev001.focust.io   :: 2abcd ports can be used by @ArmenVardanyan   
```  
```bat
ssh -R *:33389:localhost:3389 armansargsyan@dev001.focust.io   :: 3abcd ports can be used by @armansargsyan   
```
  
### Redirect 3 ports from the local dev host when certificate is available on local dev host  
  
```bash
ssh -R *:11443:localhost:1443 -R *:12443:localhost:2443 -R *:13443:localhost:3443 kalantar@dev001.focust.io
```  

  
  
