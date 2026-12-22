# DropWarden – Privacy Policy

_Last updated: 2026-12-22_

DropWarden has no analytics, no tracking and no ads. The free extension needs no account and sends nothing to the developer. DropWarden Pro is different: it uses a license server and an account (email address and password), described below. We do not sell personal data.

## Stored on your device
The extension keeps the following in the browser's extension storage (`storage.local`): settings, game queue, cached game lists, drop progress, statistics, claim history and your Discord webhook URL if you set one. With Pro it also keeps your license key, plan, account email, sign-in token and a random device identifier. Your password is not stored by the extension. Uninstalling the extension deletes this storage.

The extension also sets two playback preferences (volume and muted state) in the local storage of the streaming site.

## What the extension reads
Pages on `twitch.tv` and `kick.com`, to find live streams with drops, read drop progress and click claim buttons. It does not read or send your Twitch or Kick passwords, cookies, tokens or messages.

## What is sent from your device
Without a license key, the extension sends nothing to the DropWarden license server.

With DropWarden Pro, the extension sends to the license server, over HTTPS:

- when you activate: license key, account email, password and device identifier;
- about once a day to check the license: license key, sign-in token (which contains your email) and device identifier;
- when you manage a subscription: license key, sign-in token and device identifier;
- when you remove the license: license key and device identifier.

Discord webhook (Pro, off unless you enter a URL): each time a drop or channel points are claimed, a message with the platform and the claimed item's name is sent to your webhook URL. Discord receives it, the developer does not.

## Stored by the license server
The server runs on Cloudflare.

| Data | Details | How long |
| --- | --- | --- |
| Password | Never stored in clear text: salted hash (PBKDF2 with SHA-512, 100,000 iterations, random 16-byte salt), creation date and an account identifier used to invalidate sign-ins | No expiry |
| Email address | Purchase email received from Stripe, and account email linked to the license key | No expiry |
| License | License key, plan, expiry date, Stripe customer, subscription, payment and invoice identifiers, cancellation, refund and dispute status | No expiry |
| Device identifier | For a license key not yet linked to an account | Deleted 90 days after the last successful check, or when you remove the license |
| IP addresses | Kept with the account to limit password guessing: up to 20 addresses that signed in successfully, and addresses with failed or blocked attempts with their attempt count and times | Successful addresses: no expiry. Others: removed at the next sign-in attempt on the account made more than 24 hours after their last attempt, otherwise kept |
| Purchase confirmation | Link between the Stripe checkout session and the license key | 30 days |
| Payment processing data | Stripe event identifiers; end date of a subscription received before the license exists | 4 days and 7 days |

The IP address is also used to limit the number of requests to the server. Sign-in tokens are not stored on the server; they expire after 30 days and can be renewed up to 90 days. The server code keeps no access log; when an unexpected error occurs it writes the error message to the server log. Cloudflare, as host, processes every request, including its IP address.

## Payments
Payments and subscription management take place on pages hosted by Stripe. DropWarden never receives your card details. The server receives from Stripe your purchase email, identifiers and the status of the payment or subscription. Stripe handles the data you give it under its own privacy policy.

## Deleting your data
There is no self-service account deletion. Removing the license in the extension clears it from your device but does not delete the account. You can send a deletion request to [contact.dropwarden@gmail.com](mailto:contact.dropwarden@gmail.com). The server can delete an account (password hash, sign-in protection data and IP addresses) and unlink a license key from it by manual administrator action. It has no built-in function to delete the license record, which holds the purchase email and Stripe identifiers.

## Permissions
- `tabs`: open, reuse, mute and close the tabs used for farming.
- `storage`: keep your settings and statistics locally.
- `alarms`: run a check every minute to keep the farm going.
- `notifications`: optionally tell you when a drop is claimed.
- Host access to `twitch.tv` and `kick.com`: required to automate those two sites.

## Contact
Tohmaar – [contact.dropwarden@gmail.com](mailto:contact.dropwarden@gmail.com) – https://github.com/Tohmaar/DropWarden-issues/issues

DropWarden is an independent project, not affiliated with or endorsed by Twitch or Kick.
