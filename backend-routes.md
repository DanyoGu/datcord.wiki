# Backend Routes
## HTML
## API Endpoints
### `users`
+ `GET /api/users` - returns the user information and for the User Search feature
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `servers`
+ `GET /api/servers` - returns all servers 
+ `GET /api/servers/:id` - returns a server and associated specific channels
+ `POST /api/servers` - creates a server
+ `PATCH /api/servers/:id` - edits a server(add/delete members or edit title)
+ `DELETE /api/servers/:id` - removes a server

### `channels`
+ `GET /api/channels/:id` - returns a channel
+ `POST /api/channels` - creates a channel
+ `PATCH /api/channels/:id` - edits a channel(add/delete members or edit title)
+ `DELETE /api/channels/:id` - removes a channel

### `messages`
+ `POST /api/messages` - sends a message