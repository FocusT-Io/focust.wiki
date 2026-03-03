## From llBackend -> mainly requires token  

 1. organization_id  # when <1 then installer does not binded to specific organization  
 2. OS id (win_x64=1, ...) in case download is done from backend then this field is mandatory, in case from app signer there is a default win_x64  

## some warnings  
 1. if nothing is found for specified OS+hardware old error code remains -> message can stay the same  
 2. there will be response code that file is there, file is installer but not signed (either windows defender warning will appear during installation or mac gatekeeper warning will appear)  
 3. There will be code that says that the return file is not installer but prebuild package  

#### For the given organization and for Windows X64  
  
${llbackend}/download_installer?os=1&organization_id=1  
https://localnet3.focust.io:2443//download_installer?os=1&organization_id=1  
  
  
## From Windows app signer  
  
### case 1  

```url    
https://appsigner_win.focust.io:5443/download_installer/?login_url=https://loginr.focust.io  
```  
  
## Related tasks  
 1. https://github.com/focustm/p01-llbackend/issues/527  
 2. https://github.com/focustm/app_signer_service/issues/18  