> ## APPLICATION RESOURCES  


> **USER CLASS**
> - [x] ****``GET....:: API/user``****`` .............:: - List all users.``  
> - [ ] ****``POST...:: API/user``****`` .............:: - Register an user.``
> - [ ] ****``POST...:: /user/login``****`` .......:: - Returns user authentication.``  
> - [ ] ****``PUT....:: /user/logout``****`` ......:: - Erase previous authentication.`` 
> - [x] ****``GET....:: /user/(:num)``****`` ......:: - Displays informed user information.`` 
> - [ ] ****``PUT....:: /user/(:num)``****`` ......:: - Change user registration.`` 
> - [ ] ****``GET....:: /user/(:num)/wish``****`` .:: - Return the pending user's wish.`` 
> - [ ] ****``POST...:: /user/(:num)/wish``****`` .:: - Register an user with.`` 
> - [ ] ****``DELETE.:: /user/(:num)/wish/item(:num)``****`` .:: - Delete an interest of the user.`` 
> - [ ] ****``PUT....:: /user/(:num)/wish/item(:num)``****`` .:: - Approving or redusing the wish.`` 

USER/ID/ITENTESE/ITEM/ID    
    PUT  -> APROVA OU RECUSA INTERESSE

ITEM
    GET  -> LISTA TODOS ITEMS 
    POST -> CADASTRA UM ITEM

ITEM/ID
    GET -> LISTA UM ITEM    
    PUT -> EDITA UM ITEM
    
ITEM/ID/ITENTESE 
    GET  -> EXIBE INTERESSES DO ITEM    
***
