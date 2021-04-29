# Frontend Routes
# User-facing routes
## ```/login```
### Log in page
This page displays a log-in form
* ```GET /login```
* ```POST/login```

## ```/signup```
This page displays a signup form.

### Sign up page
* ```Get /signup```
* ```POST /signup```


## ```/```
This page displays the ten most recent Stories as well as a navigation bar with login/signup or logout buttons. Each story has an update and delete button if it belongs to the currently logged in user. Logged in users can like the story on this page.
* ```GET /```
* ```POST /stories/:id/likes```
* ```DELETE /stories/:id/likes```

## ```/stories```
This page displays a form with which a logged in user can post a new Story, as well as a navigation bar with login/signup or logout buttons
* ```POST /stories```


## ```/stories/:id```
This page displays individual Stories with associated comments and likes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Story, this page also displays an update and delete button. Logged in users can like the story and comments on this page, and can also post comments. The logged in owners of those comments can update or delete them.
* ```GET /stories/:id```
* ```POST /stories/:id/likes```
* ```DELETE/stories/:id/likes```
* ```POST /stories/:id/comments```
* ```DELETE /stories/:id/comments```