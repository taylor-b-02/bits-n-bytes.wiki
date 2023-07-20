# API Routes (SUBJECT TO CHANGE!)
This web app uses the following API routes along with React to provide a single page app experience for the user. 

## User Routes
Returns users and associated entities. 
* `GET /api/users` - Returns a list of users
* `GET /api/users/:user_id/follow` - Allows the logged in user to follow another user
* `DELETE /api/users/:user_id/follow` - Allows the logged in user to unfollow another user 
* `GET /api/users/:user_id` - Return the user by id
* `GET /api/users/:user_id/images` - Returns a list of images by user's id

## Authentication Routes
Authenticates and authorizes the user.
* `GET /api/auth` - Authenticates a user
* `POST /api/auth/login` - Logs a user in
* `GET /api/auth/logout` - Logs a user out
* `POST /api/auth/signup` - Signs a user up
* `GET /api/auth/unauthorized` - Returns an error message and a 401 status code

## Image Routes
* `GET /api/images` - Returns a dictionary of all images
* `GET /api/images/:image_id` - Returns the image by id
* `POST /api/images` - Uploads an image to AWS and database if user is logged in
* `DELETE /api/images/:image_id` - Deletes an image by id
* `GET /api/images/:image_id/counts` - Returns the like count and comment count of an image
* `GET /api/images/:image_id/likes` - Check if the logged in user liked this image
* `POST /api/images/:image_id/likes` - Likes an image
* `DELETE /api/images/:image_id/dislike` - Unlikes an image
* `PATCH /api/images/:image_id` - Updated the caption on an image
* `GET /api/images/feed` - Returns all images that posted by all who are followed by the logged in user

## Comment Routes
* `GET /api/comments` - Return 20 of all comments
* `GET /api/comments/:comment_id` - Get one comment by id
* `POST /api/comments` - Post a new comment
* `PATCH /api/comments/edit/:comment_id` - Edit a comment 
* `DELETE /api/comments/delete/:comment_id` - Delete a comment

## Search Routes
* `GET /api/search` - Returns all users