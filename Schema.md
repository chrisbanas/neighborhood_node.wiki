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

* index on `username, unique: true`
* index on `email, unique: true`
* index on `session_token, unique: true`
* `has_one :neighborhood`
* `has_many :posts`
* `has_many :comments`
* `has_many :likes`
* `has_many :groups`
* `has_many :events`
* `has_many :classifieds`
* `has_many :private_chats`
* `has_many :polls`

--------------

## `posts`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `author_id`       | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:author_id, :neighborhood_id], unique: true`
* `has_many :comments`
* `has_many :likes`
* `belongs_to author`
* `belongs_to :neighborhood`

--------------

## `likes`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `post_id`         | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id` references `users`
* `post_id` references `posts`
* `neighborhood_id` references `neighborhood`
* index on `[:post_id, :user_id, :neighborhood_id], unique: true`
* `has_many :likes`
* `has_one :post`
* `belongs_to user`
* `belongs_to post`
* `belongs_to :neighborhood`

--------------

## `comments`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `post_id`         | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `content`         | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id` references `users`
* `post_id` references `posts`
* `neighborhood_id` references `neighborhood`
* index on `[:post_id, :user_id, :neighborhood_id], unique: true`
* `belongs_to user`
* `belongs_to post`
* `belongs_to :neighborhood`

--------------

## `neighborhoods`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `name`       | text      | not null              |
| `zip_code`   | string    | not null              |
| `created_at` | datetime  | not null, default now |

* `has_many :posts`
* `has_many :comments`
* `has_many :likes`
* `has_many :groups`
* `has_many :events`
* `has_many :classifieds`

--------------

## `groups`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `creator_id`      | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `location`        | string    | not null                       |
| `private`         | booleen   | not null                       |
| `public`          | booleen   | not null                       |
| `title`           | string    | not null                       |
| `description`     | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `creator_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:creator_id, :neighborhood_id], unique: true`
* `belongs_to creator`
* `belongs_to :neighborhood`

--------------

## `events`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `creator_id`       | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `title`           | string    | not null                       |
| `description`     | text      | not null                       |
| `location`        | string    | not null                       |
| `start_time`      | datetime  | not null                       |
| `end_time`        | datetime  | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `creator_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:creator_id, :neighborhood_id], unique: true`
* `belongs_to creator`
* `belongs_to :neighborhood`

--------------

## `classifieds`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `author_id`       | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `title`           | string    | not null                       |
| `description`     | text      | not null                       |
| `location`        | string    | not null                       |
| `price`           | int       | not null                       |
| `free`            | booleen   | not null                       |
| `category`        | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:author_id, :neighborhood_id], unique: true`
* `belongs_to author`
* `belongs_to :neighborhood`

--------------

## `private_chats`

| column name    | data type | details                        |
|----------------|-----------|--------------------------------|
| `id`           | bigint    | not null, primary key          |
| `sender_id`    | bigint    | not null, indexed, foreign key |
| `recipient_id` | bigint    | not null, indexed, foreign key |
| `message`      | text      | not null                       |
| `sent_at`      | datetime  | not null                       |
| `read_at`      | datetime  | not null                       |
| `created_at`   | datetime  | not null                       |
| `updated_at`   | datetime  | not null                       |

* `sender_id` references `users`
* `recipient_id` references `users`
* index on `[:sender_id, :recipient_id], unique: true`
* `belongs_to sender_id`
* `belongs_to recipient_id`


--------------

## `polls`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| `id`          | bigint    | not null, primary key          |
| `creator_id`  | bigint    | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `description` | text      | not null                       |
| `options`     | JSON      | not null                       |
| `start_at`    | datetime  | not null                       |
| `end_at`      | datetime  | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* `creator_id` references `users`
* index on `[:creator_id], unique: true`
* `belongs_to creator`
