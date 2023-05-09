Here we specify our minimum viable product (MVP).

## Summary

The Arcade MVP is a mobile app (Android & iOS) enabling users to:
- View orderbook and post trades via the [Arcade Trading Spec](https://github.com/ArcadeLabsInc/arcade/wiki/Arcade-Trading-Spec)
- Create, join, leave, & share chat channels
- Send encrypted direct messages

## Nostr integration

It is a Nostr client which implements:
- [NIP-04](https://github.com/nostr-protocol/nips/blob/master/04.md) - Encrypted direct messages
- [NIP-06](https://github.com/nostr-protocol/nips/blob/master/06.md) - Authentication
- [NIP-19](https://github.com/nostr-protocol/nips/blob/master/19.md) - Login keys via `nsec`
- [NIP-28](https://github.com/nostr-protocol/nips/blob/master/28.md) - Public chat channels
- [NIP-33](https://github.com/nostr-protocol/nips/blob/master/33.md) - Parameterized replaceable events

## Tech stack
- React Native via Expo
- No backend except Nostr relays/L2s
- State: Zustand

## Post-MVP Buildout
- [NIP-15](https://github.com/nostr-protocol/nips/blob/master/15.md) - Marketplaces
- [NIP-12](https://github.com/nostr-protocol/nips/blob/master/12.md) - Geohashed posts
- [NIP-32](https://github.com/nostr-protocol/nips/pull/46) - Reputation
- Allow multiple logins/identities

## Navigation & Screens
# Arcade Screens

## Onboarding UX
- SplashScreen
- HomeScreen
- CreateAccountScreen
- Desired Topics
- LoginScreen
- ForgotPasswordScreen

## HomePageScreen
- SideBar
- MessagesButton
  - **MessagesScreen**:
    - "Message" Header
    - NewMessageButton
    - SearchMessagesField
    - MyOrdersButton
      - **MyOrdersScreen**: 
        - BackButton
        -"My Orders" Header
         -List of orders that when clicked open the Chat with individuals in active orders.
    - ChatList (click to open chat, hold to edit Chatlist by removing chats)
    
- DiscoverButton
  - **DiscoverScreen**: 
     - "Discover" Header
     - List of DiscoveryWidgets
     - LocalRadar
     - Channel Search
     - Listings
- ChannelBubbleList
  - **ChannelBarSideScreen**:
    - Banner
    - Name of Guild/Channel
    - Three Dots Button (Opens opens a menu from the button up to ⅔ of the screen)
      - **ThreeDotsScreen**:
         - Invite Button
         - Notification Settings Button
         - Mark as Read
         - Leave Server
         - AllowMessageRequests Toggle
         - AllowDMs Toggle
    - Invite Button
    - ThreadList
    - **ThreadScreen**:
       - Back Button to ChannelBarSideScreen
       - Name of Thread
       - Search Field
       - Active Users Button (Opens side bar on the right side of the screen)
        -**ActiveUsersSideBar**:
         - Name of Thread
         - Description of thread
         - PinnedButton
         - NotificationButton with Mute Options
         - SettingsButton
         - Channel Settings
         - Admin List
         - Moderator List
         - Online List
    - Live Chat Feed
    - "+" PlusButton (Opens opens a menu from the button up to 1/3 of the screen)
      - **PlusButtonScreen**:
        - "X" Button to close menu
        - Zap Button
        - Input Field
        - Emoji Button
        - Commands Button
          - **CommandScreen**:
            - The card grows vertically to show a few commands one can scroll through (/advice, /offer, /request)
    - Keyboard
    - Camera Button
    - Images from phone to post
    - Zaps Button
       - **Zaps Menu**: 
         - Zap Community
         - Zap Community Member
         - Zap for a Membership
    - Input Field
    - Emoji Button

- CreateChannelBubble
      - Guild/ChannelCreationScreen (Like Discord’s "Servers")
## ListingsScreen
- Location Drop-Down with Saved Location
- Currency Drop-Down with Save Currency
- Search Field
- CreateButton (A "+" at the bottom center of the screen)
- FilterButton

### CreateListingScreen
- Buy/Sell Toggle
- Floating/Fixed Toggle
- Select Menu 1
- Select Menu 2
- Applicable Rate Displayed
- Fixed/Range Amount Toggle
- Amount Input Field
- Currency Dropdown Menu
- Payment Type Dropdown
- Payment Method Dropdown
- Hours Info
- 24 Hour Access Toggle
- Workdays Only Toggle
- Location Dropdown
- Payment Window
- BTC Confirmations Dropdown
- Listing Description Subheader
- Title Input Field
- Description Input Field
- CreateListingButton

### FilterListingScreen
- Currency Dropdown
- Amount Field
- Payment Type Dropdown
- Payment Method Dropdown
- FindOffersButton

## Manage Orders
- List of Orders
- Filter by Status Buttons
- Custom Buyers Message
- Fulfillment
  - _(Someone who has completed a trade on another platform should fill this UX)_

## Channels


## NavigationBar
- HomePage
  - Feed
  - "Arcade" Header
  - Make a Post Button
  - Search Button
  - Card Feed of recommended, following, and chosen amount of ads the user is paid to see
- Create
- Notifications
- Active Orders

## Profile
- Name as Header
- Dropdown of accounts
- Make a Post Button
- Sandwich Button (Opens a menu from the button up to ⅔ of the screen)
  - Settings & Privacy
  - Payments & Zaps
  - Relays
  - Your Activity
  - Saved
  - Orders
  - Help / Report
  - Emails
- Banner
- Image
- Stats (Reputation, Guilds, Badges)
- Edit Description Button
- Name, Website, Timezone, About
- Share Profile Button
- Stories Slider
- Tabs to view Image Content or Text Content

## Wireframes

Source of truth (wip) is [this Figma](https://www.figma.com/file/ECKpQrD5OGTlLIJfyWJU94/Arcade-Commerce-MVP?type=design&node-id=0%3A1&t=UgwFwxp0o7SjfRyA-1).

Not final; use as inspiration. Ignore 'pinned' for now

![mvp1](https://user-images.githubusercontent.com/14167547/235786600-63922919-19e8-496b-bfff-6ad098430cfa.png)

![mvp2](https://user-images.githubusercontent.com/14167547/235787106-a7206db6-c926-40cb-8bbe-cfbaa7af1f23.png)

