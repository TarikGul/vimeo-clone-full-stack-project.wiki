#Database Schema

###users
| column_type    | type    | details                  |
|----------------|---------|--------------------------|
| id             |bigint   | not null, primary key    |
| username       |string   | not null, indexed, unique|
| email          |string   | not null, indexed, unique|
| password_digest|string   | not null                 |          
| session_token  |string   | not null, indexed, unique|            

  
###likes
| column_type    | type    | details                         |
|----------------|---------|---------------------------------|
| id             |bigint   | not null, primary key           |
| user_id        |integer  | not null, indexed, foreign key  |
| comment_id     |integer  | not null, indexed, foreign key  |           
> A like is attatched to both a user and a comment 

###comments
| column_type      | type    | deatils                       | 
|------------------|---------|-------------------------------|
| id (P)           |bigint   | not null, primary key         |
| user_id          |integer  | not null, indexed, foreign key|
| parent_comment_id|integer  | not null, indexed, foreign key|
| post_id          |integer  | not null, indexed, foreign key|
| body             |text     | not null                      |

###posts
| column_type            | type    | nullable  |
|------------------------|---------|-----------|
| id (P)                 |bigint   | not null  |
| user_id                |integer  | not null  |
| category_id            |integer  | not null  |
| active_storage_video_id|integer  | not null  |
| description            |integer  | not null  | 
| password_protected     |boolean  | not null  |
| password_digest        |integer  | null      |
>going passwords are for password protected video sharing
>posts have to have a video attached to them.

followers
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| user_id                |integer  | not null  |            |   |
| follower_id            |integer  | not null  |            |   |
>Joins table in order to find followers

video_plays
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| user_id                |integer  | not null  |            |   |
| post_id                |integer  | not null  |            |   |

video_categories 
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| name                   |integer  | not null  |            |   |