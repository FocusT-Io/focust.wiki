```bash  
ssh -L localhost:5433:localhost:5432 kalantar@api.focust.io
psql -h localhost -p 5433 -U focust
```  

After this there will be password prompt  