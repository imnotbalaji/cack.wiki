## Backend Routes

### HTML 

* `GET / - StaticPagesController#FrontendIndex`


### API Endpoints

`users`
* `POST /api/users` - sign up
* `GET /api/user/:id` - get relevant information for user profile page/ channels/ dm subscriptions

`session`

* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out 

`messages`

* `POST /api/messages` - create a message
* `PATCH /api/messages/:id` - edit a message
* `DELETE /api/messages/:id` - delete a message

`channels`

* `GET /api/channels/:id/` - Get all channel details
* `POST /api/channels` - create a new channel 
* `PATCH /api/channels/:id` - edit a channel 

`direct_messages`

* `GET /api/direct_messages/:id` - get all dm details
*  `POST /api/direct_messages` - create a new DM 
