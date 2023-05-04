## `neighborhoods`

| column name  | data type | details               |
|--------------|-----------|-----------------------|
| `id`         | bigint    | not null, primary key |
| `name`       | text      | not null, unique      |
| `created_at` | datetime  | not null              |

* `validates :name, presence: true`

* `has_many :users`
* `has_many :posts`

--------------

## `users`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `email`           | string    | not null, indexed, unique      |
| `first_name`      | string    | not null                       |
| `last_name`       | string    | not null                       |
| `bio`             | text      |                                |
| `password_digest` | string    | not null                       |
| `session_token`   | string    | not null, indexed, unique      |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `create_at`       | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |
| `last_login`      | datetime  |                                |

* `validates :session_token, presence: true, uniqueness: true`
* `validates :password, length: { in: 6..255 }, allow_nil: true`
* `validates :first_name, presence: true`
* `validates :last_name, presence: true`
* `validates :email,
        presence: true,
        uniqueness: true,
        length: { in: 3..255 },
        format: { with: URI::MailTo::EMAIL_REGEXP, message:  "can't be an email" }`

* `belongs_to :neighborhood`
* `has_many :posts`
* `has_many :comments`
* `has_many :likes`
* `has_many :liked_posts` - Polymorphic
* `has_many :liked_comments`
* `has_one_attached :photo`

--------------

## `posts`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `body`            | text      | not null                       |
| `author_id`       | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `latitude`        | float     |                                |
| `longitude`       | float     |                                |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:author_id, :neighborhood_id]`
* `has_many :comments`
* `has_many :likes`
* `belongs_to author`
* `belongs_to :neighborhood`

--------------

## `likes` Will be polymorphic for nested likes in comments of comments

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
* index on `[:post_id, :user_id, :neighborhood_id]`
* `has_many :likes`
* `has_one :post`
* `belongs_to user`
* `belongs_to post`
* `belongs_to :neighborhood`

--------------

## `comments`

| column name          | data type | details                        |
|----------------------|-----------|--------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `author_id`          | bigint    | not null, indexed, foreign key |
| `post_id`            | bigint    | not null, indexed, foreign key |
| `parrent_comment_id` | bigint    | indexed                        |
| `content`            | text      | not null                       |
| `latitude`           | float     |                                |
| `longitude`          | float     |                                |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

* `author_id` references `users`
* `post_id` references `posts`
* `neighborhood_id` references `neighborhood`
* index on `[:post_id, :user_id, :neighborhood_id]`
* `has_many :replies`
* `has_many :likes`
* `belongs_to user`
* `belongs_to post`
* `belongs_to :neighborhood`

--------------

## `groups`

| column name       | data type | details                        |
|-------------------|-----------|--------------------------------|
| `id`              | bigint    | not null, primary key          |
| `creator_id`      | bigint    | not null, indexed, foreign key |
| `neighborhood_id` | bigint    | not null, indexed, foreign key |
| `location`        | string    | not null                       |
| `private`         | boolean   | not null                       |
| `public`          | boolean   | not null                       |
| `title`           | string    | not null                       |
| `description`     | text      | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `creator_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:creator_id, :neighborhood_id]`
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
* index on `[:creator_id, :neighborhood_id]`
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
| `free`            | boolean   | not null                       |
| `category`        | string    | not null                       |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `author_id` references `users`
* `neighborhood_id` references `neighborhood`
* index on `[:author_id, :neighborhood_id]`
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
* index on `[:sender_id, :recipient_id]`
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
* index on `[:creator_id]`
* `belongs_to creator`
