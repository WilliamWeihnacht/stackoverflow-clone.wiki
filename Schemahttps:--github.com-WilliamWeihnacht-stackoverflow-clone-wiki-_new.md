# `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | bigint    | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |

* `has_many posts`
* `has_many comments`

# `posts`

| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| `id`        | bigint    | not null, primary key     |
| `user_id`   | bigint    | not null, foreign key     |
| `title`     | string    | not null, unique, indexed |
| `body`      | string    | not null                  |

* `has_many comments`
* `has_many post_votes`
* `belongs_to user` foreign key: `user_id`

# `comments`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `body`      | string    | not null              |
| `parent_id` | bigint    | foregin key           |
| `post_id`   | bigint    | not null, foreign key |

* `has_many comment_votes`
* `belongs_to post` foreign key: `post_id`
* `belongs_to parent_comment` foreign key: `parent_id`
* `belongs_to author` foreign key: `user_id`

# `post_votes`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `post_id`   | bigint    | not null, foreign key |
| `upvote`    | boolean   | not null              |

* `belongs_to user` foreign key: `user_id`
* `belongs_to post` foreign key: `post_id`

# `comment_votes`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `comment_id`| bigint    | not null, foreign key |
| `upvote`    | boolean   | not null              |

* `belongs_to user` foreign key: `user_id`
* `belongs_to comment` foreign key: `comment_id`
