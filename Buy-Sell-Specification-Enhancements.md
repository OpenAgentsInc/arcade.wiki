From Arkinox 5/4

Don't edit this; it was folded into the master spec so make edits there: [ArcTrade Spec](https://github.com/ArcadeLabsInc/arctrade/wiki/ArcTrade-Spec)

# Buy/Sell Specification Enhancements:

The meta channel is the root of all Arcade trading channels.

meta channel - kind 40:
```
content: json{
 name: Arcade City Exchange
 about: A decentralized currency swap
 picture: on-brand.png
}
```

Each currency pair is a meta channel message kind 42 AND a channel kind 40

currency pair listing in meta channel kind 42:
```
content: BTC/USD
tags:
 [e, meta channel kind 40 event id, relay url, "root"]
 [r, currency pair channel kind 40 event id, relay url] // r for reference
 [c, "btc", "usd"] // c for currency pair
```
currency pair channel kind 40:
```
content: json{
 name: BTC/USD,
 about: Buy and sell orders for BTC/USD,
 picture: arcade-on-brand-currency-pair.png
}
tags:
 [c, "btc", "usd"]
 [m, meta channel kind 40 event id, relay url] // m for meta. pointer back to meta channel. Not necessary but feels correct.
```

# Making a Listing

It may be confusing to think of "buys" and "sells" when really these are the same data structure - a **listing**:

example 1: listing kind 42 (sell btc for usd, AKA buy usd for btc):

```
content: json{
 type: swap 
 from: btc // I am giving this
 to: usd // I am receiving this
 amount: 120_000_000 // denominated in `from` (satoshis)
 rate: 0.000_29 // desired exchange rate denominated in `to` (dollars) per `from` (satoshis), aka, $29,000 / 100,000,000 sats.
 payment: [ "in-person", "Venmo", "PayPal", "Wire" ] // acceptable methods of receiving `to`
}
tags:
 [c, "btc", "usd"]
 [e, currency pair channel kind 40 event id, relay url, "root"]
 [g, geohash of meeting place] // only required if in-person is an accepted method. Recommended to be between 3 and 5 digits of precision: https://youtu.be/UaMzra18TD8?t=21 
```

example 2: listing kind 42 (sell usd for btc, AKA buy btc for usd):
```
content: json{
 type: swap
 from: usd 
 to: btc
 amount: 250 // denominated in `from` (dollars)
 rate: 3448 // desired exchange rate denominated in `to` (satoshis) per `from` (dollars), aka, 100,000,000sats / $29,000
 payment: [ "lightning" ] // acceptable methods of receiving `to`
}
tags:
 [c, "btc", "usd"]
 [e, currency pair channel kind 40 event id, relay url, "root"]
```

amount * rate = expected value of trade (denominated in `to`)

# Making on Offer on a Listing

To make an offer, submit a reply to a listing and send a direct message to counterparty.

offer (reply kind 42)
```
content: "offer"
tags:
 [e, currency pair channel kind 0 event id, relay url, "root"]
 [e, listing event id, relay url, "reply"]
 [p, lister pubkey, relay url]
```

offer (direct message kind 4)
```
content:
 I've made on offer on your listing:
 nevent-listing-event-id
 method: in-person // chosen method from listing's `payment` options
tags:
 [e, currency pair channel kind 0 event id, relay url]
 [e, listing event id, relay url]
 [e, reply kind 42 event id, relay url]
 [p, recipient pubkey] // NIP-04 requires this
```

When a reply kind 42 is received on a listing, it is marked as "proposed" in the UI.

To accept an offer, the lister must submit a reply to their own listing and reply to the offerer's direct message.

accept (reply kind 42)
```
content: "accepted"
tags:
 [e, currency pair channel kind 0 event id, relay url, "root"]
 [e, listing event id, relay url, "reply"]
 [e, offer event id, relay url, "accepted"]
 [p, offerer pubkey, relay url]
```

accept (direct message kind 4)
```
content:
 I've accepted your offer:
 nevent-listing-event-id
 method: in-person // confirm chosen method
 details: [content detailing where to meet, including specific place and time]
tags:
 [e, currency pair channel kind 0 event id, relay url]
 [e, listing event id, relay url]
 [e, reply kind 42 event id, relay url]
 [p, recipient pubkey] // NIP-04 requires this
```

The DMs are not formatted as JSON so they can be more human-readable in other clients.

# Privacy

To make trading more private, we can use PabloF7z's idea:
1. Generate a new keypair and encrypted-DM it to yourself.
2. Use this keypair to create a listing OR create an offer.
3. The reputation of your listing will be unknown or zero.
4. In your encrypted DM to the lister/offerer you can reveal your actual pubkey. Then they can verify your real reputation independently.

This keeps your identity out of the order book but still lets your counterparty verify you.

# Reputation

See https://github.com/nostr-protocol/nips/pull/46#issuecomment-1528483066

A reputation event is a kind 32 event in this form:

```
content: any comment or nothing
tags:
 ["rating", "trade", "+" or "-"]
 ["nonce", nonce value, proof-of-work target]
```
The amount of NIP-13 proof-of-work is the **value of the reputation assignment**. The value is represented by the proof-of-work target and validated by cross-checking with the event ID's number of leading zeroes.

The reputation of a listing is derived from NIP-32 proof-of-work `trade` assignments on the pubkey.
Possible scoring methods:

- using PoW as a signed integer, average all PoW. This creates a vector where positive is good and negative is bad, but the amount is somewhat arbitrary.
- sum positive PoW and divide by the sum of all PoW (unsigned integer). This creates a % percent rating of good feedback. This may not properly reflect the weight of higher individual PoW ratings as PoW work increases exponentially per unit increase.

# Resources

NIPs:
 - NIP-12 Generic Tag Queries
 - NIP-28 Channels
 - NIP-32 Reputation

Interesting tags used:

- `r` - reference
- `c` - currency pair (nonstandard)
- `g` - geohash