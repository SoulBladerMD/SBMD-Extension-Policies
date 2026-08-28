# Privacy Policy — SBMD Mail Notifier for ABV.bg

Effective date: 27 August 2026

SBMD Mail Notifier for ABV.bg is an independent Chrome extension created by SBMD / SoulBladerMD. It is not affiliated with, endorsed by, or supported by ABV.bg or Net Info.

## Data handled by the extension

The extension handles the following data only to provide mailbox monitoring and login features requested by the user:

- ABV.bg e-mail addresses configured by the user;
- ABV.bg passwords configured for auto-login;
- mailbox folder names and unread counters visible on ABV.bg pages;
- extension settings, last-check state and optional notification preferences.

The extension does not read or store e-mail message bodies or attachments.

## Credential security

Saved passwords are encrypted locally with AES-256-GCM. The encryption key is derived from a user-provided master password using PBKDF2-SHA-256 with a random salt. The master password is not stored. The derived key is kept only in Chrome session storage and is cleared when the Chrome session ends.

Legacy Base64 credential records from older unpacked versions are used only for one-time migration into the encrypted Vault. New credentials cannot be saved without the Vault.

During a requested login or mailbox check, the password is decrypted briefly inside the trusted extension service worker and supplied only to a tagged `passport.abv.bg` login page for the matching account. Chrome then submits it to ABV.bg. Credentials are never sent to SBMD or to a developer-operated server.

## Storage and retention

Data is stored in the user's local Chrome profile using `chrome.storage.local` and `chrome.storage.session`. It remains until the user removes an account, resets the Vault, clears extension data, or uninstalls the extension. SBMD has no remote copy and cannot recover a forgotten master password.

## Sharing and sale

SBMD does not sell, rent, share or use user data for advertising, profiling, creditworthiness, or unrelated purposes. No analytics or telemetry service is included. No human at SBMD has access to user mailbox data.

ABV.bg receives login and normal web requests when the extension performs the feature requested by the user. ABV.bg's own privacy policy applies to that service.

If the user voluntarily opens the support link, the browser navigates to PayPal and PayPal's privacy policy applies. No extension data is attached to that link.

## Limited Use disclosure

The extension's use of information received from Chrome APIs is limited to providing and improving its single user-facing purpose. Such information is not transferred except as necessary to provide that purpose, comply with law, address security or abuse, or as part of a merger or acquisition permitted by policy. It is not used for personalized advertising and is not made available for human reading.

## Contact

Questions can be submitted through the Chrome Web Store support channel or at https://github.com/SoulBladerMD.

