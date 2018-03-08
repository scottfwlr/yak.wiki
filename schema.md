## Database schema



### Users

| **field** | **type** | **description** | **required?** | **indexed?** | **unique?** |
| --- | --- | --- | --- | --- | --- |
| `id` | integer | The primary key | required | indexed | unique |
| `email` | string | A valid email address | required | indexed | unique |
| `display_name` | string | An `@name` for mentions |  | | unique |
| `job_description` | text | Short profile bio |  | | |
| `profile_pic_url` | string | Link to profile picture image |  | | |

**Users** also:
- _Have many_ channels that they are in (via _ChannelMemberships_)
- _Have many_ messages that they've authored
- _Have many_ reactions that their messages have received from other users (via _Message#reactions_)

___

### Channels

| **field** | **type** | **description** | **required?** | **indexed?** | **unique?** |
| --- | --- | --- | --- | --- | --- |
| `id` | integer | The primary key | required | indexed | unique |
| `name` | string | Title of channel | required | indexed | unique |
| `purpose` | text | Short channel description | 
**Channels** also:
- _Have many_ members subscribed (via _ChannelMemberships_)
- _Have many_ messages that they contain

___

### ChannelMemberships

A join table, representing users joining channels

| **field** | **type** | **description** | **required?** | **indexed?** | **unique?** |
| --- | --- | --- | --- | --- | --- |
| `id` | integer | The primary key | required | indexed | unique |
| `user_id` | integer | The joining user (foreign key to **users**) | required | indexed | |
| `channel_id` | integer | The channel being joined (foreign key to **channels**) | required | indexed | |

___


### Messages

| **field** | **type** | **description** | **required?** | **indexed?** | **unique?** |
| --- | --- | --- | --- | --- | --- |
| `id` | integer | The primary key | required | indexed | unique |
| `text` | text | The content of the message | required | | |
| `author_id` | integer | The user posting the message (foreign key to **users**) | required | indexed | |
| `channel_id` | integer | The channel posted in (foreign key to **channels**) | required | indexed | |

**Messages** also:
- _Have many_ reactions from other users

___

### Reactions
| **field** | **type** | **description** | **required?** | **indexed?** | **unique?** |
| --- | --- | --- | --- | --- | --- |
| `id` | integer | The primary key | required | indexed | unique |
| `emoji` | string(?) | The emoji | required | | |
| `author_id` | integer | The user reacting (foreign key to **users**) | required | indexed | |
| `message_id` | integer | The message reacted to (foreign key to **messages**) | required | indexed | |

**Reactions** also:
- _Have one_ recipient (via its _message_'s _author_)