## Introduction  
  
These modifications will mainly be on the table ``core_user``. The aim of this is to make ``core_user``a payable unit as well for being able to make our system distributed easily. The current rows for this table are in the image below  
  
![image](https://github.com/user-attachments/assets/d1eea3e0-0e15-4cef-b57a-1cdd2be42ee7)  
  

We should make the following modifications:  
 1. change the type of ``created_at`` to ``BIGINT`` in the table ``core_user``. Finally, when our code is ready this field will be ``not null``.  
 2. Either delete or change the type of the field to ``BIGINT`` for the row ``updated_at`` from the table ``core_user``.    
 3. Add boolean field ``is_payable`` to the table ``core_user``. In the end, when our code is ready, this field should be  ``not null``.  
 4. Add a new field ``username`` to the table ``core_user``. Finally, this will be a unique, and unique constraint on the ``email`` field should be removed.  
 5. Add a new field ``client_id`` to the table ``core_user``. Finally, when our codes are ready we will make this non nullable. This field will be used for payment unit count calculation.  
 6. Add a new ``smallint`` field ``client_role`` on the table ``core_user``. This field should not be nullable after our code is ready. To fill this field we should fill using ``client_role`` table.   
 7. After client role migrated to ``core_user`` table, we should delete ``client_role`` table.  
 8. Add a new field ``payable_units_count`` on the table ``client``. The type of this field should be ``integer``. In the end, when our codes are ready, this field should be  ``not null``.  