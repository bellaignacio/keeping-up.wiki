https://dbdiagram.io/d/64b8740602bd1c4a5e5f0514

## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, unique |
| username    | string    | not null, unique                |
| name        | string    |                  |
| bio         | string    |                  |
| image_url         | string    |                  |
| is_public | boolean | not null, default=false |
| hashed_password | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `followings`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| user_id        | integer   | not null, foreign key |
| following_id | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `following_id` references `users` table

## `lists`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description        | string    | not null              |
| image_url        | string    |               |
| order        | string    | not null              |
| text_decoration        | string    | not null              |
| theme_color | string | not null |
| user_id      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table

## `list_items`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| list_id      | integer   | not null, foreign key |
| is_complete | boolean | not null, default=false |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `list_id` references `lists` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| comment       | string    | not null              |
| user_id        | integer   | not null, foreign key |
| list_id | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id        | integer   | not null, foreign key |
| list_id   | integer   | not null, foreign key           |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table

## `favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id        | integer   | not null, foreign key |
| list_id   | integer   | not null, foreign key           |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table
