# Overview
We are going to create a console that allows you to pretend you are a user.  This will help test  the system.  Below are some of the things you need to be able to do.
* Set User Id for session
* Be able to create a user
* Be able to view all users in the system
* Send Order
* View Orders
* View Fills
* See Positions
* See Portfolio Values
## Startup
* When you login it will ask you for your user and password.  It will then go against the database to check if user exist and compare password.  If the user does not exist or the password is incorrect the application should just exit.  If all is good will get the following menu
1. Add User
2. View users
3. Send Order
4. View All Orders
5. View Specific Order
6. View All Fills
7. View Fills for given order
8. View Positions
9. View Portfolio Value
## Kafka interaction
* Creating new user - Will publish this out.
* Creating new order - Will publish this out.
* Fills - Will try to capture these coming back by consuming them.
## Database Calls
* Getting Position Value
* Getting Portfolio Value
* Displaying all users
## In Memory
* All Orders
* All Fills
* All Fills for an Order