# Backend Routes

## HTML
  * `GET /` `StaticPagesController#root`
# API Endpoints
 ### users
  * `GET /api/users` - returns the user info from friends lists
  * `POST /api/users` - sign up
 ### session
  * `POST /api/session` - log in
  * `DELETE /api/session` - log out
 ### servers
  * `GET /api/servers` - returns all servers the user belongs to
  * `GET /api/servers/:id` - returns a specified server
  * `POST /api/servers` - create a new server
  * `PATCH /api/servers/:id` -edit a server you are an admin of
  * `DELETE /api/servers/:id` - delete a server you are an admin of
 ### channels
  * `GET /api/channels` - returns the channel and it's chat-logs
  * `POST /api/channels` - create a new channel within a server
  * `PATCH /api/channels/:id` -edit a channel you are an admin of
  * `DELETE /api/channels/:id` - delete a channel you are an admin of
 ### friendships
  * `GET /api/friendships/:id` - shows all friendships for a user
  * `POST /api/friendships` - send a friend request
  * `DELETE /api/friendships/:id` - remove a friend

