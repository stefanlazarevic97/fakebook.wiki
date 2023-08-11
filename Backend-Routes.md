# HTML

* `GET /` - `StaticPagesController#FrontendIndex`

# API Endpoints

## `users`

* `GET /api/users` - returns a list of all users, sorted alphabetically, for search feature
* `POST /api/users` - sign-up/creates a new user
* `GET /api/user/:id` - returns individual user's profile (name, profile picture, interests, likes, posts)

## `session`

* `GET /api/session` - restore session
* `POST /api/session` - log-in
* `DELETE /api/session` - log-out

## `posts`

* `GET /api/posts` - all posts by user's friends, for news feed
* `POST /api/posts` - creates a new post
* `GET /api/posts/:id` - returns a specific post, with reactions and comments
* `PUT /api/posts/:id` - edits a post
* `DELETE /api/posts/:id` - removes a post

## `comments`

* `POST /api/comments` - creates a new comment
* `PUT /api/comment/:id` - edits a comment
* `DELETE /api/comment/:id` - removes a comment

## `reactions` 

* `POST /api/reactions` - creates a new reaction
* `DELETE /api/reactions/:id` - deletes a reaction

## `friends`

* `POST /api/friends` - creates a new friendship
* `DELETE /api/friends/:id` - deletes a friendship