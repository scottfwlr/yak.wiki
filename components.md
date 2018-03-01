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
- ReadsAndThreads 
- ChannelListContainer
  - ChannelList
  - ChannelListItem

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
  - MessageSpielContainer
  - TOCONTINUE

#### TypingBox

TOCONTINUE

### Session

TOCONTINUE