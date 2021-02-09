### `/`
 URI Pattern           | Description
:----------------------|----------------------------
 `/` (when signed out) | signup/sign in (`Splash`)
 `/` (when signed in)  | user's feed
 + feed uses `FeedIndex`
    + `FeedIndexItem` is either a post or a notif (e.g. of a like)
        + `PostIndexItem` is the render for a post object
        + `LikeIndexItem` will be the container for a like notification

### session-related
 URI Pattern       | Description
:------------------|-----------------------------
 `/login`          | login form
 `/signup`         | sign up form (adds a user)
 + uses `SessionForm`

### post-related
 URI Pattern          | Description          | component/container name
:---------------------|----------------------|--------------------------
 `/post/:postId`      | a post's show page   | `PostShow`
 `/post/new`          | create new post form | `PostForm`
 `/post/:postId/edit` | edit post form       | `EditPostForm`
 + `EditPostForm` is a wrapped version of `PostForm` with the relevant information added


***
## Bonus goals
### reblog-related

