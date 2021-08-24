# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`




## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`




## `/`

This page displays a landing page with a welcome message, and a link to signup or login.

* `GET /`




## `/home`

This page displays the users posts of their own, along with other people's posts. 

* `GET /home`



## `/profile/:id`

this page displays a users username, profile picture, and bio. It also will display their own created posts they've uploaded along with potentionaly the total count of posts they've created.

* `GET /profile/:id`



## `/posts/:id`

this page displays a users individual post who's ID matches with the one in the url.

* `GET /posts/:id`