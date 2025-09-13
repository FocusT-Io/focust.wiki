## Introduction  
  
 1. Create s table `server_id`   
  
  
## Corresponding SQL queries  
  
#### 1. Create s table `server_id`  
```sql  
CREATE TABLE IF NOT EXISTS server_id ( 
  id SERIAL PRIMARY KEY CHECK (id=1),  
  server_id_int INT NOT NULL  
);
```    
  
  
## Explanation  
This table can have one raw (because of id=1 cointstarnt). This raw should never be inserted/updated by backend. This is read only and shall be used to insert `server_id` integer field in all tokens created by all backends. By I token I mean all type of tokens for the users and token created for servers itself.  