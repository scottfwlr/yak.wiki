## Sample state
```elixir
entities: {
    users: {
        24: {
            id: 24,
            fullName: 'Benjamin Franklin',
            displayName: 'benjamin',
            job_description: 'American inventor',
            profilePicUrl: 'us-100-dollar-note.png',
            channels: [5],
            messages: [305],
            reactions: [4107],
            receivedReactions: [4103]
        },
        30: {
            id: 30,
            fullName: 'Kanye West',
            displayName: 'Ye',
            jobDescription: 'Musical innovator',
            profilePicUrl: 'kanye-throne.jpg',
            channels: [5, 8],
            messages: [306, 307],
            reactions: [4103],
            receivedReactions: [4107]
        },
    },
    channels: {
        5: {
            id: 5,
            name: 'general',
            purpose: 'discussion of various topics',
            members: [24, 30],
            messages: [305, 306]
        },
        8: {
            id: 8,
            name: 'antiemo',
            purpose: 'for sharing happy events and successes',
            members: [30],
            messages: [307]
        }
    },
    messages: {
        305: {
            id: 305,
            text: 'It\'s all about the benjamins (that\'s me)',
            channel: 5,
            author: 24,
            reactions: [4103]
        },
        306: {
            id: 306
            text: 'make them millions',
            channel: 5,
            author: 30,
            reactions: [4107]
        },
        307: {
            id: 307
            text: 'Ye is in the building',
            channel: 8,
            author: 30,
            reactions: []
        }
    },
    reactions: {
        4103: {
            id: 4103,
            emoji: 💵,
            message: 305,
            user: 30
        },
        4107: {
            id: 4107,
            emoji: 👍,
            message: 306,
            user: 24
        }
    }
},
errors: {
    mainApp: {
        textEntry: ['message can\'t be blank', 'message too long'],
        channel-permission: ['you don\'t have permission to join this channel']
    },
    session: {
        signIn: ['username or password invalid'],
        signUp: ['username invalid', 'username taken', 'password too short'],
        mustSignIn: ['you need to be logged in to do that']
    }
},
ui: {
    currentChannel: 'general',
    contentsOfTextInput: 'hey everybody, how are y'
}
```