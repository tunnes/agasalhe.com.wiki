> ## Application Resources  
> In order to use the benefits of the REST architecture in our application (there are many), we needed resources that unfortunately were not available natively in the CodeIgniter framework, so we chose to use a third-party library [**`codeigniter-restserver`**](https://github.com/chriskacerguis) created by [**`@chriskacerguis`**](https://github.com/chriskacerguis) and other contributors, documentation of its use is available from codeigniter-restserver/documentation, german In order to make our application viable following the stateless pattern of the architecture used and other security issues it was necessary to use [**`JsonWebToken`**](https://jwt.io/), below we will cover some modifications and functions generated from these librarys that.
>   
> **Codeigniter Restserver with JWT**  
> In controller you need to use the inheritance of **REST_Controller** and in your methods you need named with an HTTP Method in suffix like **`authenticate_post ()`** or **`index_get ()`**, is important cause withou this suffix the route dont find the action in your controller.  
>
> [**`authenticate_post()`**](https://github.com/tunnes/agasalhe.com/blob/master/application/controllers/API/User.php)  
>There are several ways to use it JWT but following the flow of our application the query for the authentication route firing action.  
>
> **`set_auth($data)`**  
> Consider that **`$data`** receives a user or anything that wanted to encrypt, It will query the database and if the credentials are valid you will return a token with the user encrypted by the application key,
>
> **`get_auth($token)`**  
> This function just use decrypt and have back an array with the encrypted information that obviously receives the token provided in the request header, 
>
> **`verify_authentication()`**  
> This function check header token and checks if it is valid otherwise it kills the request and returns **HTTP_UNAUTHORIZED** to the client we use some this auxiliary function in the user's controller.  
>
> **`verify_parameter($parameter_string)`**   
> This function that checks whether the query parameter is valid or not at the opposite end of the query killing the request and returning **HTTP_BAD_REQUEST**, Note that much of the error is handled by library resources making it much easier to develop Focus on the scope of the project.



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
