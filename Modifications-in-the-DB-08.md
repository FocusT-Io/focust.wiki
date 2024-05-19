## Summary  
 1. Add a new table `partner`  
 2. Add a new table `partner_role`  
  
  
## 1. Add a new table `partner`  
```sql  
CREATE TABLE partner (
    id SERIAL PRIMARY KEY,
    title VARCHAR(120) NOT NULL,
    partners_interest_percentage SMALLINT NOT NULL,
    UNIQUE (title)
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