## 1. User registration(0)
* Capture username and password, if the username already exists in the database, then reject the registration request.
* If the security level of the password is too low (length < 5, or no number in it, or it's all numbers), reject the registration request.
* If it's the new username and the password security level is high enough, record both in database and registration is successful.


## 2 Login/Auth (0)
* Capture both username and password, reject login if one of them is missing.
* If username and password match what's in the database, login successful, and the user goes to the homepage (the main view).
* If username and password don't match what's in the database, login unsuccessful and the user remains on the login page updated with a notification.
* More than 3 times unsuccessful login will trigger lockout, user cannot log in this account for 30 seconds.

| URI           | HTTP Method   |Request body           | Description   | 
| ------------- | ------------- | ----------------------| ------------- | 
| /login        | POST          | {username, password}  | Login         |
| /register     | POST          | {username, password}  | Register      |





## 2.1 Main view (0)
* Display all the contacts.
* Each contact has a button to start messaging view.
* Has a search bar to search for a specific contact.
* filter is used. The friend list is mocked. We haven't interacted with the backend for this part so far.

## 3 User profile page(0)
* Has the username, registration date, and an avatar.
it will verify users' old password, new password, and confirmation password after the user click the change password button before fetch the post request to the database.





