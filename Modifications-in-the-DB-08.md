## Summary  
 1. Add a new table `partner`  
 2. Add a new table `partner_role`  
 3. Add a new column `partner_id` in the table `client` that will be a reference to the table `partner`  
  
  
## 1. Add a new table `partner`  
```sql  
CREATE TABLE partner (
    id SERIAL PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    add_client_url VARCHAR(256) NOT NULL,
    partners_interest_percentage SMALLINT NOT NULL,
    UNIQUE (title),
    UNIQUE (add_client_url)
);
```  
  
  
## 2. Add a new table `partner_role`  
```sql  
CREATE TABLE partner_role (
    id SERIAL PRIMARY KEY,
    partner_id INT NOT NULL,
    user_id INT NOT NULL,
    role SMALLINT NOT NULL,
    FOREIGN KEY (partner_id) REFERENCES partner(id),
    FOREIGN KEY (user_id) REFERENCES core_user(id),
    UNIQUE (partner_id, user_id)
);
```  
  
  
## 3. Add a new column `partner_id` in the table `client` that will be a reference to the table `partner`  
```sql  
ALTER TABLE client
ADD COLUMN partner_id INT,
ADD CONSTRAINT fk_client_partner_id FOREIGN KEY (partner_id) REFERENCES partner(id) ON DELETE SET NULL;
```