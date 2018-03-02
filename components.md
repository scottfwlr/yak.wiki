## Component hierarchy

- App
  - MainChat 
  - Session (should feel like a distinct/different 'page' than the Chat)


### MainChat
- Sidebar
- Header
- LiveChat
- TypingBox

#### Sidebar
- WorkspaceProfileSettingsEtc 
- UnreadsAndThreads
- ChannelListContainer
  - ChannelList
  - ChannelListItem (#general, #random, etc)

#### Header 
- ChannelInfoContainer
  - ChannelInfo
    - InteractionIcon (stars, members, pins, etc)
- MessageSearch (container...?)
  - InteractionIcon (info, settings, mentions, stars, settings)
  - SearchBar
    - TextInput

#### LiveChat
- LiveChatContainer
  - MessageBundleContainer
    - MessageBundle (e.g. how Slack gathers up consecutive messages from the same person)
      - ProfilePic
      - Byline
      - Message

_Alternatively:_
- LiveChatContainer
  - MessageContainer
    - UserInfo (conditionally rendered if the message above this one is not from the same person)
      - ProfilePic
      - Byline
    - Message

#### TypingBox

- TypingBox (to start with; may turn into more involved UI component later)


### Session

- HeaderContainer
  - Header
    - Logo
    - NavBar
      - NavBarItem

- Main
  - SessionErrorContainer
    - ErrorList (n.b. not a "SessionErrorList", i.e. same presentational error list with different containers)
  - FormContainer
    - Instructions
    - Form
    - FormNav (recover email, etc)
