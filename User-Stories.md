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

* As a logged in _or_ logged out user, I want to be able to view a selection of the most recent Questions.
   * When I'm on the home(`/`) page:
    * I can view questions posted in the order of most recent first.
      * So that I can read the recent questions and answers to learn about any topics that may interest me.

* As a logged in _or_ logged out user, I want to be able to view a specific questions and its associated answers.
   * When I'm on the `/questions/:id` page:
    * I can view the content of the question, as well as the associated responses.

### Updating Questions

* As a logged in user, I want to be able to edit my questions by clicking an Edit button associated with the question anywhere that the question appears.
  * When I'm on the `/`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors or reword any of my questions. 

### Deleting Questions

* As a logged in user, I want to be able to delete my questions by clicking a Delete button associated with the question anywhere that question appears.
  * When I'm on the `/`, `/questions/:id`, or `/users/:id/questions` pages:
    * I can click "Delete" to permanently delete a question I have posted.
      * So that if I have found the answer on my own, I can easily remove it.




