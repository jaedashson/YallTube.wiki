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
| `user_id`         | integer   | not null, indexed, foreign key |
| `url`             | string    | not null, indexed, unique      |
| `created_at`      | datetime  | not null                       |
| `updated_at`      | datetime  | not null                       |

* `user_id` references `users`
* index on `title`
* index on `user_id`
* index on `url, unique: true`

## `comments`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `body`              | text      | not null                       |
| `video_id`          | integer   | not null, indexed, foreign key |
| `user_id`           | integer   | not null, indexed, foreign key |
| `parent_comment_id` | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `video_id` references `videos`
* `user_id` references `users`
* `parent_comment_id` references `comments`
* index on `video_id`
* index on `user_id`
* index on `parent_comment_id`


## `video_votes`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `video_id`          | integer   | not null, indexed, foreign key |
| `like`              | boolean   | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id`
* index on `video_id`

## `views`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `video_id`          | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `user_id` references `users`
* `video_id` references `videos`
* index on `user_id`
* index on `video_id`

## `comment_votes`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `user_id`           | integer   | not null, indexed, foreign key |
| `comment_id`        | integer   | not null, indexed, foreign key |
| `like`              | boolean   | not null                       |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `user_id` references `users`
* `comment_id` references `comments`
* index on `user_id`
* index on `comment_id`

## `subscriptions`
| column name         | data type | details                        |
| ------------------- | --------- | ------------------------------ |
| `id`                | integer   | not null, primary key          |
| `subscriber_id`     | integer   | not null, indexed, foreign key |
| `channel_id`        | integer   | not null, indexed, foreign key |
| `created_at`        | datetime  | not null                       |
| `updated_at`        | datetime  | not null                       |

* `subscriber_id` references `users`
* `channel_id` references `users`
* index on `subscriber_id`
* index on `channel_id`