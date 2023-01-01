We need to adapt existing Nostr tooling for use in cross-platform apps because no current library or client tooling works well as-is with React Native for Android, iOS and web.

We'll reuse as much existing code as we can, primarily from:

- [nostr-tools](https://github.com/nbd-wtf/nostr-tools) for overall connection and event handling logic
  - We can't use `nostr-tools` directly because its dependency `@noble/secp256k1` [does not work as-is with React Native](https://github.com/paulmillr/noble-secp256k1/issues/31), as it expects native BigInt support missing in React Native.
    - Edit: Looks like this [may have changed](https://github.com/paulmillr/noble-secp256k1/issues/31#issuecomment-1242998169) with React Native 0.70. Investigating...
- [snort.social](https://github.com/v0l/snort.social) for working with Nostr in React via hooks and global state
  - Our main differences will be using [Zustand](https://github.com/pmndrs/zustand) for global state instead of Redux, and using inline TypeScript instead of vanilla JavaScript
- [nostream](https://github.com/Cameri/nostream) for its thorough TypeScript definitions

Later when stable, we can extract our tooling to an external npm package for other developers to use in their apps.