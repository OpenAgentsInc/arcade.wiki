* When running `expo start`, Expo looks in `package.json` for the `main` field to use as entry point, which for us is `index.js`.
* `index.js` imports the `App` component from `src/App` and registers it with Expo via `registerRootComponent`.
  * registerRootComponent calls AppRegistry.registerComponent('main', () => App);
  * It also ensures that whether you load the app in Expo Go or in a native build, the environment is set up appropriately