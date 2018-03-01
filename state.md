## Sample state
```elixir
entities: {
    users: {
        24: {
            id: 24,
            full_name: 'Benjamin Franklin',
            display_name: 'benjamin',
            job_description: 'American inventor',
            profile_pic_url: 'us-100-dollar-note.png',
            channels: [5],
            messages: [305],
            reactions: [4107],
            received_reactions: [4103]
        },
        30: {
            id: 30,
            full_name: 'Kanye West',
            display_name: 'Ye',
            job_description: 'Musical innovator',
            profile_pic_url: 'kanye-throne.jpg',
            channels: [5, 8],
            messages: [306, 307],
            reactions: [4103],
            received_reactions: [4107]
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
    main-app: {
        text-entry: ['message can\'t be blank', 'message too long'],
        channel-permission: ['you don\'t have permission to join this channel']
    },
    session: {
        sign-in: ['username or password invalid'],
        sign-up: ['username invalid', 'username taken', 'password too short'],
        must-sign-in: ['you need to be logged in to do that']
    }
},
ui: {
    current-channel: 'general',
    contents-of-text-input: 'hey everybody, how are y'
}
```