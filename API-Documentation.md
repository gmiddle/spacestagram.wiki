This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## Single User Page

A logged in user may Create, Update and Delete a page (that displays only their created content and profile info).

  * `POST /api/comments`
  * `PUT /api/comments/:id`
  * `DELETE /api/comments/:id`


## Posts

A logged in user may Create, Update, and Delete a post without causing a refresh/redirect.

  * `POST /api/posts`
  * `PUT /api/posts/:id`
  * `DELETE /api/posts/:id`


## Comments

A logged in user may Create, Update, and Delete a comment without causing a refresh/redirect.

  * `POST /api/comments`
  * `PUT /api/comments/:id`
  * `DELETE /api/comments/:id`


## User Feed

A logged in user may Read a page that has content from other users that are followed by the logged-in user.

  * `READ /api/feed`


