## Routes

### Frontend
- Sessions "page"
  - `/login`
  - `/signup`
- Live Chat "page"
  - `/channels/:id` 
    - (the workhorse frontend route, basically everything happens here. ideally use human-readable unique slugs based on channel name - e.g. `/channels/general`, `/channels/antiemo`, etc - instead of ids, if that's possible/practical)

## Backend
**Sessions:**
- `POST /api/session`
- `DELETE /api/session`
- (perhaps these will change when I learn front-end auth)

**Users**
- `GET /api/users` 
    - (list of users, for populating "channel members" lists)
- `GET /api/users/:id` 
    - (get a user's info for populating profile)
- `POST /api/users` 
    - (sign up)
- `PATCH /api/users/:id` 
    - (edit profile info)

**Channels**
- `GET /api/channels` 
    - (all channels the user is in; basic info)
    - private channels are just channels that only show up for certain users, so filtering on authenticatedness is done here
- `GET /api/channels/:id` 
    - (the workhorse endpoint: gets messages, `includes`ing users and reactions, for a given channel)
- `POST /api/channels` 
    - (create new channel)
- `DELETE /api/channels/:id` 
    - (archive a channel, slack's version of deleting)
- direct messages are just instances of private channels that happen to have only two members 😎 


**ChannelMemberships**
- `POST /api/channels/:id/join` 
    - (joins the specified channel)
- `DELETE /api/channels/:id/leave` 
    - (leaves the specified channel)
  - although `/join` and `/leave` affect the **ChannelMemberships** table, they are routed underneath `/channels` to provide a channel id (that will accompany the user id from `current_user`)


**Messages**
- `POST /api/messages` 
    - (send a message)
- `PATCH /api/messages/:id` 
    - (edit a message)
- `DELETE /api/messages/:id` 
    - (delete a message)
- no `GET`, you only ever view messages in the context of a channel

**Reactions**
- `POST /api/reactions` 
    - (react to something)
- `DELETE /api/reactions/:id` 
    - (undo the reaction)
- no `GET`, you only ever view reactions in the context of a message
- no `PATCH`, reactions are atomic