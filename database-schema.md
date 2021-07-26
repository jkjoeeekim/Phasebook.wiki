# Postgresql Database Schema

# `users_table` (Users)
| **column name**       | **data type** | **details**                        |
| --------------------- | ------------- | ---------------------------------- |
| `id`                  | `integer`     | `null: false`, `primary_key`       |
| `first_name`          | `string`      | `null: false`, `indexed`           |
| `last_name`           | `string`      | `null: false`, `indexed`           |
| `email`               | `string`      | `null: false`, `indexed`, `unique` |
| `birthday`            | `date`        | `null: false`                      |
| `gender`              | `string`      | `null: false`                      |
| `password_digest`     | `string`      | `null: false`                      |
| `session_token`       | `string`      | `null: false`, `indexed`, `unique` |
| `workplace`           | `string`      |                                    |
| `college`             | `string`      |                                    |
| `high_school`         | `string`      |                                    |
| `current_city`        | `string`      |                                    |
| `city`                | `string`      |                                    |
| `hometown`            | `string`      |                                    |
| `relationship_status` | `string`      |                                    |
| `relationship_id`     | `integer`     |                                    |
| `religious_views`     | `string`      |                                    |
| `language`            | `string`      |                                    |
| `address`             | `string`      |                                    |
| `phone_number`        | `string`      |                                    |
| `created_at`          | `datetime`    |                                    |
| `updated_at`          | `datetime`    |                                    |

### Required fields for User creation:
* `first_name`, `last_name`, `email`, `birthday`, `gender`.
### Optional fields for User creation:
* `workplace`, `college`, `high_school`, `current_city`, `city`, `hometown`, `relationship_status`, `relationship_id`, `religious_views`, `language`, `address`, `phone_number`
### Associations:
* `has_many: friends`
* `has_many: posts`
* `has_many: pictures`
* `has_many: messages`

# `friendships_table` (Friendships Joins-Table)
| **column name**   | **data type** | **details**                                                                |
| ----------------- | ------------- | -------------------------------------------------------------------------- |
| `id`              | `integer`       | `null: false`, `primary_key`                                             |
| `user_id`         | `integer`       | `null: false`, `indexed`, `unique [:user_id, :friend_id]`, `foreign_key` |
| `friend_id`       | `integer`       | `null: false`, `indexed`, `unique [:user_id, :friend_id]`, `foreign_key` |
| `created_at`      | `datetime`      | `null: false`                                                            |
| `updated_at`      | `datetime`      | `null: false`                                                            |

### Required fields for Friendships creation:
* `user_id`, `friend_id`
### Column name description: 
* `user_id` = The User that requested a friendship
* `friend_id` = The User that accepted the friendship
### Associations:
* `belongs_to: user`
* `belongs_to: friend`
### Important note:
* `friendships_table` is self-referencing `users_table`
* Should add two `friendships` for each `friendship`

# `posts_table` (Posts)
| **column name**   | **data type** | **details**                           |
| ----------------- | ------------- | ------------------------------------- |
| `id`              | `integer`     | `null: false`, `primary_key`          |
| `body`            | `string`      | `null: false`                         |
| `post_id`         | `integer`     | `indexed`, `foreign_key`, `allow_nil` |
| `user_id`         | `integer`     | `indexed`, `foreign_key`, `allow_nil` |
| `picture_id`      | `integer`     | `indexed`, `foreign_key`, `allow_nil` |
| `author_id`       | `integer`     | `null: false`, `foreign_key`          |
| `created_at`      | `datetime`    | `null: false`                         |
| `updated_at`      | `datetime`    | `null: false`                         |

### Required fields for Post creation:
* `body`, `author_id`
### Optional fields for Post creation:
* `post_id`, `user_id`, `picture_id`
### Column name description:
* `author_id` = The User that created this Post
* `user_id`(optional) = The User page where the post belongs to, or posts index page by default
* `picture_id`(optional) = The Picture this post is pointing to
### Associations:
* `belongs_to: post`
* `has_many: comments`
* `belongs_to: user_page`
* `has_one: picture`
* `belongs_to: author`

# `comments_table` (Comments Joins-Table)
| **column name**   | **data type** | **details**                                                                 |
| ----------------- | ------------- | --------------------------------------------------------------------------- |
| `id`              | `integer`       | `null: false`, `primary_key`                                              |
| `post_id`         | `integer`       | `null: false`, `indexed`, `unique [:post_id, :comment_id]`, `foreign_key` |
| `comment_id`      | `integer`       | `null: false`, `indexed`, `unique [:post_id, :commend_id]`, `foreign_key` |
| `created_at`      | `datetime`      | `null: false`                                                             |
| `updated_at`      | `datetime`      | `null: false`                                                             |

