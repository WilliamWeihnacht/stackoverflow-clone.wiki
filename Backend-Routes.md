### HTML

* `GET /` - `StaticPagesController#root`

### API Endpoints

`users`
* `GET /api/users/:id` - Get a specific user's info for their profile page
* `POST /api/users` - Sign Up

`session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

`posts`
* `GET /api/posts` - lists posts
* `GET /api/posts/:id` - returns a specific post and its answers
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post

`comments`
* `POST /api/comments` - Create a new answer
* `DELETE /api/comments` -  remove a answer
* `PATCH /api/comments` -  edit a answer

`votes`
* maybe these should also be nested, not sure
* `POST /api/votes` - create a new vote
* `PATCH /api/votes` - edit a vote
* `DELETE /api/votes` - delete a vote

