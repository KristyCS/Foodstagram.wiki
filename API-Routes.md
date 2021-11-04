# User
* GET /user - Fetches user info upon login
* POST /user - Adds a user to the database
* PUT /user/:id - Edits existing user info

# Post
* GET /post - Fetches posts and corresponding images, comments, and likes table.
* GET /post/:id - Fetches specific post corresponding images, comments, and likes table.
* POST /post - Adds a new post to the database
* PUT /post/:id - edits existing post info
* DELETE /post/:id - Destroys an existing post in the database

# Comment
* POST /post/:id/comment - adds a new comment to the corresponding post
* PUT /post/:id/comment/:id - edits an existing comment
