(wip - native)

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
  - It checks whether a user is authed via `useAuthed() and returns either the AuthedNavigator or UnauthedNavigator
- `packages/app/features/user/useAuthed.ts`
  - Checks for the presence of privateKey and publicKey in the app's store and returns whether or not they are present. If they are not present, the hook checks local storage for the keys and, if they are found, adds them to the store.
