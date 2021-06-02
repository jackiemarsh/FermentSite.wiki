# `users`

| col name        | data type | other                     | 
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

-   index on `username, unique: true`
-   index on `email, unique: true`
-   index on `session_token, unique: true`

# `events`
|      col name        |   data type        |   other |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `author_id`   | integer   | not null, indexed, unique, foreign key |
| `title`       | string    | not null|
| `description` | string    | not null                  |
| `location`    | string    | not null                  |
| `start_date`  | datetime  | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

-   `author_id` references `users`, `foreign_key`
-   index on `author_id, unique: true`

# `event_rsvps`
| col name | data type | other                 |
|----------|-----------|-----------------------|
| `id`       | integer   | not null, primary key |
| `event_id` | integer   | not null, indexed, unique              |
| `user_id`  | integer   | not null, indexed, unique              |

-   `user_id` references `users`
-   `event_id` references `events`
-   index on `[:user_id, :event_id], unique: true`
