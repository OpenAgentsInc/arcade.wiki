(new, wip - starts focused on native flow)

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




(accurate before switch to Tamagui)

- When running `expo start`, Expo looks in `package.json` for the `main` field to use as entry point, which for us is `index.js`.
- `index.js` imports the `App` component from `src/App` and registers it with Expo via `registerRootComponent`.
  - registerRootComponent calls AppRegistry.registerComponent('main', () => App);
  - It also ensures that whether you load the app in Expo Go or in a native build, the environment is set up appropriately
- `src/App.tsx`
  - Uses a `RootStore` object for managing state
  - Sets up `RootStore` asynchronously with a `useEffect` hook when component is first mounted
  - Displays a `Loading` component while app is loading and `RootStore` is being set up
  - Renders a `PaperProvider` component wrapped around a `RootStoreProvider` component, which is in turn wrapped around a `SafeAreaProvider` component
    - `PaperProvider` component is from the `react-native-paper` library
    - `RootStoreProvider` component provides the `RootStore` object to child components
    - `SafeAreaProvider` component provides padding at the edges of the screen
  - Renders a `Navigation` component inside the `SafeAreaProvider` component, responsible for rendering the app's navigation structure
  - Has a `StatusBar` component from the `expo-status-bar` library, used to control the appearance of the device's status bar
- `src/navigation/index.tsx`
  - Imports `RootNavigator` and `UnauthedNavigator` components
  - Exports a `Navigation` component that:
    - Observes a `user` object from the `root-store`
    - Uses a `useEffect` hook to update the Nostr service with the user's public and private keys when they change in the store
    - Renders a `NavigationContainer` component with a `LinkingConfiguration` object and a `navTheme` object
    - Inside the `NavigationContainer`, renders either the `RootNavigator` or `UnauthedNavigator` component based on whether the `user` is authenticated or not
