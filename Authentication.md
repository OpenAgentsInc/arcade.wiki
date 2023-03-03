Let's think about how users should log in.

We should avoid centralized collection of user data. That means:

* No passwords
* No collecting email or phone numbers
 
Nostr authentication is handled by public/private keys via [NIP-06](https://github.com/nostr-protocol/nips/blob/master/06.md). Basically, holding a private key means you provably own the public key and any events associated with it.

Right now, most Nostr clients ask users to enter their private key. Given most Nostr clients are in alpha/beta status with no security testing, that is a recipe for leaked keys en masse.

If we can avoid it, **WE DON'T WANT TO ASK USERS FOR THEIR PRIVATE KEY.**

Some combination of delegated event signing via [NIP-26](https://github.com/nostr-protocol/nips/blob/master/26.md) and recent [discussion around revocable 'hot' keys](https://github.com/nostr-protocol/nips/issues/116) may provide a better answer.

In the short term, we want the simplest path to a usable app while avoiding security no-nos like handling private keys of established identities.

For now we will not allow entering private keys to log in. A new keypair will be generated for each user with keys saved to local encrypted device storage (via Expo's [SecureStore](https://docs.expo.dev/versions/latest/sdk/securestore/)). 

After that we can add auth features in this order:
- [x] Back up your keys (npub/nsec)
- [x] Import your backup key (This will be an nsec key so conceivably would allow users to import nsec's generated elsewhere. So will need to display a warning that importing keys from other apps is not recommended.)
- [x] [Nostr Connect](https://github.com/nostr-connect/connect#-for-wallet-developers)
- [x] Delegated signing ([NIP-26](https://github.com/nostr-protocol/nips/blob/master/26.md))
- [ ] Linking other identities via NIP-26 or similar
- [ ] Later when we [re-add web support](https://github.com/ArcadeLabsInc/arc#web-support): Support for web extension wallets like nos2x and Alby

## App/API Authentication Handshake
1. In Arc app, user generates new NIP-06 keypair or enters backup nsec
2. App will request a nonce from the API via POST /nonce, passing in pubkey and device_name
3. Route::post('/nonce', [LoginController::class, 'nonce']);
4. LoginController@nonce creates nonce, saves to nonces table with timestamps and pubkey and device_name, returns it to the app
5. App signs a proof with that nonce
6. App sends a POST to /login with pubkey, device_name, nonce, proof
7. Route::get('/login', [LoginController::class, 'apiLogin'];
8. LoginController@apiLogin validates expecting pubkey, device_name, nonce, proof, checks to ensure the proof includes the nonce signed by the key associated with the pubkey, and checks if the current time is within ~3 seconds of the creation of the nonce (looking up the created_at of that nonce in the nonces table), and that pubkey/device_name match
9. Assuming validation succeeds, LoginController creates the api token and returns it to the app
10. App saves it in securestore and relevant app store context and uses it for every API request
11. When app logs out, that token is deleted from app's store and securestorage