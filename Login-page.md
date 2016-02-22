## Description
This page logs the user in.

## GET Parameters
* __username__
* __password__

## Behavior
If no parameters are given, shows the login form (see [diagrams](https://github.com/saze1997/diplomawork1/blob/master/docs/diagrams/pdf/windows_mocks.pdf)).

If parameters are both given, the authentication is checked, and redirected to main page, with all terms. In a background the token is created for <b>AJAX</b>ing by this user in database and also the token is put in the cookies for user.

If the authentication fails, it doesn't redirect to main page, it just puts a message about it.