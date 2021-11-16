# User-facing routes

## `/login`

### Log in page

This page displays a log in form

* `GET /login`
* `POST /login`

## `/signup`

This page displays a signup form.

### Sign up page

* `GET /signup`
* `POST /signup`

## `/users/:id`
### User Profile Page
This page displays the profile page for the user which includes the content that they have created.  It also displays a navigation bar with a logout and home(logo) button.  Each piece of content (Posts) can be clicked to take the user to the specific page for that Post that will have more details like comments, likes, short description, and an image (w/ AWS integration).


## `/posts/:id`
### Page for a single post
This page displays a specific Post, as well as a navigation bar with a logout button and a home(logo) button.  This page shows more details of the post like comments, likes, short description, and an image (w/ AWS integration).  The user can view other comments and click a button to add their own comment and/or like.  The logged in user can update or delete comments that they own and add and delete likes that they own.  




