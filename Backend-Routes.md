# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `pics`
+ `GET /api/pics` - returns pics index page
+ `GET /api/pics/:id` - returns individual pic
+ `POST /api/pics` - creates a new instagram post
+ `PATCH /api/pics/:id` - edit an instagram post
+ `DELETE /api/pics/:id` - remove an instagram post

### `comments`
+ `GET /api/comments` - returns a comments index page (for a particular pic)
+ `DELETE /api/comments/:id` - removes a particular comment
+ `PATCH /api/comments/:id` -edit a comment 

### `follows`
+ `POST /api/follows` - follows another user
+ `DELETE /api/follows/:id` -unfollows a followed user

### `likes`
+ `POST /api/likes` - like a pic
+ `DELETE /api/likes/:id` - unlike a pic