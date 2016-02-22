## Description
This form gives an opportunity to register new user.

## POST parameters
* __email__
* __username__
* __password__
* first_name
* middle_name
* last_name
* __staff__

## Behavior
If all necessary parameters are given, server checks if there is any user with same email or username, and if there is such user, JS displays an error. If there is no such user, the mail server sends the confirmation message to given e-mail.