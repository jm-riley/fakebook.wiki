## `GET /login`
- Renders `login.pug` template containing login form
- form action: '/login'
- form method: 'POST'

## `GET /register`
- Renders `register.pug` template containing registration form
- form action: '/users'
- form method: 'POST'


## `POST /users`
- creates a new user
- logs user in
- redirects to '/'

## `GET /`
- Renders `index.pug`
- template variables needed: user (current user), posts (array of posts from followed users)

## `GET /posts/new`
- Renders `new-post.pug` template containing form to create a new post
- form action: '/posts'
- form method: 'POST'

## `POST /posts`
- creates a new post
- redirects to `posts/postId(postId is id of newly created post)` 

## `GET /posts/:id`
- render `post.pug`
- template variables needed: post (include post comments)

## `GET /posts/:id/edit`
- renders `edit-post.pug`
- template variables needed: post
- form action: '/posts/:id/edit'
- form method: 'POST'

## `POST /posts/:id/edit`
- updates specific post
- redirects to `/posts/postId`

## `POST /api/posts/:id/likes`
- creates a new like with postId === req.params.id && userId === currentUser.id (res.locals.user.id?)
- route will be hit when a user clicks the like button underneath a specific post, triggering a fetch request

## `POST /api/posts/:id/comments`
- creates a new comment with postId === req.params.id
- route will be hit when a user submits the comment form for post

## `POST /api/users/:id/follows`
- creates a new follow, ex: `followedId: req.params.id, followerId: res.locals.user.id`
- route will be hit when a user clicks the "follow" button next to a username


