# Database Schema

# `User`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`              | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `first_name`      | string    | not null                  |
| `last_name`       | string    | not null                  |
| `skin_tone`       | string    |                           |
| `skin_type`       | string    |                           |
| `hair_color`      | string    |                           |
| `hair_type`       | string    |                           |
| `eye_color`       | string    |                           |
| `color_iq`        | integer   |                           |
| `birthday`        | date      | not null                  |
| `password_digest` | string    | not null                  |
| `session_token `  | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* Index on `email`, unique: true
* Index on `session_token`, unique: true

# `Product`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed, unique    |
| `color`       | array    | not null    |
| `size`        | string   | not null   |
| `price`       | float   | not null, indexed     |
| `type`        | string    | not null, indexed     |
| `brand_id`    | integer   | not null, indexed     |
| `what_it_is`  | text      | not null              |
| `what_it_does`  | text      | not null              |
| `what_else_you_need_to_know`  | text      | not null              |
| `how_to_use`  | array      | not null              |
| `ingredients` | text      | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* Index on `name`
* Index on `brand`
* Index on `size`
* Index on `price`
* Index on `type`
* Index on `brand_id`
* `brand_id` references Brand

# `Basket`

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

# `Review`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id`     | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `title`       | string    | not null                       |
| `body`        | text      | not null                       |
| `rating`      | integer   | not null                       |
| `recommend`   | boolean   | not null                       |
| `helpful`     | boolean   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* Index on [`user_id`, `product_id`], unique: true
* `user_id` references User
* `product_id` references Product

# `Brand`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key, unique          |
| `name`        | string    | not null, indexed              |

* Index on name

