Currently in our system an employee (that is bound_user table in the DB) can have the following attendance statuses:  
 1. clocked-in and working (code is equal to 1)  
 2. clocked-out  (code is equal to 2)  
 3. clocked-in but in break (code is equal to 3)  
  
The commands to make a transition between this states the following 4 commands should be executed:  
 1. make clock-in (code is equal to 1)  
 2. make clock-out (code is equal to 2)  
 3. start break (code is equal to 3)  
 4. finish break (code is equal to 4)  
  
The history of these 4 commands will be kept in the table `employees_times`. This table should have the following columns:  
 1. id  
 2. 