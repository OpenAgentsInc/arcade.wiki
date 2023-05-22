## ArcTrade, a lightweight Nostr trading protocol

This specification describes ArcTrade, a simple protocol for trading products, services or assets on decentralized networks. It facilitates peer-to-peer transactions between users without centralized orderbooks, wallets, or intermediaries.

ArcTrade enables users to connect to topic-based channels, post buy/sell offers, and engage in secure, reputation-based trading with other users. Privacy and reputation management features ensure that users can trade at their desired level of anonymity while building trust within the community.

By combining Nostr's flexible primitives with a choose-your-own-relay model, ArcTrade enables a wide range of trading relationships from fully anonymous to verified based on user preferences.

ArcTrade facilitates the exchange of both digital assets like bitcoin and real-world assets like fiat currency or goods. It offers direct on-ramps and off-ramps between decentralized and traditional finance without reliance on any centralized party.

### Basic Concepts
- Channels - Topic-based messaging groups. Users join channels focused on currencies they want to trade, like #btc-usd.
- Identities - Each user has a unique identity represented by a public key. Users can have multiple identities for varying levels of privacy.
- Offers - Buy and sell offers posted to channels contain details on the amount, price, and payment methods. Offers are encrypted to selected recipients.
- Reputation - Calculated based on transaction history and ratings from other users. Displayed next to offers to indicate counterparty risk.
- Payments - Users arrange payments outside of the protocol once an offer is accepted. Many options are supported like on-chain, bank transfer, payment apps, and in-person.

### How it Works
1. Users select channels to join based on their trading interests
2. Buyers and sellers post offers to the channel stipulating their terms
3. Interested parties accept offers and arrange payment details privately
4. Payments are made off-protocol according to the terms of the accepted offer
5. Users leave ratings and reviews on completed trades to build reputation

The ArcTrade protocol facilitates discovering counterparties, coordinating offers, and enabling trustless payments. By leveraging Nostr, the protocol enables a decentralized marketplace for trading digital and real-world assets.

ArcTrade achieves secure and private trading through identity, encryption, and reputation systems. It tackles the challenges of counterparty risk and transacting anonymously by giving users control over their data and facilitating the building of trust through interactions and verifications. The open nature of the protocol allows for integrating various on-chain, off-chain, and layer 2 scaling solutions for payments.

ArcTrade represents the first stepping stone in developing an expansive, decentralized marketplace for all types of exchange. The initial implementation focuses on over-the-counter style trading but can be built upon to include more advanced features like orderbooks, auctions, and arbitration.


### Basic UX

#### Login/Signup

