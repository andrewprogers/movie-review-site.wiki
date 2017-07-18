# User Model
As a prospective user
I want to be able to sign up for an account
So that I can post movies to be reviewed and post reviews

Acceptance Criteria: 
If a user is not signed in, they should see a link to sign up on every page
Clicking on the signup link should take them to a form for a new user
They will be required to input a username, password, and an email address
If the form is not filled out completely, the user will be shown one or more errors
If the form is filled out correctly, the user will be informed that they have successfully signed up

As an unauthenticated user
I want to be able to sign in
So that I can post items and review them

Acceptance Criteria:
If a user is not signed in, they should see a link to sign in on every page
Clicking on the sign in link will take them to a form to sign in
They will be required to fill in information for a valid user
If they supply invalid credentials, they should be given an error message and remain on the same page
If they supply valid credentials, they should be given a notice that they have successfully signed in
Once signed in, their username should be displayed on the banner.

As an authenticated user
I want to be able to sign out
So that no one else can post a movie or review on my behalf

Acceptance Criteria:
If a user is signed in, they should see a link to sign out on the banner of the page
Clicking on the link should sign the user out of the site immediately
Once signed out, their username should not be displayed anymore

As an authenticated user
I want to be able to edit my information
So that I can keep my profile up to date

Acceptance Criteria:
If a user is signed in, they should be able to click on their username to view their profile
This page should include a link to edit the profile information
On the edit page, the user should see fields to update their user information (this user story needs additional info once we decide what other things will go on a users profile)
The form should be pre-filled with the users current profile information
If the user submits an edit without an email address or password, is should not save successfully, and the user should be shown an error
Otherwise, the new profile information should be saved, and the user should be informed of this.

As an authenticated user
I want to be able to delete my account
So that my information is no longer retained by the app

Acceptance Criteria:
If a user is signed in on their profile page, they should see a link to delete their account
When the link is clicked, the user should be signed out and the profile should be deleted
The user’s account information should be deleted by the database
Any movies or reviews posted by the user should also be deleted, and should not be able to be viewed anymore
