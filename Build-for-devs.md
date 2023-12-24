 I assume that Angular CLI and npm are installed (see: https://github.com/focustm/focust/wiki/Build-frontend). Below are regular steps (do from repo root)  
 1. git clean -xfd  
 2. npm i --force  
 3. ng build --configuration production  
 4. scp -r dist/focust armansargsyan@frontend.focust.io:/var/www/html/ft/.   
 5. ssh armansargsyan@frontend.focust.io sudo systemctl reload nginx  