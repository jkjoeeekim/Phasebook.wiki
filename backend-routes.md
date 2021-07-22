# Backend Routes

### HTML
* `GET /` `StaticPagesController#root`

### API Endpoints
`users`
* `GET /api/user/:id` - returns the profile of selected user id
* `POST /api/users` - sends a post request to sign up user

`session`
* `POST /api/session` - sends a post request to log in user
* `DELETE /api/session` - sends a delete request to log out user