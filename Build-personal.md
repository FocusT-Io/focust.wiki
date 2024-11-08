See: https://chat.openai.com/share/3cced138-9b29-41c9-b70d-74eb813ae078  
 1.  Install nvm (Node Version Manager) `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.1/install.sh | bash`  
 2.  Apply nvm paths (if everything is ok with step 1, then `source ~/.bashrc`)  
 3.  npm install -g @angular/cli  
 4.  Clone frontend from the repo cd to the repo root and switch to the necessary branch  
 5.  checkout to the necessary branch  
 6.  git clean -xfd   
 7.  npm i --force  
 8.  ng build --configuration production    
 9.  scp -r dist/focust-employee-dashboard armansargsyan@frontends.focust.io:/home/focustrunner/backend/p01/personal/.  
 10. ssh armansargsyan@frontends.focust.io 'sudo systemctl restart nginx'  # All our developers have right to call this command  
 11. scp -r dist/focust-employee-dashboard armansargsyan@test01.focust.io:/home/focustrunner/servers/p01/personal/.  
 12. ssh armansargsyan@test01.focust.io 'sudo systemctl restart nginx'  
  
If everything is ok, then steps [1-4] should be done once per developer host.  
