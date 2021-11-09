# User
* GET /users/:id Fetches a specific user
* POST /users - Adds a user to the database
* PUT /users/:id - Edits existing user info

# Post
* GET /posts - Fetches posts and corresponding images, comments, and likes table.
* GET /posts/:id - Fetches specific post corresponding images, comments, and likes table.
* POST /posts - Adds a new post to the database
* PUT /posts/:id - edits existing post info
* DELETE /posts/:id - Destroys an existing post in the database

# Comment
* POST /posts/:id/comments - adds a new comment to the corresponding post
* PUT /posts/:id/comments/:id - edits an existing comment
* DELETE /posts/:id/comments/:id - deletes an existing comment

# Likes
* GET /posts/:id/likes - fetches all likes in a post
* GET /comments/:id/likes - fetches all likes in a comment
* POST /posts/:id/likes - adds a like to a post
* POST /comments/:id/likes - adds a like to a comment
* DELETE /posts/:id/likes - deletes a like to a post
* DELETE /comments/:id/likes deletes a like to a comment

# Followers
* GET /users/:username/followers - fetches all followers pertaining to a user
* GET /users/:username/following - fetches all users the corresponding users follows
* POST /users/:id/followers - creates a new one way follow relationship between two users
* DELETE /users/:id/followers - deletes a follow relationship