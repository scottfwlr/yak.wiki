## Component hierarchy

- App
  - MainChat 
  - Session (should feel like a distinct/different 'page' than the Chat)


### MainChat
- Sidebar
- Header
- ChatWindow
- ChatBar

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

#### ChatWindow
- ChatWindowContainer (connected)
  - MessagesBox
    - FirstMessage (author and message props)
    - Message (just message prop)

#### ChatBar
  - ChatBarTypingSpace
    - ChatBarTextInput (controlled component)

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
