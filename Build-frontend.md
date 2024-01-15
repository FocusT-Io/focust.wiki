See: https://chat.openai.com/share/3cced138-9b29-41c9-b70d-74eb813ae078  
 1. Install nvm (Node Version Manager) `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`  
 2. Apply nvm paths (if everything is ok with step 1, then `source ~/.bashrc`)  
 3. npm install -g @angular/cli  
 4. Clone frontend from the repo cd to the repo root and switch to the necessary branch  
 5. npm i --force  
 6. ng build --configuration production    
 7. scp -r dist/focust kalantar@frontend.focust.io:/var/www/html/ft/.  
 8. sudo systemctl restart nginx    # The last command should be called on the server. All our developers have right to call this command  
  
If everything is ok, then steps [1-3] should be done once per developer host.  
