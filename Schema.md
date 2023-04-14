## `users`

| column name       | data type | details                   |
|-------------------|-----------|---------------------------|
| `id`              | bigint    | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `age`             | int       | not null                  |
| `zip_code`        | string    | not null                  |
| `bio`             | text      | not null                  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `create_at`       | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |
| `last_login`      | datetime  | not null                  |



