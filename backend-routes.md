# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/user/:id` - returns the profile of selected user id
* `GET /api/users` - sends a 'GET` request for all users, filtered by `data`/`params`
* `POST /api/users` - sends a `POST` request to sign up user

### `session`
* `POST /api/session` - sends a post request to log in user
* `DELETE /api/session` - sends a delete request to log out user

### `posts`
* `GET /api/posts` - sends a `GET` request for all posts, filtered by `data`/`params`
* `GET /api/user/id/posts` - sends a `GET` request to get all posts on `:user_id`'s profile
* `POST /api/posts` - sends a `POST` request for a new post on `posts#index`.
* `POST /api/user/id/posts` - sends a `POST` request for a new post on `:user_id`'s profile

### `comments`

### `pictures`