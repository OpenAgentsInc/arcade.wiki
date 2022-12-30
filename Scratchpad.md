Notes mainly from ChatGPT experiments

```
src/
├── components/
|   ├── AnimatedSticker.tsx
|   |   - An animated sticker
|   |   - Renders a GIF or MP4 file
|   ├── CallButton.tsx
|   |   - Button to initiate a voice or video call
|   |   - Renders a microphone or camera icon
|   ├── FileAttachment.tsx
|   |   - File attachment
|   |   - Renders a thumbnail and file name
|   ├── GroupHeader.tsx
|   |   - Header for a group chat
|   |   - Renders the group name and member count
|   ├── InlineBot.tsx
|   |   - Inline bot
|   |   - Renders a button to interact with the bot
|   ├── MessageOptions.tsx
|   |   - Options for a message
|   |   - Renders icons for editing, replying, quoting, and deleting a message
|   ├── Poll.tsx
|   |   - Poll
|   |   - Renders a list of options and a voting button for each option
|   ├── SecretChatIndicator.tsx
|   |   - Indicator for a secret chat
|   |   - Renders a lock icon
|   ├── ThemeToggler.tsx
|   |   - Toggle for switching between light and dark themes
|   |   - Renders a sun or moon icon
|   └── UserAvatar.tsx
|       - User avatar
|       - Renders a user's profile picture
├── hooks/
|   ├── useCalendar.tsx
|   |   - Hook for interacting with a calendar within a chat
|   |   - Provides functions for creating and deleting events, as well as viewing a calendar
|   ├── useLocation.tsx
|   |   - Hook for sharing and viewing location within a chat
|   |   - Provides functions for sending and receiving location data
|   ├── useMentions.tsx
|   |   - Hook for mentioning users within a chat
|   |   - Provides functions for mentioning users and rendering their names
|   ├── usePolls.tsx
|   |   - Hook for creating and interacting with polls within a chat
|   |   - Provides functions for creating polls, voting, and viewing results
|   ├── useQuickReplies.tsx
|   |   - Hook for using quick replies within a chat
|   |   - Provides functions for saving and reusing common responses
|   ├── useSavedMessages.tsx
|   |   - Hook for saving and accessing saved messages
|   |   - Provides functions for saving and unsaving messages, as well as viewing a list of saved messages
|   ├── useScheduledMessages.tsx
|   |   - Hook for scheduling messages to be sent at a later time
|   |   - Provides functions for scheduling and canceling scheduled messages
|   └── useSecretChats.tsx
|       - Hook for creating and interacting with secret chats
|       - Provides functions for creating secret chats, setting self-destruct timers, and viewing chat history
└── views/
    ├── auth/
    |   ├── screens/
    |   |   ├── Login.tsx
    |   |   |   - Login screen
    |   |   ├── Signup.tsx
    |   |   |   - Signup screen
    |   |   └── TwoStepVerification.tsx
    |   |       - Two-step verification screen
    |   └── components/
    |       ├── LoginForm.tsx
    |       |   - Form for logging in
    |       |   - Renders an email input, password input, and login button
    |       ├── SignupForm.tsx
    |       |   - Form for signing up
    |       |   - Renders a name input, email input, password input, and signup button
    |       └── TwoStepVerificationForm.tsx
    |           - Form for completing two-step verification
    |           - Renders a verification code input and submit button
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
        |   |   - Renders a text input, file attachment button, and send button
        |   └── MessageList.tsx
        |       - Show a list of Messages
        |       - Renders a list of Message components using a FlatList
        |       - Pulls in messages via useMessages() hook
        └── screens/
            ├── Channel.tsx
            |   - Channel screen with ChannelHeader, MessageList, MessageInput
            ├── Group.tsx
            |   - Group screen with GroupHeader, MessageList, MessageInput
            ├── SecretChat.tsx
            |   - Secret chat screen with SecretChatIndicator, MessageList, MessageInput
            └── Settings.tsx
                - Settings screen with ThemeToggler, TwoStepVerificationForm, PasscodeLockForm
```