### Required fields for Comments creation:
* `post_id`, `comment_id`
### Column name description: 
* `post_id` = The Post that contains this comment
* `comment_id` = The Post that is the comment
### Associations:
* `belongs_to: post`
* `belongs_to: comment`
### Important note:
* `comments_table` is self-referencing `posts_table`

# `likes_table` (Post/User Likes Joins-Table)
| **column name**   | **data type** | **details**                                                              |
| ----------------- | ------------- | ------------------------------------------------------------------------ |
| `id`              | `integer`       | `null: false`, `primary_key`                                           |
| `post_id`         | `integer`       | `null: false`, `indexed`, `unique [:post_id, :user_id]`, `foreign_key` |
| `user_id`         | `integer`       | `null: false`, `indexed`, `unique [:post_id, :user_id]`, `foreign_key` |
| `created_at`      | `datetime`      | `null: false`                                                          |
| `updated_at`      | `datetime`      | `null: false`                                                          |

### Required fields for Likes creation:
* `post_id`, `user_id`
### Column name description: 
* `post_id` = The Post that is being liked
* `user_id` = The User that liked the comment
### Associations:
* `belongs_to: post`
* `belongs_to: liker`

# `post_user_tags_table` (Post/User Tags Joins-Table)
| **column name**   | **data type** | **details**                  |
| ----------------- | ------------- | ---------------------------- |
| `id`              | `integer`     | `null: false`, `primary_key` |
| `post_id`         | `integer`     | `null: false`                |
| `tagged_user_id`  | `integer`     | `null: false`                |
| `created_at`      | `datetime`    | `null: false`                |
| `updated_at`      | `datetime`    | `null: false`                |

### Required fields for Post/User Tag creation:
* `post_id`, `tagged_user_id`
### Column name description: 
* `post_id` = The Post this tag is written on
* `tagged_user_id` = The User this tag is pointing to
### Associations: 
* `belongs_to: post`
* `belongs_to: tagged_user`

# `pictures_table` (Pictures)
| **column name**   | **data type** | **details**                      |
| ----------------- | ------------- | ----------------------------     |
| `id`              | `integer`     | `null: false`, `primary_key`     |
| `image_url`       | `string`      | `null: false`                    |
| `user_id`         | `integer`     | `null: false`, `foreign_key`     |
| `post_id`         | `integer`     | `null: false`, `foreign_key`     |
| `created_at`      | `datetime`    | `null: false`                    |
| `updated_at`      | `datetime`    | `null: false`                    |

### Required fields for Picture creation:
* `image_url`, `user_id`
### Column name description:
* `image_url` = A url link for an image
* `user_id` = The User this picture belongs to
* `post_id` = The Post this picture belongs to
### Associations:
* `belongs_to: user`
* `belongs_to: post`

# `picture_user_tags_table` (Picture/User Tags Joins-Table)
| **column name**   | **data type** | **details**                             |
| ----------------- | ------------- | --------------------------------------- |
| `id`              | `integer`     | `null: false`, `primary_key`            |
| `picture_id`      | `integer`     | `null: false`, `indexed`, `foreign_key` |
| `user_id`         | `integer`     | `null: false`, `indexed`, `foreign_key` |
| `created_at`      | `datetime`    | `null: false`                           |
| `updated_at`      | `datetime`    | `null: false`                           |

### Required fields for Picture/User Tag creation:
* `picture_id`, `user_id`
### Column name description:
* `picture_id` = The Picture this tag is located on
* `user_id` = The User this tag is pointing to
### Associations:
* `belongs_to: picture`
* `belongs_to: user`

# `messages_table` (Messages)
| **column name**   | **data type** | **details**                  |
| ----------------- | ------------- | ---------------------------- |
| `id`              | `integer`     | `null: false`, `primary_key` |
| `body`            | `string`      | `null: false`                |
| `receiver_id`     | `integer`     | `null: false`, `foreign_key` |
| `author_id`       | `integer`     | `null: false`, `foreign_key` |
| `created_at`      | `datetime`    | `null: false`                |
| `updated_at`      | `datetime`    | `null: false`                |

### Required fields for Message creation:
* `body`, `user_id`, `author_id`
### Column name description:
* `receiver_id` = The User receiving the message
* `author_id` = The User sending the message
### Associations:
* `belongs_to: receiver`
* `belongs_to: author`