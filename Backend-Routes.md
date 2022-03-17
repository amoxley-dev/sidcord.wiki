# Backend Routes

## HTML
* GET / - StaticPagesController#root
## API Endpoints
### users
* GET /api/users - return the user information of displayed messages
* POST /api/users - sign up
### session
* POST /api/session - log in
* DELETE /api/session - log out
### servers
* GET /api/servers - returns relevant servers (based off current user server memberships)
* GET /api/servers/:id - returns server
* POST /api/servers - creates a server
* PATCH /api/servers/:id - edit a server
* DELETE /api/servers/:id - remove a server
### channels
* GET /api/channels- returns relevant channels (based off server)
* GET /api/channels/:id - returns channel
* POST /api/channels- creates a channel
* PATCH /api/channels/:id - edit a channel
* DELETE /api/channels/:id - remove a channels (cannot remove #general)
### messages
* POST /api/messages - creates a message
* PATCH /api/messages/:id - edits a message
* DELETE /api/messages/:id - remove a message
### direct_messages
* POST /api/direct_messages - creates a direct message
* PATCH /api/direct_messages/:id - edits a direct message
* DELETE /api/direct_messages/:id - remove a direct message
### server_memberships
* POST /api/server_memberships - creates a server membership
* DELETE /api/server_memberships/:id - removes a server membership
### friendships
* GET /api/friendships - returns all friends (based off current user)
* POST /api/friendships - creates a friendship
* DELETE /api/friendships/:id - remove a friendship
