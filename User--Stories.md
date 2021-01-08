
[](#login)Login
---------------

As an **unauthorized user**, I want to **be able to login to the website via a form**, so that I can **access my private information**.

### [](#questions)Questions

*   Will the user enter a username or an email address to login?
    *   User will login via email and password
*   What routes should we use for login?
    *   User will login via `/users/login` route
*   Where should the user be redirected after login?
    *   User will be redirected to the `/` homepage
*   Will we allow OAuth authentication via a third party?
    *   Not yet -- maybe in a future story
*   What happens if the user doesn't exist yet?
    *   Display the message `Login Failed For The Password and Email`
*   What happens if the user enters the wrong password?
    *   Display the message `Login Failed For The Password and Email`
*   Should this story include allowing a user to reset their password?
    *   Not yet -- maybe in a future story
*   Should logging in use session-based or use token-based authentication?
    *   We will use session-based auth

### [](#acceptance-criteria)Acceptance Criteria

1.  **Given** that I'm a logged-out user and
    *   **When** I'm on the `/users/login` route
    *   **Then** there will be a login form with an email and password field and a "Login" button to submit the form.
2.  **When** I try to fill out the form with an invalid email and password combination and press Enter or press the "Login" button
    *   **Then** at the top of the form, "I will see a Login Failed For The Password and Email"`
3.  **When** I try to fill out the form with an email that doesn't exist in the system and press Enter or press the "Login" button
    *   **Then** at the top of the form, I will "Login Failed For The Password and Email"`
4.  **When** I try to fill out the form with a valid email and password and press Enter or press the "Login" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a logged-in user
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in
6.  **Given** that I am a logged-out user
    *   **When** I try to navigate to the homepage at the `/` route
    *   **Then** I will be redirected to the `/users/login` route

[](#signup)Signup
-----------------

As an **unauthorized user**, I want to **be able to sign up for the website via a signup form**, so that I can **access Fitness Overflow**.

### [](#questions-1)Questions

*   Will the user enter a username and an email address to signup?
    *   Yes, a username, email, and password is required for signup
*   Will we confirm their password during signup?
    *   Yes, the password will be compared with the 'confirm password' field
*   What routes should we use for signup?
    *   The /users/signup route will be used for signup
*   Where should the user be redirected after signup?
    *   The user will be redirected to the homepage after signup
*   What happens if the user with the username or email already exists?
    *   If the user already exists, we will throw an error saying the email address is already in use 
*   What happens if the user enters the wrong password confirmation?
    *   If the user enters a wrong password confirmation we will throw an error saying 'Confirm Password does not match Password'

### [](#acceptance-criteria-1)Acceptance Criteria

1.  **Given** that I'm a user who has not signed up yet and
    *   **When** I'm on the `/users/signup` route
    *   **Then** there will be a signup form with an email, username, and password field and a "Sign Up" button to submit the form.
2.  **When** I try to fill out the form with an email or username that already exists with a valid password and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `User with that email or username already exists.`
3.  **When** I try to fill out the form with a password that lacks an uppercase letter, a lowercase letter, a number or a special character and press Enter or press the "Sign Up" button
    *   **Then** at the top of the form, I will see a red message `Password must contain an uppercase and lowercase letter, number and special character .`
4.  **When** I try to fill out the form with a valid email, username, and password and press Enter or press the "Sign Up" button
    *   **Then** I will be redirected to the homepage at the `/` route.
5.  **Given** that I am a user that just signed up
    *   **When** I refresh the homepage at the `/` route
    *   **Then** I will still be logged in

[](#demo-user)Demo User
-----------------------

As a **first-time user who just wants to demo Fitness Overflow**, I want to **be able to try out the site with a demo user login via a single button click on the login and signup form**, so that I can **access Fitness Overflow without having to go through the trouble of creating a new account**.

### [](#questions)Questions
*   How do I make sign in as a demo user?
    *   A demo user is filled into the login form by default.
*   What can I do as a demo user?
    *   A demo user should be able to have full access to general user tools.


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I want to login without signing up to fitnessOverflow with an account
    *   **When** I click the 'login' button on the login page
    *   **Then** I will be given full access to fitnessOverflow



[](#logout)Logout
-----------------

As a **logged-in user**, I want to **logout via a button on the navigation bar**, so that I can **hide my account information to the rest of the users on this device**.

### [](#questions)Questions
*   What routes should we use for logout?
    *   The 'users/logout' route will be used to logout
*   Where should the user be redirected for logout?
    *   The user will be redirected to the '/users/login' route when logging out
*   Where will the logout button be shown?
    *   The logout button will be shown in the top right-hand corner of every page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I click on the logout button in the top right-hand corner
    *   **Then** the '/users/logout' route will be used
2.  **When** '/users/logout' route is used
    *   **Then** The users authentication will be revoked and they will be redirected to the '/users/login' route


[](#see-all-the-questions)See all the Questions
-----------------------------------------

As a **logged-in user**, I want to **see all the questions that users have made in Fitness Overflow as a list on the homepage**.

### [](#questions)Questions
*   What route should show all of the questions?
    *   The '/' route should display all the questions
*   How should questions be ordered by default?
    *   Questions should be ordered by newest first.

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user
    *   **When** I'm on the '/' route
    *   **Then** all of the questions will be displayed on the body of the page
2.  **Given** that I am on the '/' route
    *   **When** there are questions to be displayed
    *   **Then** the questions will be ordered by newest first


[](#search-for-questions)Search for Questions
-----------------------------------------
As a logged in user, I want to be able to search questions by keyword, so that I can see all questions that fulfill my search criteria.

### [](#questions)Questions
*   What route is used to display matching questions?
    *   The /api/search route will be used query the database for matching questions
*   How should the questions be queried?
    *   Any questions that have a title that includes the search term will be shown.
*   What order should the matching questions be displayed in?
    *   Matching questions will be displayed by newest first
*   Will searching for questions require a page refresh?
    *   No, the page will use AJAX to update the questions to only show the matching questions


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on the '/' route
    *   **When** I type in a keyword that matches in the search bar and click search
    *   **Then** the database  will be queried to find matching questions and display them on the same page
2.  **When** a list of questions is being displayed
    *   **Then** the questions will be ordered by newest first



[](#create-a-question)Create a question
---------------------------------

As a **logged-in user**, I want to **create a question via a form, so that I can **ask questions to other users**.

*   What route should be used to create a question?
    *   We will use the '/questions/ask' route to create a question
*   Should the page be redirected after creating a question?
    *   Yes, redirect to the main page
*   Should we confirm that questions have content filled in?
    *   Yes, all content should be required to be filled in.

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on the '/' route
    *   **When** I click the 'Ask a question' button on the top of the page
    *   **Then** I will be redirected to the '/questions/ask' page and given a form to fill out
2.  **Given** that I am on the '/questions/ask' page
    *   **When** I fill in all of the form elements and click the 'Post Question' button
    *   **Then** The question will be created and I will be redirected to the main page
3.  **Given** that I have not completely filled out the 'create question' form
    *   **When** click the 'Post Question' button
    *   **Then** an error will be thrown displaying the inputs that we left blank

[](#edit-a-question)Edit a Question
-----------------------------

As a **logged-in user**, I want to **be able to edit my own question that I created and show others that I edited it**, so that I can **better convey my thoughts and let others know that my thoughts may have changed**.



### [](#questions)Questions
*   What route should be used to edit posts?
    *   The /question/questionId/edit route
*   Who should be allowed to edit posts?
    *   Only the user who created the post



### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a questions page
    *   **When** I click the 'edit' button at the bottom of the question
    *   **Then** I will be redirected to the '/question/questionId/edit' page and given a form to fill out
2.  **Given** that I am on the '/question/questionId/edit' page
    *   **When** I modify the form elements and click the 'Edit Question' button
    *   **Then** I will be redirected to the edited question


[](#delete-a-question)Delete a question
---------------------------------

As a **logged-in user**, I want to **be able to delete my own question**, so that I can **retract my thoughts from the rest of the users so none of the users in Fitness Overflow can see it anymore, including myself**.

### [](#questions)Questions
*   What route should be used to delete a post?
    *   The /question/questionId/delete route
*   Who should be allowed to deleted a post?
    *   Only the user who created the post should be able to delete it
*   Will the user be redirected after deleting a question?
    *   Yes, the user will be redirected to the home page

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a questions page
    *   **When** I click the 'delete' button at the bottom of the question
    *   **Then** a I will be redirected to a page to confirm the deletion
2.  **Given** I want to delete the question
    *   **When** I click 'yes'
    *   **Then** The question will be deleted and I will be redirected to the homepage
3.  **Given** I don't want to delete the question
    *   **When** I click 'cancel'
    *   **Then** The question will not be deleted and I will be put back on the main page


[](#like-a-answer)Upvote/Downvote an answer
-----------------------------

As a **logged-in user**, I want to **be able to upvote/downvote an answer**, so that I can **convey my opinions on a answer to all other users**.

### [](#questions)Questions
*   Who should be able to upvote/downvote answers?
    *   Any logged in user can upvote/downvote an answer
*   Should it require a page refresh?
    *   Should not require a page refresh, use AJAX
*   How many times should a user be able to upvote/downvote a post?
    *   Each user can change their vote, but can only have 1 vote on each post

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a questions page
    *   **When** I click the 'upvote'/'downvote' button at the bottom of the question
    *   **Then** an upvote/downvote will appear
1.  **Given** that I have already made an upvote/downvote and would like to change it
    *   **When** I click the 'upvote'/'downvote' button at the bottom of the question
    *   **Then** the my vote will change to match my new click



[](#see-number-of-likes-for-a-question)See number of likes for a question/answer
-------------------------------------------------------------------

As a **logged-in user**, I want to **be able to see the number of likes for a single question/answer**, so that I can **see how many other users liked this question/answer**.

### [](#questions)Questions
*   Where should the rating of a question/answer be displayed?
    *   Next to the question/answer

### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a questions page
    *   **When** I look at the question
    *   **Then** an upvote/downvote icon will appear at the bottom


[](#answer-questions)Answer Questions
---------------------------------------

As a **logged-in user**, I want to **be able to answer existing questions**, so that I can **help others understand their issues**.

### [](#questions)Questions
*   How do I answer a question?
    *   There will be a required textarea under the question that you can fill in
*   What questions can I answer?
    *   Any logged in user can answer any question from another user
*   What kind of values does the answer take?
    *   The answer accepts a required text input


### [](#acceptance-criteria)Acceptance Criteria
1.  **Given** that I'm a logged in user on a questions page
    *   **When** I click the 'Answer Question' button
    *   **Then** I will be redirected to the '/questions/questionId/answer' page, and be given a textarea to fill out
2.  **Given** That I have submitted a new answer
    *   **When** I reload the page
    *   **Then** the answers will appear under the question sorted by oldest