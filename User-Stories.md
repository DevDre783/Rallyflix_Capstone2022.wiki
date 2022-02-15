# Users
## Sign Up
  * As an unregistered and unauthorized user, I want to be able to sign up for the website via a sign-up form.
    * When I'm on the /signup page:
      * I would like to be able to enter my email, username, and preferred password on a clearly laid out form.
      * I would like the website to log me in upon successful completion of the sign-up form.
        * So that I can seamlessly access the site's functionality
    * When I enter invalid data on the sign-up form:
      * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid 
        entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

## Log In
  * As a registered and unauthorized user, I want to be able to log in to the website via a log-in form.
     * When I'm on the /login page:
       * I would like to be able to enter my email and password on a clearly laid out form.
       * I would like the website to log me in upon successful completion of the log-in form.
         * So that I can seamlessly access the site's functionality
     * When I enter invalid data on the log-in form:
       * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid 
         entries (except my password).
         * So that I can try again without needing to refill forms I entered valid data into.

## Demo User 
  * As an unregistered and unauthorized user, I would like an easy to find and clear button on both the /signup and /login pages to allow me to visit the site as a guest without signing up or logging in.
    * When I'm on either the /signup or /login pages:
      * I can click on a Demo User button to log me in and allow me access as a normal user.
        * So that I can test the site's features and functionality without needing to stop and enter credentials.

## Log Out 
  * As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
    * While on any page of the site:
      * I can log out of my account and be redirected to the home page, where I can sign up or log back in.
        * I can easily log out to keep my information secure.

# Favorites list
## Create Lists
  * As a logged in user, I want to be able to create new list.
    * When I'm on the /favorites page: 
      * I can enter a name for my list and submit.
        * I should have a new list displayed dynamically. 

## View lists
  * As a logged in user, I can view my created lists and have access to them.
  * Clicking on a list will show me a list of all my added Rally clips/videos for that list.
  * I can click on the Rally videos in that list, and it should redirect me to that specific Rally video page.

## Update Lists
  * As a logged in user, I can update my lists so that I can change the name of it.
  * On the /favorites page, there is a edit button next to each list where upon clicking, I can enter in a new/updated name in the input field and submit.
  * Upon submission, the updated list name should be dynamically updated.

## Delete Lists
  * As a logged in user, I can delete my lists along with its content
  * On the /favorites page, there is a delete button next to each list
  * Clicking the delete button should dynamically remove the specified list off the favorites page of list
endpoint /favorites/:listId/delete

## Add Rally Videos to list
  * As a logged in user, I can add Rally Videos to a specific list of mine so that I can add and organize it into my collection of Rally Videos.
  * On a specific Rally Videos detail page or form the browse page, there is a button to add a Rally Videos to a specific list of mine via dropdown choices.
  * When I click this add button, the page has a dropdown of choices that allows me to choose from my existing lists on the favorites page to add to and submit.
  * Upon submitting, I will receive a success message that my Rally Videos has been added to my specified list. 

## Delete Rally Videos from list
  * As a logged in user, I can remove Rally Video(s) off of my list so that I can organize my favorites page.
  * On a specific list, there is a list of Rally Videos where next to each one there is a button to remove the Rally Video off that list.
  * Clicking it should dynamically remove the Rally Video off the list of Rally Videos in that list.


# Rally Videos
## Read
  * As a user, we can navigate to the /browse page that displays Rally Videos
    * So that I can browse the Rally Videos collection on the site
  * As a logged in user, I will be able to click the logo to travel to the /browse component where I can view the collection of Rally Videos
  * There should be a clear display of Rally Video title with the respective video file
  * Each Rally Video should include a link to that Rally Video's single resource page (/browse/:rallyId)

# Reviews
## Read
  * As a user, I can navigate to a specific Rally video page and view its reviews so that I can read reviews for that specific Rally video.
  * On the specific Rally video page there should be a reviews section that has a list of reviews. 
  * For each review, there should be a reviewer, the review itself, and a timestamp displayed. 

## Create Review
  * As a logged in user, I can navigate to a specific Rally video page and add a review to that Rally video so that I can express my opinions on the specific Rally video and let other users read it.
  * On the specific Rally video page there should be a text-area and a "Leave a Review Form" button where I can submit my review.
  * Upon submission, I should dynamically see my review render in the reviews section. 

## Update Review
  * As a logged in user, I can navigate to a specific Rally video page and update my review for that video so that I can modify my opinions on the specific Rally video and let other users read it.
  * On the specific Rally video page there should be an edit button next to my review.
  * When I click on it, it should to edit my review via an edit review form.
  * Upon submission, I should dynamically see my review render in the reviews section. 

## Delete Review
  * As a logged in user, I can navigate to a specific Rally video page and delete my review(s) for that page so that I can delete my opinions on the specific Rally video and so other users cannot read it.
  * On the specific Rally video page there should be an delete button next to my review.
  * When I click on the delete, I should dynamically see my review removed from the reviews section.

# ThumbsUp/ThumbsDown
## Read
  * All users can view the ThumbsUp/ThumbsDown for a specific Rally video on the Rally video's page and on the /browse Rally videos page.

## Create
  * As a logged in user, I can ThumbsUp/ThumbsDown a specific Rally video that I like/dislike.
  * On that specific Rally video's detail page, there should be an ThumbsUp/ThumbsDown button. 
  * When I click on a ThumbsUp/ThumbsDown button, the selection will remain highlighted for that logged in user.

## Update
  * As a logged in user, I can undo my ThumbsUp/ThumbsDown.
  * When I unclick the ThumbsUp/ThumbsDown button that I originally selected, both ThumbsUp/ThumbsDown buttons will not be active as if the vote never happened