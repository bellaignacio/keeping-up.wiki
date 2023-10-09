![KeepingUp Database Schema](https://github.com/bellaignacio/keeping-up/assets/82012357/f08625dd-914a-4b40-b728-405fe1aa4f5f)

[Database Schema Diagram](https://dbdiagram.io/d/KeepingUp-Database-Schema-64b8740602bd1c4a5e5f0514)

## `users`

| column name     | data type | details                 |
|-----------------|-----------|-------------------------|
| id              | integer   | not null, primary key   |
| email           | string    | not null, unique        |
| username        | string    | not null, unique        |
| name            | string    |                         |
| bio             | string    |                         |
| image_url       | string    |                         |
| is_public       | boolean   | not null                |
| hashed_password | string    | not null                |
| created_at      | datetime  | not null                |
| updated_at      | datetime  | not null                |

## `follows`

| column name  | data type | details                            |
|--------------|-----------|------------------------------------|
| user_id      | integer   | not null, primary key, foreign key |
| following_id | integer   | not null, primary key, foreign key |

* `user_id` references `users` table
* `following_id` references `users` table

## `lists`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| title       | string    | not null              |
| caption     | string    | not null              |
| order       | string    | not null              |
| user_id     | integer   | not null, foreign key |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `user_id` references `users` table

## `list_items`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| description | string    | not null              |
| list_id     | integer   | not null, foreign key |
| is_complete | boolean   | not null              |
| created_at  | datetime  | not null              |
| updated_at  | datetime  | not null              |

* `list_id` references `lists` table

## `list_styles`

| column name             | data type | details               |
|-------------------------|-----------|-----------------------|
| id                      | integer   | not null, primary key |
| list_id                 | integer   | not null, foreign key |
| image_url               | string    |                       |
| title_font              | string    |                       |
| title_size              | string    |                       | 
| title_style             | string    |                       |
| title_weight            | string    |                       |
| title_color             | string    |                       |
| title_align             | string    |                       |
| li_font                 | string    |                       |
| li_size                 | string    |                       |
| li_style                | string    |                       |
| li_weight               | string    |                       |
| li_color                | string    |                       |
| li_marker               | string    |                       |
| li_completed_style      | string    |                       |
| li_completed_weight     | string    |                       |
| li_completed_color      | string    |                       |
| li_completed_decoration | string    |                       |
| created_at              | datetime  | not null              |
| updated_at              | datetime  | not null              |

* `list_id` references `lists` table

## `comments`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| comment       | string    | not null              |
| user_id       | integer   | not null, foreign key |
| list_id       | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

* `user_id` references `users` table
* `list_id` references `lists` table

## `likes`

| column name   | data type | details                        |
|---------------|-----------|--------------------------------|
| id            | integer   | not null, primary key          |
| user_id       | integer   | not null, foreign key          |
| list_id       | integer   | not null, foreign key          |
| created_at    | datetime  | not null                       |
| updated_at    | datetime  | not null                       |

* `user_id` references `users` table
* `list_id` references `lists` table