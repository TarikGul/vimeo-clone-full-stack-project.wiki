Welcome to the vimeo_clone_full_stack_project wiki!


Welcome to my Schema

users
| column_type    | type    | nullable  | collation  |   |
|----------------|---------|-----------|------------|---|
| id (P)         |bigint   | not null  |            |   |
| username       |string   | not null  |            |   |
| password_digest|string   | not null  |            |   |            
| session_token  |string   | not null  |            |   |            

  
likes
| column_type    | type    | nullable  | collation  |   |
|----------------|---------|-----------|------------|---|
| id (P)         |bigint   | not null  |            |   |
| user_id        |integer  | not null  |            |   |
| comment_id     |integer  | not null  |            |   |            
> A like is attatched to both a user and a comment 

comments
| column_type      | type    | nullable  | collation  |   |
|------------------|---------|-----------|------------|---|
| id (P)           |bigint   | not null  |            |   |
| user_id          |integer  | not null  |            |   |
| parent_comment_id|integer  | not null  |            |   |
| post_id          |integer  | not null  |            |   | 
| body             |text     | not null  |            |   |

active_storage_blobs
|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |

active_storage_attachments
|   |   |   |   |   |
|---|---|---|---|---|
|   |   |   |   |   |
|   |   |   |   |   |
|   |   |   |   |   |

posts
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| user_id                |integer  | not null  |            |   |
| type_id                |integer  | not null  |            |   |
| active_storage_video_id|integer  | not null  |            |   |
| description            |integer  | not null  |            |   | 
| password_protected     |boolean  | not null  |            |   |
| password_digest        |integer  | null      |            |   |
>going passwords are for password protected video sharing
>posts have to have a video attached to them.

Followers
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| user_id                |integer  | not null  |            |   |
| follower_id            |integer  | not null  |            |   |
>Joins table in order to find followers

Plays
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| user_id                |integer  | not null  |            |   |
| post_id                |integer  | not null  |            |   |

Type 
Plays
| column_type            | type    | nullable  | collation  |   |
|------------------------|---------|-----------|------------|---|
| id (P)                 |bigint   | not null  |            |   |
| name                   |integer  | not null  |            |   |