# Postgres Database Schema

## `users`
| column name       | data type | details                   |
|:------------------|:---------:|:--------------------------|
| `id`              | bigint    | not null, primary key     |
| `first_name`      | string    | not null, indexed, unique |
| `last_name`       | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |         
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

+ index on `first_name, unique: true`
+ index on `last_name, unique: true`
+ index on `email, unique: true`
+ index on `session_token, unique: true`
+ `has_many stories`
+ `has_many applauds`
+ `has_many responses`
  
## `stories`
| column name          | data type | details                        |
|:---------------------|:---------:|:-------------------------------|
| `id`                 | bigint    | not null, primary key          |
| `title`              | string    | not null                       |
| `body`               | string    | not null                       |
| `author_id`          | integer   | not null, indexed, foreign key |
| `created_at`         | datetime  | not null                       |
| `updated_at`         | datetime  | not null                       |

+ `author_id` references `users`
+  index on `author_id`
+ `belongs_to author`
  
## `applauds`
| column name       | data type | details                        |
|:------------------|:---------:|:-------------------------------|
| `id`              | bigint    | not null, primary key          |
| `user_id`         | bigint    | not null, indexed, foreign key |
| `story_id`        | integer   | not null, indexed, foreign key |             
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

+ `user_id` references `users`  
+  story_id` references `stories`
+  index on `[:story_id, :user_id], unique: true`
+ `belongs_to story`
+ `belongs_to user`

## `responses`
| column name | data type | details                         |
|:------------|:---------:|:--------------------------------|
| id          | bigint    | not null, primary key           |
| user_id     | bigint    | not null, indexed, foreign key  |
| story_id    | integer   | not null, indexed, foreign key  |
| body        | string    | not null                        |
| created_at  | datetime  | not null                        |
| updated_at  | datetime  | not null                        |

+ `user_id` references `users`  
+ `story_id` references `stories`
+ index on `[:story_id, :user_id], unique: true`
+ `belongs_to story`
+ `belongs_to user`