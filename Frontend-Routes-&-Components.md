### Root

* `<Route exact path="/" component={Splash} />`

### Session

* `<Route exact path="/login" component={SessionForm} />`
* `<Route exact path="/signup" component={SessionForm} />`
* `<Route exact path="/logout" component={SessionForm} />`

### User

* `<Route exact path="/users/:userId" component={ProfileComponent} />`
* `<Route exact path="/users/:userId/edit" component={ProfileForm} />`
* `<Route exact path="/users/:userId/delete" component={DeleteProfile} />`

### Posts

* `<Route exact path="/feed" component={Posts} />`
* `<Route exact path="/posts" component={Posts} />`
* `<Route exact path="/posts/new" component={NewPost} />` - modal
* `<Route exact path="/posts/:postId" component={Post} />`
* `<Route exact path="/posts/:postId/edit" component={EditPost} />` - modal
* `<Route exact path="/posts/:postId/delete" component={DeletePost} />`

### Groups

* `<Route exact path="/groups" component={Groups} />`
* `<Route exact path="/groups/new" component={NewGroup} />`
* `<Route exact path="/groups/:groupId" component={Group} />`
* `<Route exact path="/groups/:groupId/edit" component={EditGroup} />`
* `<Route exact path="/groups/:groupId/delete" component={DeleteGroup} />`

### Classifieds

* `<Route exact path="/classifieds" component={Classifieds} />`
* `<Route exact path="/classifieds/new" component={NewClassified} />`
* `<Route exact path="/classifieds/:classifiedId" component={Classified} />`
* `<Route exact path="/classifieds/:classifiedId/edit" component={EditClassified} />`
* `<Route exact path="/classifieds/:classifiedId/delete" component={DeleteClassified} />`


### Events

* `<Route exact path="/events" component={Events} />`
* `<Route exact path="/events/new" component={NewEvent} />`
* `<Route exact path="/events/:eventId" component={Event} />`
* `<Route exact path="/events/:eventId/edit" component={EditEvent} />`
* `<Route exact path="/events/:eventId/delete" component={DeleteEvent} />`

### Private Messages
* `<Route exact path="/privateMessages" component={PrivateMessages} />`
* `<Route exact path="/privateMessages/new" component={NewPrivateMessage} />`
* `<Route exact path="/privateMessages/:privateMessageId" component={PrivateMessage} />`
* `<Route exact path="/privateMessages/:privateMessageId/edit" component={EditPrivateMessage} />`
* `<Route exact path="/privateMessages/:privateMessageId/delete" component={DeletePrivateMessage} />`
