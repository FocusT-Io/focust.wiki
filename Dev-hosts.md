To set SSH tunnel when the certificate is available locally. https://chat.openai.com/share/3e0a68b1-aecc-4125-b238-e63b54a9379c  
```bash
ssh -R *:13443:localhost:13443 -R *:14443:localhost:14443 kalantar@dev001.focust.io
```