## `users`
- `GET /api/users` -returns the users information
- `POST /api/users` -sign up

## `session`
- `POST /api/session` -log in
- `DELETE /api/session/` -log out


## `Video_Posts`
- `GET /api/posts` -receive all video-bonus to add LRU cache with throttle
- `GET /api/posts/:posts_id` -receive a video
- `POST /api/posts` -create a new video
- `Patch /api/posts/:post_id` -update a post but cant update a video_url, only delete
- `DELETE /api/posts/:post_id` - delete a post

## `likes`
- `POST /api/likes` -like a video
- `DELETE /api/likes` -remove a like one has on a video
* This is a joins table for users and comments

## `Comments`
- `GET api/comments/:comment_id` 
- `POST api/comments` 
- `DELETE api/comments/:comment_id` 

## `Followers`
- `POST /api/followers` -follow a user
- `DELETE /api/followers` -remove a follow one has on a user
* This is a joins table for users and followers

## `Video_plays`
- `POST /api/plays` -a video has been watched

## `video_categories`
- `GET /api/categories`
- `GET /api/categories/:category_id`




