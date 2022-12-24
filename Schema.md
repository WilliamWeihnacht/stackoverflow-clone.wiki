# `users`

| Column Name     | Data Type | Details                   |
|-----------------|-----------|---------------------------|
| `id`            | bigint    | not null, primary key     |
| `username`      | string    | not null, indexed, unique |
|`password_digest`| string    | not null                  |
| `session_token` | string    | not null, indexed, unique |
| `email`         | string    | not null, unique          |

* `has_many questions`
* `has_many answers`

# `questions`

| Column Name | Data Type | Details                   |
|-------------|-----------|---------------------------|
| `id`        | bigint    | not null, primary key     |
| `user_id`   | bigint    | not null, foreign key     |
| `title`     | string    | not null, unique, indexed |
| `body`      | string    | not null                  |

* `has_many answers`
* `has_many question_votes`
* `belongs_to user` foreign key: `user_id`

# `answers`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `body`      | string    | not null              |
|`question_id`| bigint    | not null, foreign key |

* `has_many answer_votes`
* `belongs_to question` foreign key: `question_id`
* `belongs_to author` foreign key: `user_id`

# `question_votes`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
|`question_id`| bigint    | not null, foreign key |
| `upvote`    | boolean   | not null              |

* `belongs_to user` foreign key: `user_id`
* `belongs_to question` foreign key: `question_id`

# `answer_votes`

| Column Name | Data Type | Details               |
|-------------|-----------|-----------------------|
| `id`        | bigint    | not null, primary key |
| `user_id`   | bigint    | not null, foreign key |
| `answer_id` | bigint    | not null, foreign key |
| `upvote`    | boolean   | not null              |

* `belongs_to user` foreign key: `user_id`
* `belongs_to answer` foreign key: `answer_id`
