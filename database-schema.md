# Postgresql Database Schema

# `users_table` (Users)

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
| `workplace`           | `string`      | `indexed`,                         |
| `college`             | `string`      | `indexed`,                         |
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


# `friendships_table` (Joins-Table)
| **column name**   | **data type** | **details**                                                                |
| ----------------- | ------------- | -------------------------------------------------------------------------- |
| `id`              | `integer`       | `null: false`, `primary_key`                                             |
| `user_id`         | `integer`       | `null: false`, `indexed`, `unique [:user_id, :friend_id]`, `foreign_key` |
| `friend_id`       | `integer`       | `null: false`, `indexed`, `unique [:user_id, :friend_id]`, `foreign_key` |
| `created_at`      | `datetime`      | `null: false`                                                            |
| `updated_at`      | `datetime`      | `null: false`                                                            |

### Important note:
* `user_id` (foreign Key) references `User`
* `friend_id` (foreign Key) references `User`
* Should add two `friendships` for each `friendship`


# `posts_table` (Posts)

| **column name**   | **data type** | **details**                      |
| ----------------- | ------------- | ----------------------------     |
| `id`              | `integer`     | `null: false`, `primary_key`     |
| `body`            | `string`      | `null: false`                    |
| `user_id`         | `integer`     | `foreign_key`                    |
| `author_id`       | `integer`     | `null: false`, `foreign_key`     |
| `created_at`      | `datetime`    | `null: false`                    |
| `updated_at`      | `datetime`    | `null: false`                    |

### Required fields for Post creation:
* `body`, `author_id`
### Optional fields for Post creation:
* `user_id`, `tag_id`
### Column name description:
* `author_id` = The User that created this Post
* `user_id`(optional) = The User page where the post belongs to, or posts index page by default.


# `tags_table` (Tags)

| **column name**   | **data type** | **details**                      |
| ----------------- | ------------- | ----------------------------     |
| `id`              | `integer`     | `null: false`, `primary_key`     |
| `post_id`         | `integer`     | `null: false`                    |
| `user_id`         | `integer`     | `null: false`                    |
| `created_at`      | `datetime`    | `null: false`                    |
| `updated_at`      | `datetime`    | `null: false`                    |


# `messages_table` (Messages)

| **column name**   | **data type** | **details**                      |
| ----------------- | ------------- | ----------------------------     |
| `id`              | `integer`     | `null: false`, `primary_key`     |
| `body`            | `string`      | `null: false`                    |
| `receiver_id`     | `integer`     | `null: false`, `foreign_key`     |
| `author_id`       | `integer`     | `null: false`, `foreign_key`     |
| `created_at`      | `datetime`    | `null: false`                    |
| `updated_at`      | `datetime`    | `null: false`                    |

### Required fields for Message creation:
* `body`, `user_id`, `author_id`
### Column name description:
* `receiver_id` = The User receiving the message
* `author_id` = The User sending the message