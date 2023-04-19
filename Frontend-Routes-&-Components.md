root to: `splash#index`

### Session routes
* get `/login` to: `session#new` as: `login`
* post `/login` to: `session#create` as: `login`
* delete `/logout` to: `session#destroy` as `logout`
* get `/signup` to: `session#new` as: `signUp`
* post `/signup` to: `session#create` as: `signIn`

### User profile routes
* get `/users/:id` to: `profile#show` as: `profile`
* get `/users/:id/edit` to: `profile#edit` as: `editProfile`
* patch `/users/:id` to: `profile#update` as: `updateProfile`
* delete `/users/:id` to: `profile#destroy` as: `deleteProfile`

### Post routes
* get `/feed` to: `post#index` as: `newsFeed`
* get `/posts` to: `post#index` as: `posts`
* get `/posts/new` to: `posts#new` as: `newPost`
* get `/posts/:id` to: `posts#show` as: `post`
* get `/posts/:id/edit` to: `posts#edit` as: `editPost`

### Group routes
* get `/groups` to: `group#index` as: `groups`
* get `/groups/new` to: `groups#new` as: `newGroup`
* get `/groups/:id` to: `groups#show` as: `group`
* get `/groups/:id/edit` to: `groups#edit` as: `editGroup`

### Classified routes
* get `/classifieds` to: `classified#index` as: `classifieds`
* get `/classifieds/new` to: `classifieds#new` as: `newClassified`
* get `/classifieds/:id` to: `classifieds#show` as: `classified`
* get `/classifieds/:id/edit` to: `classifieds#edit` as: `editClassified`

### Event routes
* get `/events` to: `event#index` as: `events`
* get `/events/new` to: `events#new` as: `newEvent`
* get `/events/:id` to: `events#show` as: `event`
* get `/events/:id/edit` to: `events#edit` as: `editEvent`

### Private message routes
* get `/private_messages` to: `private_message#index` as: `privateMessages`
* get `/private_messages/new` to: `private_messages#new` as: `newPrivateMessage`
* get `/private_messages/:id` to: `private_messages#show` as: `privateMessage`