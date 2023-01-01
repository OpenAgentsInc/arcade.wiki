wip

```
src/
└── views/
    └── chat/
        ├── components/
        |   ├── ChannelHeader.tsx
        |   |   - Header with channel metadata & actions
        |   |   - Renders a back button, channel name, and channel avatar
        |   ├── Message.tsx
        |   |   - An individual message
        |   |   - Renders sender's name, message text, and timestamp
        |   ├── MessageInput.tsx
        |   |   - Text input for new message
        |   |   - Renders a text input and send button
        |   └── MessageList.tsx
        |       - Show a list of Messages
        |       - Renders a list of Message components using a FlatList
        |       - Pulls in messages via useMessages() hook (temporary)
        └── screens/
            └── Channel.tsx
                - Channel screen with ChannelHeader, MessageList, MessageInput
```