> ## APPLICATION RESOURCES  


> **USER CLASS**
> - [x] ****``GET....:: API/user``****`` .............:: - List all users.``  
> - [ ] ****``POST...:: API/user``****`` .............:: - Register an user.``
> - [ ] ****``POST...:: API/user/login``****`` .......:: - Returns user authentication.``  
> - [ ] ****``PUT....:: API/user/logout``****`` ......:: - Erase previous authentication.`` 
> - [x] ****``GET....:: API/user/(:num)``****`` ......:: - Displays informed user information.`` 
> - [ ] ****``PUT....:: API/user/(:num)``****`` ......:: - Change user registration.`` 
> - [ ] ****``GET....:: API/user/(:num)/wish``****`` .:: - Return the pending user's wish.`` 
> - [ ] ****``POST...:: API/user/(:num)/wish``****`` .:: - Register an user with.`` 
> - [ ] ****``DELETE.:: API/user/(:num)/wish/item(:num)``****`` .:: - Delete an interest of the user.`` 
> - [ ] ****``PUT....:: API/user/(:num)/wish/item(:num)``****`` .:: - Approving or redusing the wish.`` 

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