- Login via one of:
  - [NIP-06](https://github.com/nostr-protocol/nips/blob/master/06.md) private key
  - [NIP-07](https://github.com/nostr-protocol/nips/blob/master/07.md) web wallet
  - [NIP-46](https://github.com/nostr-protocol/nips/blob/master/46.md) Nostr Connect


#### Select a channel 

- Clients automatically connect to available NIP-28 channels on ArcTrade relays. These channels contain topic-based discussions for various currency trading pairs, e.g. #btc-usd.

- Clients query relays to fetch a list of available channels along with channel metadata (name, about,  picture) as well as trade-related metadata (currency pair, payment methods, location tags).

- User selects currency pairs they are interested in trading. Their preferences are cached locally and optionally published to their profile.

- For each selected currency pair, the client subscribes to the corresponding channel to receive a feed of proposed buy and sell offers from other users. The relay filters this feed based on the user's stated currency pair and payment method preferences. 

- Example NIP-28 channel metadata:

```json
{
 "name": "BTC/USD",
 "about": "Buy and sell orders for BTC/USD.",  
 "picture": "https://example.com/btc-usd.png",
 "currency_pair": "btc/usd", 
 "payment_methods": ["paypal", "venmo", "cash"],
 "locations": ["US", "GB"] 
}
```

- Clients may choose to cache additional channel metadata to enable more advanced filtering and search.

#### Post a "Sell Offer"

- Enter the amount in (Bitcoin or Currency)
   - Enter the exchange rate
   	 - Suggested exchange rate is supplied by the client
   		 - Looks up feed of existing buyers from the channel and the rates they are willing to buy, proposes the highest amount available.  
   		 - Looks up the current exchange rate from popular public API's.   
   		 - If the highest bidder is more than 2% deviant from the current exchange, uses 2% (configurable) spread instead
   - Enter the preferred payment methods (defaults to user-selected defaults)
   	 - Paypal, venmo, cash-deposit, cashapp, in-person are presented. Appropriate details are requested for each app. No need to validate at this right now. Better UX can be built around payment methods over time.
- Message is posted to the channel and timestamped with current GMT time synced from NIST.   
- JSON Structure of a "sell bitcoin offer" message is as follows:
```
{
    "type": "swap",
    "from": "btc",
    "to": "usd",
    "amount": 1.2
    "rate": 29,000,
    "country": "us",
    "region": "ny",
    "city": "new york",
    "payment": {
        "type": "in-person",
        "details": [arbitrary text describing more info on payment]
    }
}
```
#### Post a "Buy Offer"

- Similar workflow as selling bitcoin, except you're posting the message as a "buyer".
- Still a "swap" (currency for currency)
- Example:
```
{
    "from": "usd",
    "to": "btc",
    "amount": 0.3,
    "rate": 28,000,
    "payment": {
        "type": "cash-deposit",
        "details": "within 24 hours or sale will be cancelled"
    }
}
```
#### Browse Offers

- Buys and sells are aggregated as a simple list, ordered by best price, and filtered by the user's criteria
-  Reputation is shown alongside the offers
- For example:

  | Bids                            | Offers                              |
  |---------------------------------|-------------------------------------|
  | 1 B @ $28,000, 100% rep (US)    | 0.35 B @ $30,000, 90% rep (US)      |
  | 0.1 B @ $27,900, 95% rep (US)   | 1.35 B @ $30,100, 95% rep (GB)      |

- Users can click on any bid or offer, and accept the offer, selecting the payment method that they prefer.

- Acceptance causes a message to get sent to the counterparty, and a message posted to the channel saying it's **proposed**
- Bids/Offers that have been **proposed** are marked as yellow or some distinctive color.
- If your client receives an **proposed** order, you are shown the reputation of the requestor, as well as the number of orders they have done. The user can then **accept** the order.
- Bids/Offers that have been **accepted** are removed from active display, but can be viewed separately (completed deals) and can still be used for pricing if no newer data is available, for example.

```mermaid
graph LR
A(Client Bid) -- NIP28 --> B((Relay)) --> D(Aggregate)
C(Client Offer) -- NIP28 --> B
D(Aggregate) --> E[Order Table]
```

#### Accepted Bids & Offers

Accepted orders are shown in a special section called "Accepted Orders"

- This must be highlighted in a way that the user knows that action has to be taken
- Users are given the ability to chat directly with the person who wants to make the deal
- An **escrow service** can be used to complete the deal 
   - Escrow services follow a similar protocol, accepting payment in fiat, and approving the **transfer of bitcoin** with reduced risk
   - Escrow services also have reputation, the number of completed deals
   - Escrow services may choose to have public facing websites, appropriate legal status as needed, or not
   - This is likely a "version 2" feature for now.

#### Rejecting or Finalizing Orders

- Users who fail to complete the sale can "reject" the order. Users are given the option to rate the counterparty at this time.
- Users who complete the sale can "finalize" the order. Users are given the option to rate the counterparty at this time.

## Settings

 - user makes a number of SETTINGS
    - examples include, payment preferences, currencies, lightning address, bitcoin address
    - encrypted with the user's public key
    - published to the user's relays ENCRYPTED as a REPLACE event
    - tagged as settings (somehow need NIP help here)
    - loaded at startup if not already present and cached in the browser or in the app's local storage
    - TIMESTAMPED and SEQUENCED (both).   
    - for now, just use the latest timestamp.   we can assume GMT is good enough for now.   the sequence can be used to resolve race conditions if the timestamps are too close (tbd)
    - we should assume the user has a good time source
    - this won't affect the app much
    - allows sync between app installs, web clients

## Trading Protocol Integration

- **TODO: Make sure kind42 content fields are string**
- **TODO: Specify content goes in `x` tags**

The meta channel is the root of all Arcade trading channels.

**Meta channel - kind 40:**

```
content: json{
 name: ArcTrade Exchange
 about: A decentralized currency swap
 picture: on-brand.png
}
```

Each currency pair is a meta channel message kind 42 AND a channel kind 40

**Currency pair listing in meta channel kind 42:**

```
content: BTC/USD
tags:
 [e, meta channel kind 40 event id, relay url, "root"]
 [r, currency pair channel kind 40 event id, relay url] // r for reference
 [c, "btc", "usd"] // c for currency pair
```

**Currency pair channel kind 40:**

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

## Making a Listing

It may be confusing to think of "buys" and "sells" when really these are the same data structure - a **listing**:

**Example 1: listing kind 42 (sell btc for usd, AKA buy usd for btc):**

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

**Example 2: listing kind 42 (sell usd for btc, AKA buy btc for usd):**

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

Amount * rate = expected value of trade (denominated in `to`)

## Making an Offer on a Listing

To make an offer, submit a reply to a listing and send a direct message to the counterparty.

**Offer (reply kind 42)**

```
content: "offer"
tags:
 [e, currency pair channel kind 0 event id, relay url, "root"]
 [e, listing event id, relay url, "reply"]
 [p, lister pubkey, relay url]
```

**Offer (direct message kind 4)**

```
content:
 I've made an offer on your listing:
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

**Accept (reply kind 42)**

```
content: "accepted"
tags:
 [e, currency pair channel kind 0 event id, relay url, "root"]
 [e, listing event id, relay url, "reply"]
 [e, offer event id, relay url, "accepted"]
 [p, offerer pubkey, relay url]
```

**Accept (direct message kind 4)**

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

## Privacy

To make trading more private, we can use PabloF7z's idea:

1. Generate a new keypair and encrypted-DM it to yourself.
2. Use this keypair to create a listing OR create an offer.
3. The reputation of your listing will be unknown or zero.
4. In your encrypted DM to the lister/offerer you can reveal your actual pubkey. Then they can verify your real reputation independently.

This keeps your identity out of the order book but still lets your counterparty verify you.

## Reputation 

(tbd: this needs work)

See https://github.com/nostr-protocol/nips/pull/46#issuecomment-1528483066

A reputation event is a NIP33, kind 33344 event in this form:

```
kind: 33344
tags:
 [["d", "arctrade-<pubkey>"]]
content:
 {"score": <number between 0 and 1>}
```
Use the supported_nips field to learn if the relay supports NIP33.  We will use NIP33 for app-specific settings as well.


Scoring method:
```
reputation(ent) = sum(1/(distance(self, rater)**2) * score(rater, ent)) * sum(distance(self, rater)))
```

This requires that we maintain a download of the social graph.   But I see no good way of building a social app without that.   Will write up what that means in detail

- 
## Resources

NIPs:

- NIP-12 Generic Tag Queries
- NIP-28 Channels
- NIP-32 Reputation

Interesting NIP-12 tags used:

- `r` - reference
- `c` - currency pair (nonstandard)
- `g` - geohash
- `x` - ArcTrade exchange