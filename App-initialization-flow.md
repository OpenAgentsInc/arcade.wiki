# new tamagui-expo flow
- `yarn start` looks in default entry file `index.js`
- `index.js` imports the `App` component from `./src/App` and registers it with Expo via `registerRootComponent`.
- `src/App.tsx` loads fonts and returns NativeNavigation wrapped in tamagui Provider
  - `lib/tamagui/index.tsx` has the TamaguiProvider with defaultTheme dark and StatusBar
- `src/navigation/index.tsx` exports NativeNavigation which, based on `useAuthed()`, returns UnauthedNavigator or AuthedNavigator
- `src/navigation/AuthedNavigator.tsx` starts on `FirstLoadScreen` which waits for initial events to load and resets to TabNavigator when done
  - The event subscriptions themselves are set up in `lib/nostr/relaypool/useRelayPool.ts`


# native flow of tamagui/solito monorepo - deprecated:

- Running `yarn native` calls `yarn start` in the Expo project in `apps/expo`
- That calls `expo start` which looks in `package.json` for the `main` field to use as entry point, which  is `index.js`
- `index.js` imports the `App` component from `./App` and registers it with Expo via `registerRootComponent`.
- `App.tsx`:
  - imports `text-encoding-polyfill` needed for `nostr-tools` to work on mobile
  - calls the `useCachedResources()` hook which sets up fonts and hides the splash screen when ready
  - calls the `useExpoUpdates()` hook which checks Expo servers for over-the-air updates; currently every 3 seconds - will need to change that soon
  - Returns the main Tamagui provider component, which wraps the StatusBar and the NativeNavigation component
- `packages/app/provider/index.tsx` contains the Tamagui providers and NavigationProvider with NavigationContainer & linking
- `packages/app/navigation/native/index.tsx` contains NativeNavigation
  - It checks whether a user is authed via `useAuthed()` and returns either the AuthedNavigator or UnauthedNavigator
- `packages/app/features/user/useAuthed.ts`
  - Checks for the presence of privateKey and publicKey in the app's store and returns whether or not they are present. If they are not present, the hook checks local storage for the keys and, if they are found, adds them to the store.
  - Also the first time we call `useStore`, so it creates the store
- `packages/app/stores/index.ts` sets up the Zustand store
  - `nostr: new Nostr()`
  - Creates other stores: auth, chat, database, relay (deprecated), ui
- `packages/app/lib/nostr/Nostr.ts` defines the Nostr class
  - In the constructor, creates a `RelayPool` from `nostr-relaypool` and connects to initial relays
- `packages/app/navigation/native/unauthed-navigator.tsx` contains the UnauthedNavigator
  - HomeScreen
  - CreateAccountScreen
  - LoginScreen
- `packages/app/navigation/native/authed-navigator.tsx` contains the AuthedNavigator
  - ChatNavigator
    - ChannelsScreen
    - ChannelScreen
  - SettingsScreen
