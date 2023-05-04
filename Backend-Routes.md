## HTML

* Index: `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

* Index: `GET /api/users` - returns the user information of displayed posts and for the User Search feature
* Create: `POST /api/users` - sign up

### `session`

* Show: `GET /api/session` - restore session
* Create: `POST /api/session` - login
* Delete: `DELETE /api/session` - logout

### `posts` - since likes are polymorphic there are no routes or controllers and it is handled in posts
* Index: `GET /api/posts` - returns relevant posts (filtered by `data/params`)
* Show: `GET /api/posts/:id` - returns post
* Create: `POST /api/posts` - create a post
* Update: `PATCH /api/posts/:id` - edit a post
* Delete: `DELETE /api/posts/:id` - remove a post
* Like: `POST /api/posts/:id/like` - like a post
* Unlike: `DELETE /api/posts/:id/unlike` - unlike a post

### `comments` - since likes are polymorphic there are no routes or controllers and it is handled in comments
* Index: `GET /api/comments` - returns relevant comments (filtered by `data/params`)
* Show: `GET /api/comments/:id` - returns comment
* Create: `POST /api/comments` - create a comment
* Update: `PATCH /api/comments/:id` - edit a comment
* Delete: `DELETE /api/comments/:id` - remove a comment
* Like: `POST /api/comments/:id/like` - like a comment
* Unlike: `DELETE /api/comments/:id/unlike` - unlike a comment

-------------

# Bonus

### `neighborhoods`
* Index: `GET /api/neighborhoods` - Returns all neighborhoods
* Show: `GET /api/neighborhoods/:id` - Returns a single neighborhood

### `private_messages`
* Index: `GET /api/messages` - Returns all messages for the current user
* Show: `GET /api/messages/:id` - Returns a single message for the current user
* Create: `POST /api/messages` - Creates a new message
* Update: `PATCH/PUT /api/messages/:id` - Edits a message
* Delete: `DELETE /api/messages/:id` - Removes a message

### `events`
* Index: `GET /api/events` - Returns all events
* Show: `GET /api/events/:id` - Returns a single event
* Create: `POST /api/events` - Creates a new event
* Update: `PATCH/PUT /api/events/:id` - Edits an event
* Delete: `DELETE /api/events/:id` - Removes an event

### `classifieds`
* Index: `GET /api/classifieds` - Returns all classifieds
* Show: `GET /api/classifieds/:id` - Returns a single classified
* Create: `POST /api/classifieds` - Creates a new classified
* Update: `PATCH/PUT /api/classifieds/:id` - Edits a classified
* Delete: `DELETE /api/classifieds/:id` - Removes a classified

### `groups`
* Index: `GET /api/groups` - Returns all groups
* Show: `GET /api/groups/:id` - Returns a single group
* Create: `POST /api/groups` - Creates a new group
* Update: `PATCH/PUT /api/groups/:id` - Edits a group
* Delete: `DELETE /api/groups/:id` - Removes a group

### `polls`
* Index: `GET /api/polls` - Returns all polls
* Show: `GET /api/polls/:id` - Returns a single poll
* Create: `POST /api/polls` - Creates a new poll
* Update: `PATCH/PUT /api/polls/:id` - Edits a poll
* Delete: `DELETE /api/polls/:id` - Removes a poll

Note: likes do not include a GET route because these routes will render the `api/posts/show.json.jbuilder` view. 
See [Sample State](https://github.com/chrisbanas/neighborhood_node/wiki/sample-state).