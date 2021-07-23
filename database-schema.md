# Postgresql Database Schema

## `users`

| **column name**       | **data type** | **details**                        |
| --------------------- | ------------- | ---------------------------------- |
| `id`                  | `integer`     | `null: false`, `primary_key`       |
| `first_name`          | `string`      | `null: false`, `indexed`           |
| `last_name`           | `string`      | `null: false`, `indexed`           |
| `email`               | `string`      | `null: false`, `indexed`, `unique` |
| `birthday`            | `string`      | `null: false`                      |
| `gender`              | `string`      | `null: false`                      |
| `password_digest`     | `string`      | `null: false`                      |
| `session_token`       | `string`      | `null: false`, `indexed`, `unique` |
| `workplace`           | `string`      | `indexed`, `unique [scope: :id]`   |
| `college`             | `string`      | `indexed`, `unique [scope: :id]`   |
| `high_school`         | `string`      | `indexed`, `unique [scope: :id]`   |
| `current_city`        | `string`      | `indexed`, `unique [scope: :id]`   |
| `city`                | `string`      | `indexed`, `unique [scope: :id]`   |
| `hometown`            | `string`      | `indexed`, `unique [scope: :id]`   |
| `relationship_status` | `string`      | `indexed`, `unique [scope: :id]`   |
| `relationship_id`     | `integer`     | `indexed`, `unique [scope: :id]`   |
| `religious_views`     | `string`      | `indexed`, `unique [scope: :id]`   |
| `language`            | `string`      | `indexed`, `unique [scope: :id]`   |
| `address`             | `string`      | `indexed`, `unique [scope: :id]`   |
| `phone_number`        | `string`      | `indexed`, `unique [scope: :id]`   |
| `created_at`          | `datetime`    | `null: false`                      |
| `updated_at`          | `datetime`    | `null: false`                      |

### Required fields for User creation:
* `first_name`, `last_name`, `email`, `birthday`, `gender`.
### Optional fields for User creation:
* `workplace`, `college`, `high_school`, `current_city`, `city`, `hometown`, `relationship_status`, `relationship_id`, `religious_views`, `language`, `address`, `phone_number`

## `friendships` (joins-table)
| **column name**   | **data type** | **details**                                      |
| ----------------- | ------------- | ------------------------------------------------ |
| `id`              | `integer`       | `null: false`, `primary_key`                   |
| `user_id`         | `integer`       | `null: false`, `unique [:user_id, :friend_id]` |
| `friend_id`       | `integer`       | `null: false`, `unique [:user_id, :friend_id]` |
| `created_at`      | `datetime`      | `null: false`                                  |
| `updated_at`      | `datetime`      | `null: false`                                  |

### Important note:
* Should add two `friendships` for each `friendship`.

## `posts`

| **column name**   | **data type** | **details**               |
| ----------------- | ------------- | ------------------------- |
| `id`              | `integer`     | not null, primary key     |
| `body`            | `string`      | not null                  |
| `user_id`         | `integer`     | not null, foreign key     |
| `author_id`       | `integer`     | not null                  |
| `session_token`   | `string`      | not null, indexed, unique |
| `created_at`      | `datetime`    | not null                  |
| `updated_at`      | `datetime`    | not null                  |