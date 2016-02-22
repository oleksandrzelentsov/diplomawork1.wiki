## Description
The page logs the user out.

## GET parameters
* __token__ - string identifying user session

## Behavior
If the token is given, the entry is deleted from APIToken table and the cookie is removed. To put everything together, everything's done to terminate current session. After all, client is redirected to main page, with terms.

If the token is not given, we just redirect to main page.