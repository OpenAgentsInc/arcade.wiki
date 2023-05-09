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
- Home - house icon - 
  - list of messages - with channels on the left side - if ur not in any channels yo udont see anything there - plus sign you can make one - discover is where youd find channels
- World feed based on who you follow (feels like FB instagram twitter feeds) - cards of text or image
- Middle is create - plus icon
- Notifications like twitter (?)
- Profile
- Sidebar menus

## Wireframes

Source of truth (wip) is [this Figma](https://www.figma.com/file/ECKpQrD5OGTlLIJfyWJU94/Arcade-Commerce-MVP?type=design&node-id=0%3A1&t=UgwFwxp0o7SjfRyA-1).

Not final; use as inspiration. Ignore 'pinned' for now

![mvp1](https://user-images.githubusercontent.com/14167547/235786600-63922919-19e8-496b-bfff-6ad098430cfa.png)

![mvp2](https://user-images.githubusercontent.com/14167547/235787106-a7206db6-c926-40cb-8bbe-cfbaa7af1f23.png)

