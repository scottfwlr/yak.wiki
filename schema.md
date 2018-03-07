## Database schema

**Users** have:
- Email (required)
- Full name (optional)
- Display name (optional)
- Job description (optional)
- Profile pic (url, optional / have default)

**Users** also:
- _Have many_ channels that they are in (via _ChannelMemberships_)
- _Have many_ messages that they've authored
- _Have many_ reactions that their messages have received from other users (via _Message#reactions_)

___

**Channels** have:
- Name (required)
- Purpose (optional)

**Channels** also:
- _Have many_ members subscribed (via _ChannelMemberships_)
- _Have many_ messages that they contain

___

**ChannelMemberships**
 - a join table that represents users joining channels

___

**Messages** have:
- Text (required)

**Messages** also:
- _Belong to_ an author who posted them
- _Belong to_ a channel they were in
- _Have many_ reactions from other users

___

**Reactions** have:
- Emoji (required)

**Reactions** also:
- _Belong to_ a message
- _Belong to_ a user who made them
- _Have one_ recipient (via its _message_'s _author_)