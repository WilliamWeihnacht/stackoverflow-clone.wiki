# `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | bigint    | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |

# `posts`

| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| `id`        | bigint    | not null, primary key     |
| `user_id`   | bigint    | not null, foreign key     |
| `title`     | string    | not null, unique, indexed |
| `body`      | string    | not null                  |

# `comments`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `body`      | string    | not null              |
| `parent_id` | bigint    | foregin key           |
| `post_id`   | bigint    | not null, foreign key |

# `post_votes`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `post_id`   | bigint    | not null, foreign key |
| `upvote`    | boolean   | not null              |

# `comment_votes`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `comment_id`| bigint    | not null, foreign key |
| `upvote`    | boolean   | not null              |

