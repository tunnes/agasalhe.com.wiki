### Context
I adapted a basic CLI for manage migrations/seedings in **codeigniter**. I also created i little wiki.
Below we have a list of elements implemented in this **PR**:
- [x] Migration on CLI
- [x] Seeding on CLI


### What's migration?
Well, migration is a way to perform database maintenance,
through indirect programming with the database (on the server).

Codeigniter uses two classes to accomplish this task.
**Database Forge**: genarate the statements (select, delete, alter columns...) to run on the database.
**Migrations**: manages the objects in the database, such as a table.

### Why use Migrations instead of directly changing the application database?

The advantages are: it is not necessary to have to be writing SQL, since you are writing in pure PHP and it converts later.  
**Version Control:** it is possible to reverse the changes made to an earlier version easily.  
_Easy sharing of changes in the database_: with the migration files we can upgrade our local databases without problems, just by running them.

### What's database seedings? 
It's the process of add records in the database for run tests.

### Why bother about it?
Productivity increase: We do not have to enter records one by one, it can enter thousands at a time just to do performance tests.

Code igniter uses the following directories to store seeds and migrations

- `/application/database/migrations`
- `/application/database/seeds`

By default the migration file name must be the name of the database table with the first capital letter. Ex: table in the database: users, migration file: Users.php
### 
### How to use the CLI to migrate the database?
It's easy devs, inside of the project root, using command prompt you guys might type:
	php index.php tools function parameter
### 
** Ahead you can see the list of functions: **

| FUNCTION  | DESCRIPTION                                                               | PARAMETER               | EXAMPLE                                  |
|-----------|-------------------------------------------------------------------------|-------------------------|------------------------------------------|
| message   | prints a message of hello world.                                        | Name                    | php index.php tools message "Tarcisio"   |
| help      | Helps to know how the function works.                                   | Name                    | php index.php tools help                 |
| migration | Genarate a new migration  file (scaffolding).                           | file_name               | php index.php tools migration "Users" |
| migrate   | Runs all migration files that have not yet been executed.               | None                    | php index.php tools migrate              |
| seeder    | Creates a new seed file.                                                | seed file name          | php index.php tools seeder "UsersSeeder" |
| seed      | Runs a specific seed file.                                              | seed file name          | php index.php tools seed "UsersSeeder"   |
  
[Click here to learn more about how to create migrations](http://avenir.ro/the-migrations-in-codeigniter-or-how-to-have-a-git-for-your-database-part-2-of-3-alter-tables-with-migrations-in-codeigniter/ "Create your own migrations")         
[Click here to learn more about how to use faker library for seeding](https://github.com/fzaninotto/Faker)
### Observations
> Please use this PR as a template for the next PR, its structure is very simple and very necessary, so we get a better control of what goes into the master branch soon as well as **you should authorize the code in the PR**.