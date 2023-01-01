wip

- User opens mobile app or homepage of the web app
  - If user keypair is found in device storage, skip to Channels view
  - If new user (no keypair), user sees HomeScreen with 'Get started' button
- Clicking 'Get started' creates a keypair, connects to relays, fetches channels and initial messages, then shows Channels view
- Display list of channels