# User-facing Routes

## `/`
### Login page
This page displays a login form. Logged in users will be redirected to the photo feed.
* `GET /`

## `/sign-up`
### Signup page
This page displays a sign up form. Logged in users will be redirected to the photo feed.
* `GET /sign-up`

## `/home`
### Home Page
This page displays the photo feed composed of photos that the logged in user follows. Unauthenticated users are redirected to the login page. 
* `GET /home`

## `/users/:user_id`
### User Profile
This page displays a user's profile, their description, the amount of their photos, followers, and following, and all the photos they posted, along with the amount of likes and comments for each photos. 
* `GET /users/:username`

## `/images/:image_id`
### Image Page
This page displays the photo, its caption, amount of likes, and comments for this photo.
* `GET /images/:image_id`

## `/add_image`
### Add Image Page
This page displays a form that allows the user to upload an image and add a caption to it if they are logged in.
* `GET /add_image`