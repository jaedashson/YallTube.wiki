# Backend Routes

## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/users` - return users filtered by `data`/`params`
  * used when making a query in the search bar
* `GET /api/users/:user_id` - return a user's profile
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `videos`
* `GET /api/videos` - return videos filtered by `data`/`params`
  * used when making a query in the search bar
* `GET /api/users/:user_id/videos` - return a user's videos
* `GET /api/videos/:id` - return a video
* `POST /api/videos` - upload a video
  * set `uploader_id` to `current_user.id`
* `PATCH /api/videos/:id` - edit a video
* `DELETE /api/videos/:id` - delete a video

### `comments`
* `GET /api/videos/:video_id/comments` - return a video's comments
* `POST /api/videos/:video_id/comments` - post a comment on a video
  * set `author_id` to `current_user.id`
* `PATCH /api/comments/:comment_id` - edit a comment
* `DELETE /api/comments/:comment_id` - delete a comment

### `votes`
* `GET /api/videos/:video_id/votes` - return a video's likes and dislikes
* `GET /api/comments/:comment_id/votes` - return a comment's upvotes and downvotes
* `POST /api/videos/:video_id/votes` - like/dislike a video
  * set `voter_id` to `current_user.id`
* `POST /api/comments/:comment_id/votes` - upvote/downvote a comment
  * set `voter_id` to `current_user.id`
* `DELETE /api/votes/:id` - undo a vote

### `views` (bonus)
* `GET /api/videos/:video_id/views` - return a video's views
* `POST /api/videos/:video_id/views` - add a view to a video
  * set `viewer_id` to `current_user.id`

### `subscriptions` (bonus)
* `GET /api/users/:user_id/subscriptions` - return a channel's subscriptions
* `POST /api/users/:user_id/subscriptions` - subscribe to a channel
  * set `subscriber_id` to `current_user.id` 
* `DELETE /api/subscriptions/:id` - unsubscribe from a channel
