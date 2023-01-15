Currently most Nostr clients connect directly to relays and retrieve one message at a time, but that's not the only possible architecture and probably not ideal for a large chat+social app at scale.

This diagram envisions using [ndxstr](https://github.com/ArcadeLabsInc/ndxstr), a layer-two Nostr indexer node, and an API service specific to Arc.

![arch](https://user-images.githubusercontent.com/14167547/212553075-edfc99cd-2a4e-48a0-9a4a-e618eee0b34a.png)

Original tweet [here](https://twitter.com/TheArcApp/status/1614379328942252032)