# Privacy Policy — SBMD Blocker

Effective date: 27 August 2026

SBMD Blocker is a Manifest V3 Chrome extension created by SBMD / SoulBladerMD.

## Data handled by the extension

To provide content blocking and user controls, the extension may process locally:

- the URL and domain of the active or newly created tab;
- domains saved by the user in per-site profiles and popup allowlists;
- page elements and CSS selectors used for cosmetic filtering or the user-invoked element picker/zapper;
- recent user-gesture timing used to distinguish requested windows from unwanted popups;
- blocked popup URLs and local counters kept for the current session;
- settings, custom filters, enabled subscriptions and compiled filter caches.

## Storage and retention

Settings, site profiles, custom filters, subscription caches and aggregate popup counters are stored in the user's local Chrome profile. Recent popup events are stored in Chrome session storage. Data remains until the user removes it, clears extension data or uninstalls the extension. SBMD does not receive or retain a remote copy.

## Filter subscriptions

When an enabled built-in or custom filter subscription is updated, the extension makes an HTTPS request directly to that list provider with credentials omitted. The provider may receive normal connection metadata such as the user's IP address, user agent and request time. The request does not contain the user's browsing history or site profiles.

Downloaded lists are treated as data. They are parsed locally into a limited set of Manifest V3 DNR rules and safe cosmetic selectors. Remote JavaScript, scriptlets, procedural rules, executable redirects, CSS `url()`/`@import` constructs and unsupported commands are not executed.

## Sharing and sale

SBMD does not sell, rent or share browsing data and does not use it for advertising, profiling, creditworthiness or unrelated purposes. No analytics or telemetry SDK is included. No human at SBMD can access a user's browsing data.

If the user voluntarily opens the support link, the browser navigates to PayPal and PayPal's privacy policy applies. No browsing or extension data is attached to that link.

## Limited Use disclosure

The extension's use of information received from Chrome APIs is limited to providing and improving its single user-facing purpose. Such information is not transferred except as necessary to provide that purpose, comply with law, address security or abuse, or as part of a merger or acquisition permitted by policy. It is not used for personalized advertising and is not made available for human reading.

## Contact

Questions can be submitted through the Chrome Web Store support channel or at https://github.com/SoulBladerMD.

