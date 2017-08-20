> ## APPLICATION RESOURCES  
> In order to use the benefits of the REST architecture in our application (there are many), we needed resources that unfortunately were not available natively in the CodeIgniter framework, so we chose to use a third-party library [**`codeigniter-restserver`**](https://github.com/chriskacerguis) created by [**`@chriskacerguis`**](https://github.com/chriskacerguis) and other contributors, documentation of its use is available from codeigniter-restserver/documentation, german In order to make our application viable following the stateless pattern of the architecture used and other security issues it was necessary to use [**`JsonWebToken`**](https://jwt.io/), below we will cover some modifications and functions generated from these librarys that



> **USER ENTITY**  

> - [x] ****``GET....:: API/user``****` ..:: List all users.`  
> - [x] ****``POST...:: API/user``****`` ..:: Register an user.``
> - [x] ****``POST...:: API/user/login``****`` ..:: Returns user authentication.``  
> - [x] ****``DELETE.:: API/user/(:num)``****`` ..:: Delete an user in application.`` 
> - [x] ****``GET....:: API/user/(:num)``****`` ..:: Displays informed user information.`` 
> - [x] ****``PUT....:: API/user/(:num)``****`` ..:: Change user registration.`` 
> - [ ] ****``GET....:: API/user/(:num)/wish``****`` .:: Return the pending user's wish.`` 
> - [x] ****``POST...:: API/user/(:num)/wish``****`` .:: Register an user with.`` 
> - [x] ****``DELETE.:: API/user/(:num)/wish/item(:num)``****`` .:: Delete an interest.`` 
> - [ ] ****``PUT....:: API/user/(:num)/wish/item(:num)``****`` .:: Approving/Redusing the wish.`` 

> **ITEM ENTITY**  

> - [ ] ****``GET....:: API/item``****` ..:: List all items.`  
> - [ ] ****``POST...:: API/item``****` ..:: Register an items.`  
> - [ ] ****``GET....:: API/item/(:num)``****` ..:: Displays informed item information.`  
> - [ ] ****``PUT....:: API/item/(:num)``****` ..:: Change item registration.`
> - [ ] ****``PUT....:: API/item/(:num)``****` ..:: Return user's with wish in this item.`
