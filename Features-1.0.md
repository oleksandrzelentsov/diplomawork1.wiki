## Front-end
Pages:

1. Log in
2. Register
3. Main page
4. Term page
5. "Add term" page

There are [mocks diagrams](https://github.com/saze1997/diplomawork1/blob/master/docs/diagrams/pdf/windows_mocks.pdf)
and [transition diagrams](https://github.com/saze1997/diplomawork1/blob/master/docs/diagrams/pdf/client_windows.pdf) for transitions between them.

## Back-end
* Authentication
* Term has category, creator, author
* Term popularity model
  * Users add private terms
  * Users rise term's popularity by approving them
  * Terms with popularity higher than average popularity go public
  * Public terms never go private
* Some server queries:
  * get all terms available for user
  * grant access to term for user
  * add term
  * delete term
  * log in
  * log out

### URLs

#### Basic
  * `/login` - log in page (for more info see [wiki page](https://github.com/saze1997/diplomawork1/wiki/Login-page))
  * `/logout` - log out page (for more info see [wiki page](https://github.com/saze1997/diplomawork1/wiki/Logout-page))
  * `/register` - registration form
  * `/terms` - main form
  * `/terms/add` - add new term
  * `/terms/<number>` - term page
  * `/terms/<number>/delete` - delete term
  * `/terms/<number>/upvote` - term approvement

##### AJAX
  * `/api/get/terms` - get all terms for current user
  * `/api/get/authors` - get all authors