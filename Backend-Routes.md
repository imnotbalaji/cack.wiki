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

* `GET /api/channels/:channel_id/messages` - get all messages in a channel
* `POST /api/channels` - create a new channel 
* `PATCH /api/channels/:id` - edit a channel 

`direct_messages`

* `GET /api/dm/:dm_id/messages` - get all messages in a direct_message
*  `POST /api/direct_messages` - create a new DM 
