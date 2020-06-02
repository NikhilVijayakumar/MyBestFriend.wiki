1. App registration view
1. Save email and password. 
1. Input validation for email and password
1. On successful user navigate to [Login](https://github.com/NikhilVijayakumar/MyBestFriend/wiki/Login)
1. Currently, we are not using API for user management 
1. User details are stored in SQLite using the Room Persistence Library

Registration view is shown below

![Register](https://github.com/NikhilVijayakumar/MyBestFriend/blob/update_readme/screenshots/register.png)

### Registration input validations

1. Validate email is not empty
1. Validate password is not empty
1. Validate email format
1. Validate password for the minimum length of 6 character 

Registration with empty email and password error


![Register](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/register_empty.png)

Registration with invalid email format and short password error

![Register](https://github.com/NikhilVijayakumar/MyBestFriend/blob/master/screenshots/register_error.png)
