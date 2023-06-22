Read this document to understand how the *Arcade City App* uses data.  The  [latest version](https://github.com/ArcadeLabsInc/arcade/wiki/App-Privacy-Policy) of this document is on our github page.

To learn how we use data to operate our websites, forums, and communications, visit the [Website Privacy Policy](https://github.com/ArcadeLabsInc/arcade/wiki/Website-Privacy-Policy).

In this policy "we", "us", etc. refers to Arcade Labs, Inc. while "Arcade" refers to the app.

Security & updates
----------------------------------------------------------------------------------------------

Your app store automatically checks with us for updates, and on some devices will automaticall update the app. We have no control over your device's app updates, however, we recommend you do this to ensure you always have access to the latest security fixes. 

We track user downloads and updates using standard app store metrics.  We do not have embedded marketing or data collection in the app.  No particular person's information can be identified in the statistics we produce.

You can also update to the latest version [here](https://github.com/ArcadeLabsInc/arcade/releases).

### Encrypted Chat

The Arcade App uses NIP 112, NIP4, and an "improved NIP4 with blinded sender" to encrypt your data.   Arcade does not attempt to obscure your IP address.   The relay you are connected to will know that you are sending encrypted messages, but will not be able to encrypt them.    

Encrypted chat rooms never leak information about participants or room metadata, even to the relay.   Our optional enhanced-DM's also do not leak information to the relay.

Arcade plugins
-------------------------------------------------------------------------------------

Arcade enables third parties "webview delivered apps" to interact with your public key and data.  While we make every effort to ensure these apps work well, it's possible that they can leak your public key in association with other data they collect.   Some plugin apps may be enabled to post on your behalf.   Arcade will prompt the user for these permissions, but it's always possible that these 3rd party applications can behave in ways the user does not expect with regards to privacy.


Location
-------------------------------------------------------------------------------------

If you use an Arcade plugin, such as ride sharing, that wants to determine your location, you will be asked whether you want it to be allowed to know where you are. If you click yes to this message, then the website will be sent an approximation of where you are based on your IP address. Your IP address will not be stored by Arcade, but it may be stored by the ride-sharing plugin.


Ads
---------------------------------------------------------------------------

Certain services provided by Arcade are considered "premium services".   These include custom high speed relays, event search indexing, and other services.  These are clearly marked in the app.   As a user, you may purchase these services, or you may choose to pay for them by enabling Ads.   You should be aware that there is always a significant loss of privacy when working with advertising networks.   At no time does arcade publish your private data, private chats, or summaries of this information to advertisers.   However, it may appear that this is the case, because advertisers can use cookies, geotracking and other mechanisms to correlate user interests.   Arcade does not engage in these activities directly, and will always warn you when enabling this sort of tracking in exchange for free services.


Arc Trust Service
-----------------------------------------------------------------------------------------

The arc trust service is an api endpoint allowing the Arcade app to query for social trust scores.   All of this information is collected from public nostr events, including NIP-32 reviews.  This service does not collect any personally identifiable information, however we do collect summary information about how often it's used, where it's used and whether it's useful.  You can enable and disable this service in app settings.


How we improve Arcade
-------------------------------------------------------------------------------------------------------------

### Diagnostic reports

If Arcade crashes or freezes, it creates a report that can, optionally, be sent to us to help us diagnose and fix whatever caused the problem. This report contains technical information about your computer system and the event causing the problem. The data can't be used to identify you.

We use a 3rd party service to store these reports. You can choose whether to send us these reports. Even if you have chosen to send reports in the past, you can turn off future reports in app settings.

### Product Analytics

The app sends us anonymous reports to alert us to product problems and necessary improvements. The report only describes general use of the app, such as a general range of how much time you spend in the app, a general range of how many notes were viwed, and whether features like push notifications are switched on.  The data are not personal, and cannot be combined to identify you. You can deactivate analytics in Settings.

### Your feedback

If you write feedback for Arcade, we will use this to improve the product.

### Nightly, Dev, and Beta versions

Nightly, dev and beta versions of the Arcade app are experimental previews. They allow us to test new features so that we can find and fix errors before releasing a new version of the Arcade app. These test versions of the App may automatically send crash reports or additional analytics to Arcade so that we can identify and fix problems. A crash report can contain personal information. 

You can switch off "Automatically send usage statistics and crash reports" in settings.   The production version of the App does not have this feature.
