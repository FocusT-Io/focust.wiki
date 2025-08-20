## Introduction  
  
 1. Add BOOLEAN `is_keyboard_monitor_enabled` field/column to the `settings` table (default value is true)   
 2. Add BOOLEAN `is_key_storing_enabled` field/column to the `settings` table (default value is false)  
 3. Add BOOLEAN `is_mouse_monitor_enabled` field/column to the `settings` table (default value is true)  
  
  
## Corresponding SQL queries  
  
#### 1. Add BOOLEAN `is_keyboard_monitor_enabled` field/column to the `settings` table (default value is true)    
```sql
ALTER TABLE settings
ADD COLUMN is_keyboard_monitor_enabled BOOLEAN NOT NULL DEFAULT true;
```    
  
  
#### 2. Add BOOLEAN `is_key_storing_enabled` field/column to the `settings` table (default value is false)      
```sql
ALTER TABLE settings
ADD COLUMN is_key_storing_enabled BOOLEAN NOT NULL DEFAULT false;
```   
  
  
#### 3. Add BOOLEAN `is_mouse_monitor_enabled` field/column to the `settings` table (default value is true)    
```sql
ALTER TABLE settings
ADD COLUMN is_mouse_monitor_enabled BOOLEAN NOT NULL DEFAULT true;
```    