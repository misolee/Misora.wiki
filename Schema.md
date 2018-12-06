# Database Schema

# User

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `birth_date`      | string    | not null                  |
| `password_digest` | string    | not null                  |
| `session-token `  | string    | not null, indexed         |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* Index on `email`, unique: true
* Index on `session_token`, unique: true

# Product

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `brand`       | string    | not null, indexed     |
| `color`       | array     | not null              |
| `size`        | string    | not null              |
| `price`       | integer   | not null, indexed     |
| `type`        | string    | not null, indexed     |
| `what_it_is`     | text      | not null              |
| `what_it_does`     | text      | not null              |
| `what_else_you_need_to_know`     | text      | not null              |
| `how_to_use`  | text      | not null              |
| `ingredients` | text      | not null              |
| `image_url`   | string    | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* Index on `name`
* Index on `brand`
* Index on `price`
* Index on `type`

# Basket

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `quantity`    | integer   | not null, indexed              |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* Index on [`user_id`, `product_id`], unique: true
* `user_id` references User
* `product_id` references Product

# Review

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `body`        | text      | not null                       |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* Index on [`user_id`, `product_id`], unique: true
* `user_id` references User
* `product_id` references Product