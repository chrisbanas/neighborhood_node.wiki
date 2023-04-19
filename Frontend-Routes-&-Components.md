  root `splash#index`

* get `/login`, to: `session#new`
* post `/login`, to: `session#create`
* delete `/logout`, to: `session#destroy`

* get `/signup`, to: `session#new`
* post `/signup`, to: `session#create`

* get `/feed`, to: `post#index`
* get `/users/:userId`, to: `profile#show`

* resources :posts, except: [:index]

* get `/posts/new`, to: `posts#new`, as: `new_post`
* get `/posts/:id`, to: `posts#show`, as: `post`
* get `/posts/:id/edit`, to: `posts#edit`, as: `edit_post`