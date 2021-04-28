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
