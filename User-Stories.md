# User Stories

## Users

### Sign Up
* As an unregistered and unauthorized user, I want to be able to sign up for the website. 
	* When I’m on the /signup page:
	* I would like the website to log me in upon successful completion of the sign-up form
		* So that I can seamlessly access the site’s functionality 
	* When I enter invalid data on the sign-up form:
		* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password). 
		    * So that I can try again without need to refill forms I entered valid data into.

### Log in
* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
	* When I’m on the /login page:
		* I would like to be able to enter my email and password on a clearly laid out form
		* I would like the website to log me in upon successful completion of the log-in form.
			* So that I can seamlessly access the site’s functionality
	* When I enter invalid data on the log-in form:
		* I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
            * So that I can try again without needing to refill forms I entered valid data into.

### Demo User
* As an unregistered user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in
    * When I’m on either the /signup or /login pages:
        * I can click on a Demo User button to log me in and allow me access as a normal user 
            * So that I can test the site’s features and functionality without needing to stop and enter credentials 

### Log Out
* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
	* While on any page of the site:
		* I can log out of my account and be redirected to a page 
displaying recent stories.
	        * So that I can easily log out to keep my information 
secure.

## Stories

### Create Stories
 * As a logged in user, I want to be able to post new Stories.
	* When I’m on the /new-story page:
		* I can write and submit a new Story
			* So that I can share my stories about my hobbies
			
### Viewing Stories
* As a logged in or logged out user, I want to be able to view a variety of random stories
	* When I’m on the / (root path) page:
		* I can view the titles of ten randomly posted stories
			* So that I can find an interesting story title that I can click into and read
* As a logged in user, I want to be able to view stories that I have wrote
	* When I’m on the /myStories page:
		* I can view a collection of titles of the stories I have written
			* So that I can click into these stories and update/edit them through the updating stories function
			
### Updating Stories
* As a logged in user, I want to be able to edit my stories by clicking an Edit button associated with the story anywhere that story appears.
	* When I’m on the /stories, /stories/:id, or /users/:id/stories pages:
		* I can click “Edit” to make permanent changes to stories I have posted
			* So that I can fix any errors I make in my stories
			
### Deleting Stories
* As a logged in user, I want to be able to delete my Stories by clicking a Delete button associated with the story anywhere that Story appears


## Commenting on Stories

### Create Comments
* As a logged in user, I want to be able to comment on new Stories.
	* When I’m on the /new-story page:
		* I can write and submit a comment on a Story
			* So that I can share my opinions on stories
### Viewing Comments
* As a logged in or logged out user, I want to be able to view all comments
	* When I’m on the / (root path) page:
		
* When I’m on the /(story) page:
	* I can scroll to the bottom of the page and click a comments icon
    	* So that I can view comments other users made on the story

### Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with a story I commented on.
	* When I’m on the /stories/comments, /stories/:id/comments, or /users/:id/stories/comments pages:
		* I can click “Edit” to make permanent changes to my comments on stories
			* So that I can fix any errors I make in my comments
### Deleting Comments
	* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment I made on a specific story

### Liking Stories
* As a logged in or logged out user, I want to be able to view the amount of likes a story has
* When I’m on the bottom of a page of a story:
	* I can scroll to the bottom of the page
		*So that I can view the amount of likes the story has
			
* As a logged in user, I want to be able to like stories
	* When I’m on the page of a story
		* I can scroll to the bottom of the page
			* So that I can press a button to like the story
### Following Users
* As a logged in or logged out user, I want to be able to view the amount of followers a user has
	* When I’m on the top of a user’s profile page:
		* I can view the amount of followers the user has
			
* As a logged in user, I want to be able to follow other users
	* When I’m on the top of a user’s profile page:
		* I can press the follow button
			* So that I can follow another user

* As a logged in user, I want to be view my followers
	* When I’m on my own /(username)/about page
		* I can view the amount of followers I have
	* When I click the “following” hyperlink
		* I will be redirected to the /(username)/following page
			* Where I can see the list of the users I follow
			* Where I can also choose to unfollow users that I am currently following
