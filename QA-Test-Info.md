NOTE: In the future, we should use a QA platform of some kind.

QA:

- log in to the repo, check for pull requests
   - if the pull request doesn't have QA instructions, comment and request it

- for release candidates:

   - test the build for:

   - change relays to only our relays (so we don't pollute the public space with tests)

   - add ios npub as a contact for android

   - add 2 extra contacts (random)

   - set profile image, bio, description

   - vice versa

   - post a dm to that contact from both, it should arrive in real-time 

   - create a channel

     - it should have an image, description

     - both ios/android join channel

     - post a channel message to both

   - create an encrypted channel

     - it should have an image, description

     - invite the other device

     - post a channel message 

   - all messages arrive in real time

     - messages with images display correctly

   - when finished testing, post a message with the results, and "approve" the build