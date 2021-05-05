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
* ```GET /signup```
* ```POST /signup```


## ```/```
This page displays the ten most recent Stories as well as a navigation bar with login/signup or logout buttons. 
* ```GET /```

## ```/stories```
This page displays all the stories a logged in user has posted, as well as a navigation bar with login/signup or logout buttons. There will also be buttons on the page that allow us to create, edit, delete, and submit stories.
* ```GET /stories```

## ```/:storyId/edit```
This page will display an existing story a user has written as a form that they can make edits to and submit.
*  ```GET /:storyId/edit```
*  ```POST /:storyId/edit```

## ```/story-new```
This page displays a form with which a logged in user can post a new Story, as well as a navigation bar with login/signup or logout buttons
* ```GET /story-new```
* ```POST /story-new```

## ```/:storyId```
This page displays individual Stories with associated comments and likes, as well as a navigation bar with login/signup or logout buttons. If the logged in user owns the Story, this page also displays an update and delete button. Logged in users can like the story and comments on this page, and can also post comments. The logged in owners of those comments can update or delete them.
* ```GET /:storyId```
* ```POST /:storyId``` (to delete story)
* ```POST /:storyId/likes```
* ```DELETE/:storyId/likes```
* ```POST /:storyId/comments```
* ```DELETE /:storyId/comments/:commentId```

## ```/user/:id```
This page displays an individual’s user profile page.
* ```GET /user/:id```
* ```POST /user/:id/follow```
* ```DELETE /user/:id/follow```

