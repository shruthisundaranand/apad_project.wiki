# Code Documentation

This repo has all of the code for the front end of for our application. We have put the backend into a different repo: https://github.com/shreyaskv/APAD-backend. It was easier for us as a group to keep them in different repositories.

# Checks

There were various checks that we were given to ensure that the application works properly: 

* Sign up as a new user (userid/password)
* Sign in with the correct userid/password
* Sign in with wrong combination of userid/password (_should fail_)
* Create new project with new project id
* Try creating new project with existing project id (_should fail_)
* Join an existing project with correct project id
* Check out hardware 1
* Check out hardware 2
* See if the available quantities are reduced
* Try checking out more than available (_should fail_)
* Check in hardware 1 unit
* See if available quantities have increased
* Log off
* Log in again and see if the previous state exists
* Have a second person create a new id and log in
* Have person 2 try to create a project with an existing id (_should fail_)
* Have person 2 join a project with an existing id
* Person 2 check in hardware 2
* See if available quantities have increased
* Person 2 check out hardware

These checks will make sure that a user can log in and log out properly and check hardware in and out properly.
