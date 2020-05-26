# Postgres Database Schema

## `users`
| column name       | data type | details                   |
| ----------------- | --------- | ------------------------- |
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `url`             | string    | not null, indexed, unique |
| `password_digest` | string    | not null                  |
| `session_token`   | string    | not null, indexed, unique |
| `created_at`      | datetime  | not null                  |
| `updated_at`      | datetime  | not null                  |

* index on `username, unique: true`
* index on `email, unique: true`
* index on `url, unique: true`
* index on `session_token, unique: true`

## `videos`
| column name       | data type | details                        |
| ----------------- | --------- | ------------------------------ |
| `id`              | integer   | not null, primary key          |
| `title`           | string    | not null, indexed              |
| `description`     | text      |                                |
| `uploader_id`     | integer   | not null, indexed, foreign key |
| `url`             | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `uploader_id` references `users`
* index on `title`
* index on `uploader_id`
* index on `url, unique: true`

## `comments`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `video_id`          | integer   | not null, indexed, foreign key |
| `author_id`         | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | indexed, foreign key           |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `video_id` references `videos`
* `author_id` references `users`
* `parent_comment_id` references `comments`
* index on `video_id`
* index on `author_id`
* index on `parent_comment_id`
* A parent comment has only one level of nested reply comments

## `votes`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `voter_id`           | integer   | not null, indexed, foreign key |
| `votable_id`        | integer   | not null, indexed, foreign key |
| `votable_type`      | string    | not null, indexed, foreign key |
| `like`              | boolean   | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* joins `users` and `videos` or `comments`
* `voter_id` references `users`
* index on `voter_id`
* index on `votable_id`
* index on `votable_type`
* `[:votable_id, :votable_type]` polymorphically references `videos` or `comments`
* `like` is `true` for likes/upvotes and `false` for dislikes/downvotes

## `views` (bonus)
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `viewer_id`         | integer   | not null, indexed, foreign key |
| `video_id`          | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* joins `users` and `videos`
* `viewer_id` references `users`
* `video_id` references `videos`
* index on `viewer_id`
* index on `video_id`
* A user can view a video multiple times

## `subscriptions` (bonus)
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `subscriber_id`     | integer   | not null, indexed, foreign key |
| `channel_id`        | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* joins subscribers (`users`) and channels (`users`)
* `subscriber_id` references `users`
* `channel_id` references `users`
* index on `subscriber_id`
* index on `channel_id`