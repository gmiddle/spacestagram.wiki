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
    * I would like the website to log me in upon successful completion of the log-in form.
      * So that I can seamlessly access the site's functionality
  * When I enter invalid data on the log-in form:
    * I would like the website to inform me of the validations I failed to pass, and repopulate the form with my valid entries (except my password).
      * So that I can try again without needing to refill forms I entered valid data into.

### Demo User

* As an unregistered and unauthorized user, I would like an easy-to-find button on both the `/signup` and `/login` pages to allow me to visit the site as a guest without signing up or logging in.
  * When I'm on either the `/signup` or `/login` pages:
    * I can click on a Demo User button to log me in and allow me access as a normal user.
      * So that I can test the site's features and functionality without needing to stop and enter credentials.

### Log Out

* As a logged in user, I want to log out via an easy to find log out button on the navigation bar.
  * While on any page of the site:
    * I can log out of my account and be redirected to a page displaying the home page.
      * So that I can easily log out to keep my information secure.


## Posts

### Create a Post

* As a logged in user, I want to be able to create a post.
  * When I'm on the profile page: I can create an empty post and access it.
    * So that I can add a new post separate from my existing posts.

### Viewing Posts

* As a logged in user, I want to be able to view the existing posts I have created.
  * When I'm on the profile page: I can see the posts that I have created.
    * So that I can view all of my posts in an organized way.

* As a logged in user I want to be able to view a single post that I have created.
  * When I'm on the profile page: I can view the content of the post.
    * So that I can interact with the posts through comments/likes/etc.
 
### Updating Posts

* As a logged in user, I want to be able to edit my posts by clicking an Edit button associated with the post.
  * When I'm on a post’s  page: I can click an "Edit" button to make changes to the post.
    * So that I can change the description of the post (or the image once AWS integration is complete).

### Deleting Posts
* As a logged in user, I want to be able to delete my posts by clicking a Delete button associated with the post.
  * When I'm on the post's page: I can click "Delete" to permanently delete a post I have created.
    * So that when I want to remove a post, I can.


## Comments
### Create a Comment
* As a logged in user, I want to be able to create a comment on a post.
  * When I'm on the post page: I can create, and add a description to a new comment (and later an image w/ AWS integration).
    * So that I can create specialized comments for posts.
### Viewing Comments
* As a logged in user, I want to be able to view comments on a post.
  * When I'm on the post page: I can view the comments on that post
    * So that I can see mine and others comments on that post.
### Updating Comments
* As a logged in user, I want to be able to edit my comments by clicking an Edit button associated with the comment.
  * When I'm on the post page: I can click "Edit" to make changes to comments that I created.
    * So that I can change the descriptions and update images(w/AWS integration) associated with that comment.
### Deleting Comments
* As a logged in user, I want to be able to delete my comments by clicking a Delete button associated with the comment.
  * When I'm on the post page: I can click "Delete" to permanently delete a comment I have created.
    * So that when I realize I want to remove an old or unnecessary comment I can remove it.


## Likes
### Create a Like
* As a logged in user, I want to be able to create new likes.
  * When I'm on the post page: I can click a button that will create a like for that post.
    * So that I can show that I enjoy or agree with that post.
### Viewing Likes
* As a logged in user, I want to be able to view likes that I have created.
  * When I'm on the post page: I can view if I have created a like or not by if an icon is filled in or not (most likely a heart outline (not liked) vs filled in heart(liked)).
    * So that I can follow know if I have interacted with that post or not.

* As a logged in user I want to be able to view how many likes that other users have created.
  * When I'm on the post page: I can view how many likes a post has next to the icon that I would click to like the post myself.
    * So that I can view how popular a post may be.
### Deleting Likes
* As a logged in user, I want to be able to delete my like by clicking a the same icon that I clicked to create it (similar to the heart functionality on Instagram).
  * When I'm on the post page: I can click the like icon to permanently delete a like I have created.
    * So that when I realize I want to remove old, incorrect or unnecessary likes, I can remove them.

