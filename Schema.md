# `users`

| col name        | data type | other                     | 
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null                  |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

# `events`
|      col name        |   data type        |   other |
|-------------|-----------|---------------------------|
| `id`          | integer   | not null, primary key     |
| `author_id`   | integer   | not null, indexed, unique |
| `title`       | string    | not null, indexed, unique |
| `description` | string    | not null                  |
| `location`    | string    | not null                  |
| `start_date`  | datetime  | not null                  |
| `created_at`  | datetime  | not null                  |
| `updated_at`  | datetime  | not null                  |

# `event_rsvps`
| col name | data type | other                 |
|----------|-----------|-----------------------|
| `id`       | integer   | not null, primary key |
| `event_id` | integer   | not null              |
| `user_id`  | integer   | not null              |

