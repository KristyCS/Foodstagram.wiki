## User
* As an unregistered user, I want to be able to sign up for the website via a sign-up form.
  * When I'm on the /register page:
  * I would like to be able to enter my first name, last name, email, username, and preferred password on a clearly laid out form.
  * I would like the website to log me in upon successful completion of the sign-up form.
  * So that I can seamlessly access the site's functionality
  * I would like the option to be able to edit my profile after creation such as password change or email.
* When I enter invalid data on the sign-up form:
  * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
  * So that I can try again without needing to refill forms I entered valid data into.

## Images
* As an authorized user, I can:
  * View all posts from my following. 
  * Create new post with captions and hashtags. 
    * By clicking the `Create new post` button in the top navigation bar, a form should pop up. 
    * Upload images from computer(required), optional to fill out captions and hashtags.
    * A new post should be created by clicking submit button. 
  * Edit an existed post.
    * Edit button should be accessed in my_profile page, beside each post.
    * By clicking edit button, a form with current image_url, captions and hashtags will pop up.
    * All fields in the form is editable. User can replace new image, edit captions or hashtags.
    * After editing, the post get updated by clicking update button.
  * Delete an existed post.
    * Delete button should be accessed in my_profile page, beside each post.
    * By clicking delete button, the specified post should be deleted from database.
* As a general user, I can:
  * View all post reversely ordered by time sequence.
## Comments
* As a logged in user, I can:
  * Read all comments on an image
    * When I click on an image, the comments of the image are displayed on a panel to the right of the image
  * Write a comment on an image
    * When I click on an image, I can write a comment in the input field located at the bottom of the comments panel
    * I can post my comment by clicking on the Post button on the right end of the comment input field
  * Edit a comment on an  image:
    * When I click on the Edit button below the comment, an edit box/modal opens with the comment in it for editing
  * Delete my comment from an image
    * When I click on the Delete button below the comment, the comment should be permanently removed from the image		
  * Delete another user's comment from my image
    * When I click on the Delete button below the comment, the comment should be permanently removed from the image
  * Like a comment on an image
    * When I click on the heart button to the right of the comment, its color should change to red, indicating that I have liked the comment
      * The total number of likes for the comment should increase by 1
  * Remove my like from a comment 
    * When I click on the red-colored heart button to the right of the comment, its color should change to white, indicating that I have removed my like from the comment
      * The total number of likes for the comment should decrease by 1

## Likes

* As an unregistered user 
  * I would like to see posts with a ‘like’ counter to know how much recognition and traction the post has gotten.
* As a registered user
  * I want to see specific users that liked what content if I choose to do so
  * I should be able to give a content my seal of approval or like through a visible button close to the post interaction area.
  * If I accidentally liked a content I want to be able to remove my like making my like a unique count.


## Following

* As a registered user 
  * I want the option to follow other users. 
     * Clicking on a users follow button will follow that user.
     * Once a user is followed any new post made by them will appear on my Photo Feed. 
 


## Photo Feed

* As a registered user, I want posts made by anyone that I am following to populate my Photo Feed. 
   * Selecting a photo from my feed will give me options to like or comment.

