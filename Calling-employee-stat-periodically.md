# Introduction  
  
In the backend host in the bin dir located in the home dir of focust user one can find bash script execute_db_command_in_loop.sh, this can be used to select values periodically.   
  
Examples  
  
```bash
./execute_db_command_in_loop.sh 2 "SELECT app.title as app, app_full.url FROM app join bound_user on bound_user.current_app_id=app.id join app_full on app_full.id=bound_user.current_app_full_id  WHERE bound_user.id=11"
```
