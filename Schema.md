## **`users`**

| **Column Name** | **Data Type** |                     **Details**                     |
|-----------------|---------------|-----------------------------------------------------|
| `id`              | bigint        | not null, primary key                               |
| `name`            | string        | not null, indexed                                   |
| `email`           | string        | unique, indexed, not null (if phone number is null) |
| `phone number`    | string        | unique, indexed, not null (if email is null)        |
| `session_token`   | string        | not null, indexed, unique                           |
| `password_digest` | string        | not null                                            |
| `created_at`      | datetime      | not null                                            |
| `updated_at`      | datetime      | not null                                            |

* index on one of `email` or `phone number, unique: true`
* index on session_token, unique: true
* `has_many :posts`
* `has_many :comments`
* `has_many :reacted_posts`
* `has_many :reacted_comments`
* `has_many :friends`

## **`posts`**


| **Column Name** | **Data Type** |                  **Details**                 |
|-----------------|---------------|----------------------------------------------|
| id              | bigint        | not null, primary key                        |
| body            | string        | not null                                     |
| author_id       | integer       | not null, indexed                            |
| created_at      | datetime      | not null                                     |
| updated_at      | datetime      | not null                                     |

* `author_id` references `users`
* index on `author_id`
* `belongs_to :author`
* `has_many :reactions`
* `has_many :comments`

## **`comments`**

|  **Column Name**  | **Data Type** |      **Details**      |
|-------------------|---------------|-----------------------|
| id                | bigint        | not null, primary key |
| commenter_id      | integer       | not null, indexed     |
| body              | string        | not null              |
| post_id           | integer       | not null, indexed     |
| parent_comment_id | integer       |                       |
| created_at        | datetime      | not null              |
| updated_at        | datetime      | not null              |

* `post_id` references posts, `belongs_to :post`
* `commenter_id` references users, `belongs_to :commenter`
* if comment A is in response to comment B and not the post, `parent_comment_id` refers to comment B, `belongs_to :parent_comment`
* index on `commenter_id`
* index on `post_id`
* `has_many :reactions`

## `reactions`**

| **Column Name** | **Data Type** |      **Details**      |
|-----------------|---------------|-----------------------|
| id              | bigint        | not null, primary key |
| reaction_type   | string        | not null              |
| reactor_id      | integer       | not null, indexed     |
| reacted_id      | integer       | not null, indexed     |
| reacted_type    | string        | not null              |
| created_at      | datetime      | not null              |
| updated_at      | datetime      | not null              |

* `reaction_type` is a thumbs up, a thumbs down, a heart, a sad emoji, etc.
* `reactor_id` references users, `belongs_to :reactor`
* `reacted_id` references posts or comments, with a uniqueness constraint on the combination of `reacted_type` and `reacted_id`, because a user can react to a post with `id = 1` and a comment with `id = 1` but cannot react to the same post more than once
* `reacted_type` indicated whether the content being reacted to is a post or a comment

## **`friends`**

| **Column Name** | **Data Type** |      **Details**      |
|-----------------|---------------|-----------------------|
| id              | bigint        | not null, primary key |
| user_id         | integer       | not null              |
| friend_id       | integer       | not null              |
| accepted        | boolean       | not null              |
| created_at      | datetime      | not null              |
| updated_at      | datetime      | not null              |

* many-to-many joins table, where both `user_id` and `friend_id` reference users
* `accepted` indicates whether the user associated with `friend_id` has accepted the friend request from the user associated with `user_id`

## **`news feed`**

| **Column Name** | **Data Type** |      **Details**      |
|-----------------|---------------|-----------------------|
| id              | bigint        | not null, primary key |
| post_id         | integer       | not null              |
| author_id       | integer       | not null              |
| created_at      | datetime      | not null              |
| updated_at      | datetime      | not null              |

* `post_id` references posts
* `author_id` references users