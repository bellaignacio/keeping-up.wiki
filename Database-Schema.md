## `users`

| column name | data type | details                   |
|-------------|-----------|---------------------------|
| id          | integer   | not null, primary key     |
| email       | string    | not null, indexed, unique |
| username    | string    | not null                  |
| name        | string    | not null                  |
| bio         | string    | not null                  |
| is_public | boolean | not null |
| hashed_password | string    | not null                  |
| created_at  | datetime  | not null                  |
| updated_at  | datetime  | not null                  |

## `lists`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description        | string    | not null              |
| image_url        | string    | not null              |
| order        | string    | not null              |
| user_id      | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table

## `list_items`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |
| description        | string    | not null              |
| list_id      | integer   | not null, foreign key |
| is_complete | boolean | not null |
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
| user_id        | integer   | not null, indexed, foreign key |
| list_id   | integer   | not null, foreign key           |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table

## `favorites`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id        | integer   | not null, indexed, foreign key |
| list_id   | integer   | not null, foreign key           |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table
