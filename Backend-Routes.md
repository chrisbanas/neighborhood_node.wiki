## HTML

* `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

* `GET /api/users` - returns the user information of displayed chirps and for the User Search feature
* `POST /api/users` - sign up

### `session`

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### `posts`
* `GET /api/chirps` - returns relevant chirps (filtered by `data/params`)
* `GET /api/chirps/:id` - returns chirp
* `POST /api/chirps` - creates a chirp
* `PATCH /api/chirps/:id` - edit a chirp
* `DELETE /api/chirps/:id` - remove a chirp

### `likes`
* POST /api/likes - like a chirp
* DELETE /api/likes/:id - unlike a chirp

Note: likes do not include a GET route because these routes will render the `api/chirps/show.json.jbuilder` view. See [Sample State](https://github.com/chrisbanas/neighborhood_node/wiki/sample-state).

