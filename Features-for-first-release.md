## Front-end
Pages:

1. Log in
2. Register
3. Main page
4. Term page
5. "Add term" page

There are [mocks diagrams](https://github.com/saze1997/diplomawork1/blob/master/docs/diagrams/pdf/windows_mocks.pdf)
and [transition diagrams](https://github.com/saze1997/diplomawork1/blob/master/docs/diagrams/pdf/client_windows.pdf) for transitions between them.

Some other notes:

* Some server queries:
  * get all terms available for user
  * add term
  * grant access to term for user
  * delete term
  * authenticate
  * log in
  * log out

## Back-end
* Authentication
* Term has category, creator, author
* Term popularity model
  * Users add private terms
  * Users rise term's popularity by approving them
  * Terms with popularity higher than average popularity go public
  * Public terms never go private