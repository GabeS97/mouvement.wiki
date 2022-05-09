# User Stories 

## Landing page 
 - When a user is not registered, they will only have access to a sign-in form or a sign-up form
 - When a user logs out of their account, they will also be redirected to the landing page `/`

## Sign in 
 - From the landing page, users will have access to a link that will prompt users to sign in with their credentials 
 - When a user has successfully signed in, they will then be redirected to a home page `/home` (route is subject to change)
 - When a sign up attempt fails, error validations will display according to the failed fields

## Sign up 
 - Alternatively, if a user does not have an account, there will also be a link that will redirect user to a different form that will prompt to create account with desired credentials 
 - When an account has been successfully created the user will be redirected to the home page `/home` (route is subject to change)
 - If there are errors upon account creation, errors will display according to the failed fields 

## Demo User 
 - If a user does not have an account nor do they want to create a new account, users will also have access to a demo user, which they can use to test all the functionalities of the site, as well as to navigate through the site 

## Boards/databases 

### CREATE 
 - On the home page, as a logged in user, you will be able to see a `+` on the left side of the home page, which indicates that you can create a new database/board
 - Upon click, a form will display on the middle portion of the home page, prompting you create a new database/board 
 - In the create board/database from you will have the ability to choose to add boards/database to your home page. Databases/boards include: Journal, Reading List, Task List, and many more. 

### READ
 - As a signed in user, you will be able to view all the boards that have been seeded by default, as well as the boards that you have created 

### UPDATE
 - As a signed in user you will be able to access an inline edit for the name of the board 
 - As a signed in user you will also be able to add a background cover onto the database background 
 - Some field will allow you to add comments onto the board 

### DELETE 
 - As a signed in user you will also have the ability to delete a board, with deleting the board, you will also be deleting all its contents 

## Tasks 

### CREATE
 - As a logged in user, after you created a board, you will be directed to page with the desired layout of the board and here you will then be able to add tasks to the board 

### READ
 - You will be able to see all the tasks that you have added onto the board 


### UPDATE 
 - As a signed in user you will be able to make edits to existing posted tasks 
 - Some field will allow you to add comments onto the tasks

### DELETE 
 - As a signed in user, you will have the ability to delete the tasks that you have created

# Bonus features 

## Comments
### CREATE 
 - As a signed in users, you will have access to creating a comment on database and on the tasks, however, it must be noted that this feature will not be available to all the databases and tasks 
### READ 
 - As a signed in user you will have access to view all the comments that had been made on that specific database or task
### EDIT
 - If the creation of a comment to a database or a task is permitted, you will also be able to edit the comment 
### DELETE
 - If the creation of a comment to a database or a task is permitted, you will also be able to delete the comment 