---
title: "Build and Release"
updated: 2026-12-08
status: draft
tags: [tech-stack, eas, android, play-store]
---

# Build and Release

How RideDemo goes from Expo Go on my phone to an installable Android build. It is also a **rehearsal for publishing the real app on Google Play**.

---

## Three ways to run the app

| | Expo Go | Development build | Production build |
|---|---|---|---|
| What it is | Expo's prebuilt app from the Play Store | My own app binary + `expo-dev-client` | The release binary |
| Native modules | only the ones Expo Go bundles | anything | anything |
| Background location | **no** | yes | yes |
| My own Maps key, package name, icon | no | yes | yes |
| Built with | nothing to build | `eas build --profile development` | `eas build --profile production` |
| Output | — | APK (sideload) | **AAB** (Play Store upload) |

Plan: Expo Go for the first days (map, foreground location, Firestore, routing). Switch to a **development build** when the driver needs background location.

---

## EAS

- **EAS Build** (`eas-cli` 28.x) builds in the cloud, so I don't need Android Studio. The free tier has a monthly build quota and a queue.
- `eas.json` profiles: `development` (dev client, APK), `preview` (internal test APK), `production` (AAB).
- **EAS Submit** uploads the AAB to a Play Console track (internal testing first).
- **Credentials:** EAS can generate and store the upload keystore. Google **Play App Signing** holds the real signing key. The Maps SDK key must be restricted to the SHA-1 of *both* the upload key and the Play app-signing key.

---

## Google Play checklist (for the real app; practiced here)

| Item | Why it matters for a rideshare app |
|------|-------------------------------------|
| **Background location declaration** in Play Console | `ACCESS_BACKGROUND_LOCATION` triggers a policy review: a written justification plus a short video of the feature |
| **Prominent disclosure** in the app | A screen *before* the system prompt explaining what location is collected and why (this is also my permission screen) |
| **Foreground service** for location | Android shows a persistent notification while the driver is tracked; `expo-location` sets this up |
| **Privacy policy URL** | Required because location is collected |
| **Data safety form** | Declare precise location, payment info (handled by Stripe), and device IDs |
| **Firebase App Check** (decided 2026-12-08: off for the demo, on before release) | Uses Play Integrity to reject calls to Firestore and Cloud Functions that don't come from the genuine app. Needs the app-signing SHA-256 registered and a native build |
| **Target API level** | Play requires a recent Android API level; the Expo SDK version sets it |
| **Testing track** | Internal testing → closed testing. New personal developer accounts must run a closed test with testers before production |

### Known gaps (deferred to the pre-release phase, decided 2026-12-08)

The demo skips these. Each must be done before the real app goes to the Play Store:

| Gap | What release needs |
|-----|--------------------|
| **In-app account deletion** | Play requires apps with accounts to offer account and data deletion in the app and via a web link |
| **Data retention** | A defined retention period for trips, status history and location data, written in the privacy policy and enforced (e.g. a TTL or a scheduled cleanup) |
| **Less data in open requests** | Today any driver can read a `searching` trip's addresses, rider name and fare. Before release, move open requests to a reduced `openRequests` collection with only an approximate pickup until a driver accepts (see [Trips_Security_Rules](../Database/Trips/Trips_Security_Rules.md)) |
| **Location trail** | Decide whether a trip's driver location history is kept at all; if it is, disclose it and set a retention period |
| **App Check** | Turn it on (see the row above) |

Policy details change. Check the Play Console help pages when the real app is submitted.

---

## Talking points

- Why background location needs a dev build.
- Upload key vs app-signing key, and why the Maps key needs both SHA-1s.
- The background location policy review, and why the disclosure screen comes first.

---

## Related Notes

- [Tech Stack](README.md)
- [Frontend](Frontend.md)
- [External_Services](External_Services.md)
- [Config_And_Secrets](Config_And_Secrets.md)
