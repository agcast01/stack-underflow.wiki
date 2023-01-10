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

### Ask Question
* As a logged in user, I want to be able to post new Questions.
  * When I'm on the '/new_question' page:
    * I can write and submit a new question.
      * So that I can find help for my coding problems.

### Viewing Questions
* As any user, I want to be able to view questions
  * When I'm on the '/questions' page:
    *I can view the ___ most recently posted questions.
      * So that I can read and interact with the questions of fellow developers

* As any user, I want to be able to view a specific question and its assosciated answers and upvotes/downvotes.
  * When I'm on the '/questions/:id' page:
    * I can view the content of the question, as well as the assosciated answers and upvotes/downvotes.
      * So that I can read and interact with the questions of my fellow developers, and add my own answers to the question in the answers

### Updating Questions

* As a logged in user, I want to be able to edit my questions by clicking an edit button assosciated with my question anywhere my question appears.
  * When I'm on the '/questions', '/questions/:id' or '/users/:id/questions' pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors I make in my question

### Deleting Questions

* As a logged in user, I want to be able to delete my questions by clicking a delete button associated with my question anywhere my question appears.
  * When I'm on the '/questions', '/questions/:id' or '/users/:id/questions' pages:
    * I can click "Delete" to permanently delte a question I have posted.
      * So that when I realize my question was bad, I can easily remove it.

## Answers
### Answer Question
* As a logged in user, I want to be able to post new answers.
  * When I'm on the '/new_answer' page:
    * I can write and submit a new answer.
      * So that I can answer somebody's coding question.

### Updating Answers

* As a logged in user, I want to be able to edit my answers by clicking an edit button assosciated with my answer anywhere my answer appears.
  * When I'm on the '/questions/:id' or '/users/:id/answers' pages:
    * I can click "Edit" to make permanent changes to answers I have posted.
      * So that I can fix any errors I make in my answer

### Deleting Answers

* As a logged in user, I want to be able to delete my answers by clicking a delete button associated with my answer anywhere my answer appears.
  * When I'm on the '/questions/:id' or '/users/:id/answers' pages:
    * I can click "Delete" to permanently delte am answer I have posted.
      * So that when I realize my answer was bad, I can easily remove it.
