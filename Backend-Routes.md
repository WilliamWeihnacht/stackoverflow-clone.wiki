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
* `GET /api/posts/:id` - returns a specific post
* `POST /api/posts` - creates a post
* `PATCH /api/posts/:id` - edit a post
* `DELETE /api/posts/:id` - remove a post
* `GET /api/posts/:id/comments` - get the comments for a post
* `POST /api/posts/:id/comments` - Create a new comment
* `DELETE /api/posts/:id/comments` -  remove a comment
* `PATCH /api/posts/:id/comments` -  edit a comment

`comments`
* have these routes nested under posts

`votes`
* maybe these should also be nested, not sure
* `POST /api/votes` - create a new vote
* `PATCH /api/votes` - edit a vote

