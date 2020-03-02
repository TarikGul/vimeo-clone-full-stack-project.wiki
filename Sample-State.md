```js
{
    entities: {
        users: {
            1: {
                id: 1,
                username: "example1",
                password_digest: "$2-B$12A$0kn-m2n",
                session_token: "asdfe4h5h7tf-3e"
            },
            2: {
                id: 1,
                username: "example2",
                password_digest: "$2-B$12A$0kn-m2n",
                session_token: "asdfe4h5h7tf-3e"
            }
        },
        likes: {
            1: {
                id: 1,
                user_id: 1,
                comment_id: 2,
            },
            2: {
                id:2,
                user_id: 2,
                comment_id: 1
            }
        },
        comments: {
            1: {
                id: 1,
                user_id: 2,
                parent_comment_id: 1,
                post_id: 1,
                body: "this is a video about hiking"
            },
            2: {
                id: 2,
                user_id: 2,
                parent_comment_id: 1,
                post_id: 1,
                body: "this is a video about hiking"
            }
        },
        posts: {
            1: {
                id: 1,
                user_id: 2,
                type_id: 1,
                active_storage_cideo_id: 1,
                description: "this is a video about hiking",
                password_protected: false,
                password_digest: null
            },
            2: {
                id: 2,
                user_id: 2,
                type_id: 1,
                active_storage_cideo_id: 2,
                description: "this is a video about hiking",
                password_protected: true,
                password_digest: "$2-B$12A$0kn-m2n"
            }
        },
        followers: {
            1: {
                id: 1,
                user_id: 2,
                follower_id: 2
            },
            2: {
                id: 2,
                user_id: 1,
                follower_id: 1
            }
        },
        plays: {
            1: {
                id: 1,
                user_id: 2,
                post_id: 1
            },
            2: {
                id: 2,
                user_id: 2,
                post_id: 1
            },
            3: {
                id: 3,
                user_id: 2,
                post_id: 1
            }
        },
        type: {
            1: {
                id: 1,
                name: "outdoors"
            },
            2: {
                id: 2,
                name: "games"
            }
        }
    }
}
```