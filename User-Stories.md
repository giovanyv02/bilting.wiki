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

* As a logged in user, I want to be able to post new questions.
  * When I'm on the `/new-question` page:
    * I can write and submit a new Question.
      * So that I can ask a question to the whole world.

### Viewing Questions

* As a logged in user, I want to be able to view a selection of the most recent Questions.
  * When I'm on the `/` page:
    * I can view the ten most recently posted questions.
      * So that I can read and answer questions already posted.

* As a logged in user, I want to be able to view a specific question and its associated answers and follows.
  * When I'm on the `/:id` page:
    * I can view the content of the question, as well as the associated answers and follows.
      * So that I can read and interact with the questions and answers already posted.

### Updating Questions

* As a logged in user, I want to be able to edit my question by clicking an Edit button associated with the question anywhere that question appears.
  * When I'm on the `/`, `/:id`, or `/profile/:id` pages:
    * I can click "Edit" to make permanent changes to questions I have posted.
      * So that I can fix any errors I make in my question.

### Deleting Questions

* As a logged in user, I want to be able to delete my question by clicking a Delete button associated with the question anywhere that question appears.
  * When I'm on the `/`, `/:id`, or `/profile/:id` pages:
    * I can click "Delete" to permanently delete a question I have posted.
      * So that when I realize I don't want to ask that question anymore, I can remove it.

## Answers

### Create Answers

* As a logged in user, I want to be able to post an answer to a question.
  * When I'm on the `/:id` page:
    * I can write and submit a new answer.
      * So that I can reply to a question with an answer or follow-up questions.

### Viewing Answers

* As a logged in user, I want to be able to view a specific question and its associated answers and follows.
  * When I'm on the `/:id` page:
    * I can view the content of the question, as well as the associated answers and follows ordered by date, oldest being at the top.
      * So that I can read and interact with the questions and answers already posted.

### Updating Answers

* As a logged in user, I want to be able to edit my answer by clicking an Edit button associated with the answer anywhere that answer appears.
  * When I'm on the `/` or `/:id` pages:
    * I can click "Edit" to make permanent changes to answers I have posted.
      * So that I can fix any errors I make in my question.

### Deleting Answers

* As a logged in user, I want to be able to delete my answer by clicking a Delete button associated with the answer anywhere that answer appears.
  * When I'm on the `/` or `/:id` pages:
    * I can click "Delete" to permanently delete an answer I have posted.
      * So that when I realize I don't want to answer that question anymore, I can remove what I wrote before.


## Tags

### Create Tags

* As a logged in user, I want to be able to create or add a tag to my question.
  * When I'm on the `/:id` page:
    * I can create a new tag and add it to my question.
      * So that the question can have relevant tags applied to it.

### Viewing Tags

* As a logged in user, I want to be able to view a specific tag and its associated questions.
  * When I'm on the `/tags/:id` page:
    * I can view the tag, as well as the associated questions, ordered by newest.
      * So that I can read and interact with the questions related to that tag.


## Follows

### Create Follows

* As a logged in user, I want to be able to create a follow on a question.
  * When I'm on the `/:id` page:
    * I can create a follow on a question.
      * So that I can follow a specific question.

### Delete Follows

* As a logged in user, I want to be able to delete a follow off of a question that I had previously followed.
  * When I'm on the `/:id` page:
    * I can view the follow and remove it from the question.
      * So that I can stop following that question.