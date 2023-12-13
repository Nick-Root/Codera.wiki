# User Stories

## Users

### Sign Up

* As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the `/signup` page:
    * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the sign-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the sign-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
    * So that I can try again without needing to refill forms I entered valid data into.

### Log in

* As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
  * When I'm on the `/login` page:
    * I would like to be able to enter my email and password on a clearly laid out form.
    * I would like the website to log me in upon successful completion of the lob-up form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-up form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy to find and clear button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying recent FauxTweets.
      * So that I can easily log out to keep my information secure.


## Questions

### Create Questions

* As a logged in user, I want to be able to post new Questions. 
   * When I'm on the home (`/`) page:
      * I can click on the add questions button create a coding related question.
      * So that I can share my question on the forum for other users to respond to.

### Viewing Questions

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent questions.
   * When I'm on the home(`/`) page:
     * I can view questions posted in the order of most recent first.
      * So that I can read the recent questions that may interest me.

* As a logged in _or_ logged out user, I want to be able to view a specific question.
   * When I'm on the `/questions/:id` page:
      * I can view the content of the question.

* As a logged in user I want to be able to see a list of all of the questions I have created.
   * When I am on the `/questions/current` page:
     * I can view all of the questions that I have created.

### Updating Questions

* As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the question anywhere that the question appears.
  * When I'm on the `/`, `/questions/:id`, or `/questions/current` pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors or reword any of my questions. 

### Deleting Questions

* As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the question anywhere that question appears.
  * When I'm on the `/`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete a question I have posted.
      * So that if I have found the answer on my own, I can easily remove it.


## Comments

### Create Comments

* As a logged in user, I want to be able to post new comments.
  * When I'm on the `/question/:id` page:
    * I can click on the comment and create a comment
      * So that I can create a comment to a question

### Viewing Comments

* As a logged in _or_ logged out user, I want to be able to view a list of the comments
  * When I'm on the `/question/:id page:
    * I can view the most recent comments.
      * So that I can read and interact with the most recent comments.

 * When I’m on `/comments/current`:
    * I should see a list of questions that I have made


### Updating Comments

* As a logged in user, I want to be able to edit my comments by clicking on a pop up with the delete option.

  * When I'm on the `/question/:id` pages:
    * If I’m a logged in user, I should click on an edit button to edit the comments I’ve made. 
      * So that I can edit my comments if I need to.
 
  * When I’m on `/comments/current`:
    * I should see a list of questions that I have made comments to with a button to edit comments.
      * So that I can edit all my comments in one place

### Deleting Comments

* As a logged in user, I want to be able to delete my comment by clicking a pop up with the delete option.

   * When I'm on the `/question/:id` pages:
     * If I’m a logged in user, I should click on an popup option to delete the comments I’ve made. 
       * So that I can edit my comments if I need to.
  
  * When I’m on `/comments/current`:
    * I should see a list of questions that I have made comments to with popup option to delete comments.
      * So that I can delete all my comments in one place



## Saved Questions

### Create Saved Questions 

* As a logged in user, by clicking on the save question button I want to be able to save questions to answer later.
   * When I'm on the `/` or `/question/:id` pages:
      * If there are any questions that I would like to save for later I can click on the save question button to add to a list of saved 
        questions.

### View Saved Questions

* As a logged in user, by clicking on a “Saved” button, I want to be able to view all my questions saved for later.
  * When I’m on any page:
    * A “Saved” button will appear somewhere on the nav bar
  * When I’m on the ‘/saved’ page:
    * I want to be able to view questions I’ve saved for later

### Delete Saved Questions

* As a logged in user, by clicking on a “Saved” button, I want to be able to view all my questions saved for later, with a button that gives the option to delete the post from the saved for later section
  * When I’m on the ‘/saved’ page:
    * An option to delete posts from my saved for later is available

### Create Topics/Tags on a Question

* As a logged in user, when creating a question, I’m able to add tags to my question
	* When I’m in the create a question modal:
		* I should be able to add topics/tags to my question

### View Topics/Tags on a Question

* As a logged in or logged out user, when viewing a question at the `/question/:id` or ‘/’ pages:
	* Topics/Tags that have been added by the creator are visible somewhere in the 
           question display box

* As a logged in or logged out user, when viewing the `/topic/:id` page:
	* All questions relating to the topic appear (with proper tags) 

### Delete Topics/Tags on a Question

* As a logged in user, I should be able to remove topics/tags from my question
	* When I am editing my question:
	  * I should have the option to remove topics from the question.




