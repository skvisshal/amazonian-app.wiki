Schema Goes Here

# `users`

| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| `id`             | integer   | not null, primary key     |
| `email`           | string    | not null, indexed, unique |
| `name`           | string    | not null  |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `email`, unique: true
* index on `session_token`, unique: true

# `products`

| column name | data type | details               |
|-------------|-----------|-----------------------|
| `id`          | integer   | not null, primary key |
| `name`        | string    | not null, indexed     |
| `description` | text      | not null, limit: 255  |
| `price`       | float     | not null              |
| `created_at`  | datetime  | not null              |
| `updated_at`  | datetime  | not null              |

* index on `name`
* Products have many `reviews`
* limit `description` to 255 characters

# `reviews`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `user_id` | integer   | not null, indexed, foreign key |
| `product_id`  | integer   | not null, indexed, foreign key |
| `headline`    | string    | not null                       |
| `body`        | text      |                                |
| `rating`      | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |
* index on `user_id`
* index on `product_id`
* Reviews belong to a `user`
* Reviews belong to a `product`
* `user_id` references `users` table
* `product_id` references `products` table

# `cart_items`

| column name | data type | details                        |
|-------------|-----------|--------------------------------|
| `id`          | integer   | not null, primary key          |
| `product_id`  | integer   | not null, indexed, foreign key |
| `user_id`     | integer   | not null, indexed, foreign key |
| `quantity`    | integer   | not null                       |
| `created_at`  | datetime  | not null                       |
| `updated_at`  | datetime  | not null                       |

* index on `product_id`
* index on `user_id`
* `product_id` references `products` table
* `user_id` references `users` table