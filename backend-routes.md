# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - get one user's information
+ `POST /api/users/:user_id/follows` - follow a user
+ `DELETE /api/users/:user_id/follows` - unfollow a user

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `pictures`
+ `GET /api/pictures` - returns popular pictures (filtered by `data`/`params`)
+ `GET /api/pictures/:id` - returns picture
+ `GET /api/:userId/pictures` - returns all pictures for a user
+ `POST /api/pictures` - creates a picture
+ `PATCH /api/pictures/:id` - edit a picture
+ `DELETE /api/pictures/:id` - remove a picture

### `likes`
+ `POST /api/pictures/:picture_id/likes` - like a picture
+ `DELETE /api/pictures/:picture_id/likes` - unlike a picture
+ `POST /api/comments/:comment_id/likes` - like a comment
+ `DELETE /api/comments/:comment_id/likes` - unlike a comment

### `comments`
+ `POST /api/pictures/:picture_id/comments` - comment on a picture
+ `DELETE /api/comments/:commentId` - remove comment from a picture
+ `GET /api/pictures/:picture_id/comments` - get all comments for a picture



Note: likes and comments does not include a `GET` route because we will have these routes render the `api/pictures/show.json.jbuilder` view. See [Sample State](sample-state).