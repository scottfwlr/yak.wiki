# Routes

## Frontend

- `/login`
- `/signup`
- Live Chat "page"
- `/channels/:id` 
  - (the workhorse frontend route, most of the user's time will be spent here)

# Backend


**HTML**
- `GET /`
  - Hits `StaticPages#root`
  - returns a HTML page with a `<div id='root'>` element
  - the app will be rendered here

**JSON**
- `POST /api/session`
  - Hits `Api::Session#create` with data from form
  - on success returns `{currentUser: { id, displayName, fullName, profileImageUrl} }` 
    - uses `user_index` and `user_minimal_show` jbuilder templates/partials
  - on failure returns `{errors: ['The username or password you entered was not correct.'] }`
  - Requests sent on Sign In and Create New Account form submissions
- `DELETE /api/session`
  - Hits `Api::Session#destroy`
  - on success returns `{errors: ['You have successfully signed out.'] }`
    - Sent as an error so that it gets rendered by the Sign In page the user is shown after signing out
  - on failure returns `{errors: ['You are already signed out.'] }`
  - Requests sent on clicking Sign Out links
- `GET /api/users` 
  - Hits `Api::Users#index`
  - on success returns `{users: { userId: {userId, displayName, fullName, profileImageUrl}, userId: { ... }, userId... } }`
    - uses `user_minimal_show` jbuilder template/partial
  - on failure returns `{errors: ['You need to log in to see this.'] }`
  - Requests sent on loading chat
- `GET /api/users/:id`
  - Hits `Api::Users#show`
  - on success returns `{users: { userId: {userId, displayName, fullName, jobDescription, timeZone, ...} } }`
    - uses `user_show` jbuilder template/partial
  - on failure returns `{errors: ['You need to log in to see this.'] }`
  - Requests sent on clicking a user's profile
- `POST /api/users` 
  - Hits `Api::Users#create` with data from form
  - on success returns `{currentUser: { id, displayName, fullName, profileImageUrl} }` 
    - uses `user_minimal_show` jbuilder template/partial
  - on failure returns `{errors: ['That name is already taken.', 'Password is too short.'] }`
  - Requests sent on Create New Account form submission
- `PATCH /api/users/:id` 
  - Hits `Api::Users#update` with data from form
  - on success returns `{users: { userId: {userId, displayName, fullName, jobDescription, timeZone, ...} } }`
    - uses `user_show` jbuilder template/partial
  - on failure returns `{errors: ['Your account needs a name.'] }`
  - Requests sent on Edit Profile form submission
- `GET /api/channels` 
  - Hits `Api::Channels#index`
  - on success returns `{channels: { channelId: { channelId, title }, channelId: {...}, channelId... } }`
    - uses `channel_index` and `channel_minimal_show` jbuilder templates/partials
  - on failure returns `{errors: ['You need to log in to see this.'] }`
  - Requests sent on loading the chat
- `GET /api/channels/:id` 
  - Hits `Api::Channels#show`
   - on success returns `{channels: { channelId: { channelId, title, purpose, messages: [messageId, messageId, ...], members: [userId, userId, ...] }, ...}, messages: { messageId: { messageId, text, authorId, channelId... }, ... } }`
    - uses `channel_show`, `message_index`, and `message_show` jbuilder templates/partials
  - on failure returns `{errors: ['You need to log in to see this.'] }`
  - Requests sent on clicking to view a channel
- `POST /api/channels` 
  - Hits `Api::Channels#create` with data from form
  - on success returns `{channels: { channelId: { channelId, title, purpose, messages: [messageId, messageId, ...], members: [userId, userId, ...] }, ...}, messages: { messageId: { messageId, text, authorId, channelId... }, ... } }`
    - uses `channel_show`, `message_index`, and `message_show` jbuilder templates/partials
  - on failure returns `{errors: ['Channel needs a name.'] }`
  - Requests sent on Create New Channel form submission
- `DELETE /api/channels/:id` 
  - Hits `Api::Channels#destroy`
  - on success returns `{channels: { channelId: { null } } }`
  - on failure returns `{errors: ['You don\'t have the permission needed to archive this channel.'] }`
  - Requests sent on clicking Archive Channel links
- `POST /api/channels/:id/join` 
  - Hits `Api::ChannelMemberships#create`
  - on success returns `{channels: { channelId: { channelId, title, purpose, messages: [messageId, messageId, ...], members: [userId, userId, ...] }, ...}, messages: { messageId: { messageId, text, authorId, channelId... }, ... } }`
    - uses `channel_show`, `message_index`, and `message_show` jbuilder templates/partials
  - on failure returns `{errors: ['You don\'t have the permission needed to join this channel.'] }`
  - Requests sent on clicking Join Channel button
- `DELETE /api/channels/:id/leave` 
  - Hits `Api::ChannelMemberships#destroy`
  - on success returns `{channels: { channelId: { null } } }`
  - on failure returns `{errors: ['You can\'t leave channels you aren\'t a member of.' ] }`
  - Requests sent on clicking Leave Channel button
- `POST /api/messages` 
  - Hits `Api::Messages#create`
  - on success returns `{messages: { messageId: { messageId, text, authorId, channelId... } }`
    - uses `message_index` and `message_show` jbuilder templates/partials
  - on failure returns `{errors: ['Can\'t send that message because you aren\'t connected to the server.'] }`
  - Requests sent on Send Message form submission
- `PATCH /api/messages/:id` 
  - Hits `Api::Messages#update`
  - on success returns `{messages: { messageId: { messageId, text, authorId, channelId... } } }`
    - uses `message_show` jbuilder template/partial
  - on failure returns `{errors: ['You can\'t edit others\' messages'] }` 
  - Requests sent on Edit Message form submission
- `DELETE /api/messages/:id` 
  - Hits `Api::Messages#destroy`
  - on success returns `{messages: { messageId: { null } } }`
  - on failure returns `{errors: ['You don\'t have the permission you need to delete that message.'] }` 
  - Requests sent on clicking Delete Message button
- there is no `GET` for messages, as you only ever view messages in the context of a channel
