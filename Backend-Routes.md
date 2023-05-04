The backend routes for this project follow the RESTful API design pattern, which allows for easy communication between the frontend and backend. The routes are organized by resource (users, session, posts, and comments) and follow a standard set of HTTP methods (GET, POST, PATCH, and DELETE) for CRUD (Create, Read, Update, and Delete) operations. 

The backend routes are implemented using the Rails framework, and are structured in a way that allows for easy testing and maintenance. By following the RESTful API design pattern, the routes are organized and easy to understand, making it easier for developers to work on the project and for the system to be scalable in the future.

## HTML

* Index: `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

For the users resource, there are two routes implemented: the index route, which returns the user information of displayed posts and for the User Search feature, and the create route, which is used for user sign-up.

* Index: `GET /api/users` - returns the user information of displayed posts and for the User Search feature
* Create: `POST /api/users` - sign up

### `session`

For the session resource, there are three routes implemented: the show route, which restores the user session, the create route, which logs the user in, and the delete route, which logs the user out.

* Show: `GET /api/session` - restore session
* Create: `POST /api/session` - login
* Delete: `DELETE /api/session` - logout

### `posts` - since likes are polymorphic there are no routes or controllers and it is handled in posts

For the posts resource, there are five routes implemented: the index route, which returns relevant posts filtered by data/params, the show route, which returns a single post, the create route, which is used to create a new post, the update route, which is used to edit an existing post, and the delete route, which is used to remove a post. In addition, there are two routes for liking and unliking a post.

* Index: `GET /api/posts` - returns relevant posts (filtered by `data/params`)
* Show: `GET /api/posts/:id` - returns post
* Create: `POST /api/posts` - create a post
* Update: `PATCH /api/posts/:id` - edit a post
* Delete: `DELETE /api/posts/:id` - remove a post
* Like: `POST /api/posts/:id/like` - like a post
* Unlike: `DELETE /api/posts/:id/unlike` - unlike a post

### `comments` - since likes are polymorphic there are no routes or controllers and it is handled in comments

For the comments resource, there are five routes implemented as well: the index route, which returns relevant comments filtered by data/params, the show route, which returns a single comment, the create route, which is used to create a new comment, the update route, which is used to edit an existing comment, and the delete route, which is used to remove a comment. Similarly, there are two routes for liking and unliking a comment.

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