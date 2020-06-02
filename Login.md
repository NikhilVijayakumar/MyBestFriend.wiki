1. Log in with email and password. 
1. Input validation for email and password
1. Sign up button for navigating to the [registration view](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Register). 
1. On successful user navigate to [cat listing view](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Cat-listing)
1. Currently, we are not using API for user management 
1. User details are retrieved from SQLite using the Room Persistence Library

Login is shown below

![Login](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/login.png)

### Login input validations

1. Validate email is not empty
1. Validate password is not empty
1. Validate email format
1. Validate password for the minimum length of 6 character 

Login with empty email and password error


![Login](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/login_empty.png)

Login with invalid email format and short password error

![Login](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/login_fomat.png)
