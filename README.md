# Bar Compass — Privacy Policy

_Effective date: 2026-06-09_

Bar Compass ("the app," "we") respects your privacy. This policy explains what data the app accesses and what we do with it. In short: **we don't collect or store anything personal about you unless you opt in.**

## What the app accesses

**Your device's location** — coordinates (latitude/longitude) and compass heading. The app needs this to:
- Calculate which nearby bar or brewery is closest to you
- Rotate the on-screen arrow to point at it
- Share your live location with friends you've explicitly added to a group (optional)

Location data is read on your device in real time. It is **never stored on your device** beyond the current session, and **never associated with any identifier that could identify you**.

## What we send to our servers

When you search for a bar, your **approximate coordinates** (rounded to ~110m precision) are sent to our backend so we can ask Google Places for nearby bars and breweries.

- We do **not** send your exact location. The rounded value can locate you to a city block but not your address.
- We do **not** send any device ID, advertising ID, name, email, or other identifier.
- We do **not** log or store the coordinates we receive. They are used only to fetch results and then discarded.

The only thing we cache server-side is the **list of public bars and breweries** in a given neighborhood (so we don't have to ask Google for the same neighborhood twice within 24 hours). That cache contains no information about you.

## What we send to Google

Bar Compass uses the Google Places API to find nearby venues. Google receives the rounded coordinates from our backend (not from your device directly). Google's use of this data is governed by Google's privacy policy: https://policies.google.com/privacy

## Optional analytics (off by default)

On first launch, Bar Compass asks whether to send **anonymous usage stats**. The default is **off**. If you opt in, the app sends events that describe *shape of behavior*, not *content*:

- App launched
- Location permission granted / denied
- Search started / succeeded / returned no results / errored
- Open-in-Maps tapped
- Settings opened
- Consent toggle changed
- Check-in created / cheered / deleted
- Group created / joined / left / meet-up set

Each event includes only generic context (platform = iOS or Android, whether the venue was a bar or brewery, a distance *bucket* like "walkable" vs "ride" — never the actual distance). **No coordinates, no venue names, no device IDs, no account IDs** are ever sent. The app's analytics layer has an allow-list of property keys; anything not on the list is dropped before send.

You can change your choice any time in **Settings** (tap MENU in the top-right). When the toggle is off, **no events are dispatched at all** — the analytics call site short-circuits before any network activity.

We use [PostHog](https://posthog.com) as our analytics provider when this is enabled. Their privacy policy: https://posthog.com/privacy

## Crash reports

When Bar Compass crashes, we send the **error stack and basic device info** (OS version, app version, device model — never the device's name or identifier) to [Sentry](https://sentry.io) so we can fix the bug. URLs in crash reports are scrubbed of any numeric sequences that could look like coordinates before they leave your device.

Crash reports are sent regardless of the analytics opt-in because they don't describe behavior — they describe code that broke. They contain no location data, no venue names, and no account information.

Sentry's privacy policy: https://sentry.io/privacy/

## Anonymous accounts

For check-ins and group mode (optional features), Bar Compass creates an **anonymous device account**. We:

- Generate a random UUID on your phone the first time you use a v2 feature.
- Hash it (SHA-256, plus a per-app salt baked into the bundle).
- Send only the **hash** to our server. The raw UUID never leaves your device.

The server stores the hash and uses it to recognize the same device across launches. There is no email, no password, no phone number, no advertising ID, no link to any other identity.

You can pick a **handle** (e.g. `wandering_ale`) so friends can recognize you in groups. The handle is the only thing visible to other users. You can change or clear it any time.

You can **delete your account** from the ME tab → DELETE ACCOUNT. This wipes your handle, check-ins, group memberships, and uploaded photos.

## Check-ins

When you tap **CHECK IN HERE**, the app sends to our server:

- The bar's public Google Places ID, name, and coordinates (so we can show it back to you later).
- Your one-line comment, if you wrote one.
- The photo, if you attached one.
- The timestamp.

Your check-in history is **private by default** — visible only to you. We never use it to build a profile across other apps.

## Group mode

When you join a group, the app opens a websocket and streams your **live coordinates** to the other group members for the life of the group (up to 4 hours, or until you leave).

- Live positions are held **in memory only** on our edge servers — **never written to our database.**
- When the group expires or every member leaves, all live position data is gone.
- The only group data we persist is membership (which user joined which group) and the chosen meet-up bar (so the meet-up survives a reconnect).

If you want to stop sharing immediately, tap **LEAVE** on the group room. The websocket closes and we drop you from the live broadcast.

## Photo storage

Photos you attach to check-ins are stored encrypted at rest on Cloudflare R2. Only you can fetch your own photos (the read endpoint requires your bearer token and verifies ownership against the database).

When you delete an account or a check-in, the photo is queued for hard-delete by a cron sweep within 30 days.

## What we do NOT collect

- We do **not** use advertising IDs.
- We do **not** sell or share data with anyone.
- We do **not** require accounts, sign-in, or any personal information.
- We do **not** use cookies.
- We do **not** track you across other apps or websites.

## Children

Bar Compass is intended for adults of legal drinking age in their jurisdiction. We do not knowingly collect any information from children.

## Third-party services

- **Google Places API** — provides bar and brewery location data. https://policies.google.com/privacy
- **Cloudflare** — hosts our backend, including Workers, KV (caches), D1 (anonymous accounts), R2 (photos), and Durable Objects (live group rooms). Cloudflare may log basic request metadata (IP addresses, timestamps) for security purposes. https://www.cloudflare.com/privacypolicy/
- **PostHog** — anonymous analytics provider, only when you have opted in. https://posthog.com/privacy
- **Sentry** — crash reporting. https://sentry.io/privacy/
- **Apple App Store / Google Play Store** — may collect data per their own policies when you download the app.

## Changes to this policy

If we materially change this policy, we'll update the effective date above and note the change in the app's release notes.

## Contact

Questions? Email: **seangartley@gmail.com**
