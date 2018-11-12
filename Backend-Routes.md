# Backend Routes
## HTML
* GET / StaticPagesController#root

## API Endpoints
### users
* GET /api/users/:id - returns a particular user's information
* POST /api/users/ - sign up

### session
* POST /api/session - log in
* DELETE /api/session - log out

### direct messages
* GET /api/direct_messages/:id - gets a particular message
* PATCH /api/direct_messages/:id - edits a particular message
* POST /api/direct_messages - creates a new message

### channel messages
* GET /api/channel_messages/:id - gets a particular message
* PATCH /api/channel_messages/:id - edits a particular message
* POST /api/channel_messages - creates a new message

### channel
* GET /api/channels/:id - gets a particular channel
* PATCH /api/channels/:id - updates a particular channel
* POST /api/channel - creates a new channel

### direct_message_conversation
* GET /api/convos/:id - gets a particular Conversation
* POST /api/convos - creates a new Conversation
* DELETE /api/convos/:id - deletes a particular Conversation

