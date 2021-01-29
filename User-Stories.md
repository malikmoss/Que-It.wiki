b# Login
- As an unauthorized user, I want to be able to login to the website via a form, so that I can access my private information.

## Questions
- Will the user enter a username or an email address to login?
  - User will login via email and password
- What routes should we use for login?
  - User will login via `/account` route
- Where should the user be redirected after login?
  - User will be redirected to the `/` homepage
- Will we allow OAuth authentication via a third party?
  - Not yet -- maybe in a future story
- What happens if the user doesn't exist yet?
  - Display the message <br>
    <span style="color: red">Invalid Login :frowning: please try again.</span>
- What happens if the user enters the wrong password?
  - Display the message <br>
    <span style="color: red">Invalid Login :frowning: please try again.</span>
- Should this story include allowing a user to reset their password?
  - Yes -- similar to setting a password in the first place, will work on exact implementation later.
- Should logging in use session-based or use token-based authentication?
  - We will use token-based auth for now

### Acceptance Criteria

1. **Given** that I'm a logged-out user and
   - **When** I'm on the `/account` route
   - **Then** there will be a login form with an email and password field and a
     <button>Login</button> button to submit the form.
2. **When** I try to fill out the form with an invalid email and password
   combination and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message <br>
       <span style="color: red">Invalid Login :frowning: please try again.</span>
3. **When** I try to fill out the form with an email that doesn't exist in the
   system and press Enter or press the "Login" button
   - **Then** at the top of the form, I will see a red message <br>
    <span style="color: red">Invalid Login :frowning: please try again.</span>
4. **When** I try to fill out the form with a valid email and password and press
   press Enter or press the "Login" button
   - **Then** I will be redirected to the homepage at the `/` route.
5. **Given** that I am a logged-in user
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in
6. **Given** that I am a logged-out user
   - **When** I try to navigate to the homepage at the `/` route
   - **Then** I will be redirected to the `/account` route

## Signup

As an **unauthorized user**, I want to **be able to sign up for the website
via a signup form**, so that I can **access QueÏt**.

### Question

- Will the user enter a username and an email address to signup?
  - Yes
- Will we confirm their password during signup?
  - Yes
- What routes should we use for signup?
  - Create a main login route `/login`
  - Add a signup form to this page
  - Require the user to have all fields filled in adequately for the signup form before activating the submit button
  - If all fields are not filled out, disable the submit button
  - If login credentials match or signup is successful, redirect to homepage `/`
- Where should the user be redirected after signup?
  - The homepage `/` route
- Will we allow OAuth authentication via a third party?
  - Not yet, maybe later
- What happens if the user with the username or email already exists?
  - Add error message indicating the account already exists
- What happens if the user enters the wrong password confirmation?
  - Add error message indicating invalid credentials

### Acceptance Criteria

1. **Given** that I'm a user who has not signed up yet and
   - **When** I'm on the `/account` route
   - **Then** there will be a signup form with an email, username, and password
     field and a "Sign Up" button to submit the form.
2. **When** I try to fill out the form with an email or username that already
   exists with a valid password and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `User with that email or username already exists.`
3. **When** I try to fill out the form with a password shorter than 6 characters
   and press Enter or press the "Sign Up" button
   - **Then** at the top of the form, I will see a red message
     `Password must be at least 6 characters long.`
3. **When** I try to fill out the form with a valid email, username, and
   password and press Enter or press the "Sign Up" button
   - **Then** I will be redirected to the homepage at the `/` route.
4. **Given** that I am a user that just signed up
   - **When** I refresh the homepage at the `/` route
   - **Then** I will still be logged in

## Demo User

As a **first-time user who just wants to demo QueÏt**, I want to **be able to
try out the site with a demo user login via a single button click on the login
and signup form**, so that I can **access QueÏt without having to go through
the trouble of creating a new account**.

...Questions and Acceptance Criteria

## Logout

As a **logged-in user**, I want to **logout via a button on the navigation
bar**, so that I can **hide my account information to the rest of the users
on this device**.

...Questions and Acceptance Criteria

## See all the Ques

As a **logged-in user**, I want to **see all the ques that users have made
in QueÏt as a list on the homepage**, so that I can **see what are on other
users' minds**.

...Questions and Acceptance Criteria

## Create a Que

As a **logged-in user**, I want to **create a que via a form at the top of the
homepage**, so that I can **tell others my current thoughts**.

...Questions and Acceptance Criteria

## Edit a Que

As a **logged-in user**, I want to **be able to edit my own ques that I created
and show others that I edited it**, so that I can **better convey my thoughts
and let others know that my thoughts may have changed**.

As a **logged-in user**, I want to **see if ques that other users made have
been edited**, so that I can **see if there was a difference in their original
que**.

...Questions and Acceptance Criteria

## Delete a Que

As a **logged-in user**, I want to **be able to delete my own que**, so that I
can **retract my thoughts from the rest of the users so none of the users in
QueÏt can see it anymore, including myself**.

...Questions and Acceptance Criteria

## Upvote a Que (rajaab)

As a **logged-in user**, I want to **be able to upvote a que**, so that I
can **convey my appreciation for a que to all other users**.

...Questions and Acceptance Criteria

## Downvote a Que (rajaab)

As a **logged-in user**, I want to **be able to downvote a que**, so that I
can **convey my dislike for a que to all the other users**.

Malik...Questions and Acceptance Criteria

## Unvote

As a **logged-in user**, I want to be able to **remove an upvote/downvote** so that I **can retract my opinion on a que.**

Malik...Questions and Acceptance Criteria

## See number of likes for a Que

As a **logged-in user**, I want to **be able to see the number of likes for a
single que**, so that I can **see how many other users liked this que**.

Bryan ...Questions and Acceptance Criteria

## User Profile Page

As a **logged-in user**, I want to **be able to see all the ques that I
created**, so that I can **browse through all my thoughts I shared with the
other users on QueÏt**.

As a **logged-in user**, I want to **be able to see all the ques for a single
user other than myself**, so that I can **browse through all the thoughts for
the user that I'm interested in knowing more about at the moment**.

Bryan ...Questions and Acceptance Criteria
