# related issues  
 1. https://github.com/focustm/p01-general/issues/318  
 2. https://github.com/focustm/p01-llbackend/issues/227  
 3. https://github.com/focustm/backend/issues/195  
  
# Steps  
 1. stop 2 servers (llbackend and backend)  
 2. manually all actual employees_attendances_times set to offline (record_type=1) 
 3. run pre c++ queries. See: https://github.com/focustm/p01-llbackend/issues/227#issuecomment-2633426674  
 4. run the c++ application to refactor the DB  
 5. run post c++ queries. See: https://github.com/focustm/p01-llbackend/issues/227#issuecomment-2633492697  