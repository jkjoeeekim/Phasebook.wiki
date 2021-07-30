# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/user/:id` - returns the profile of selected user id
* `GET /api/users` - sends a `GET` request for all users, filtered by `data`/`params`
* `POST /api/users` - sends a `POST` request to sign up user

### `friendships`
* `GET /api/user/:id/friendships` - returns all users that are friends with selected user

### `session`
* `POST /api/session` - sends a `POST` request to log in user
* `DELETE /api/session` - sends a `DELETE` request to log out user

### `posts`
* `GET /api/posts` - sends a `GET` request for all posts, filtered by `data`/`params`
* `GET /api/posts/:id` - sends a `GET` request for post with corresponding `post_id`
* `GET /api/user/:id/posts` - sends a `GET` request to get all posts with corresponding `user_id`
* `GET /api/user/:id/posts/:id` - sends a `GET` request for post with matching id
* `POST /api/posts` - sends a `POST` request for a new post on `posts#index`.
* `POST /api/user/:id/posts` - sends a `POST` request for a new post on the profile of corresponding `user_id`

### `comments`
* `GET /api/posts/:id/comments` - returns all comments nested under a post

### `pictures`
* `GET /api/user/:id/pictures` - sends a `GET` request for all pictures with corresponding `user_id`
* `GET /api/posts/:id/pictures` - sends a `GET` request for all pictures with corresponding `post_id`