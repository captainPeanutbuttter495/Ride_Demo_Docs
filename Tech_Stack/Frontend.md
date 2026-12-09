---
title: "Frontend"
updated: 2026-12-08
status: draft
tags: [tech-stack, frontend]
---

# Frontend

The mobile app: Expo SDK 58, Expo Router, TypeScript, `react-native-maps` and `expo-location`. It runs in **Expo Go** on my Android phone until a feature needs native code. Background location is the first such feature (see [Build_And_Release](Build_And_Release.md)).

---

## Choices

| Technology | Purpose | Why this one | Rejected |
|-----------|---------|--------------|----------|
| **Expo SDK 58** (managed workflow) | Build tooling, native modules, OTA-ready | No Android Studio project to maintain; `npx expo install` picks versions that match the SDK; EAS builds the same project for Play | Bare React Native CLI: more control, but I'd maintain native code I don't need |
| **Expo Router** | File-based navigation in `app/` | Routes are files, so the screen map is visible in the folder tree; typed routes; it is the Expo default | React Navigation by hand. Expo Router is built on it anyway |
| **TypeScript (`strict`)** | Types | Trip status, coordinates and money are easy to mix up; strict mode catches `null` locations at compile time | — |
| **react-native-maps** | Map, markers, polyline | De facto standard; uses Google Maps on Android; included in Expo Go | Mapbox: needs a dev build and a separate account |
| **expo-location** | Permissions, current position, `watchPositionAsync`, and on-device **reverse geocoding** (`reverseGeocodeAsync`) for the pickup and dropoff address text, falling back to the coordinates as text (decided 2026-12-08) | Expo-maintained, works in Expo Go for foreground use | `react-native-geolocation-service`: needs native setup |
| **expo-task-manager** *(planned)* | Background location task for drivers | Required by `startLocationUpdatesAsync` | — |
| **Firebase JS SDK** (decided 2026-12-08) | Auth + Firestore listeners from the app | Works in Expo Go | `@react-native-firebase`: native, needs a dev build |
| **@react-native-async-storage/async-storage** (decided 2026-12-08) | Persist the Firebase Auth session (`initializeAuth` with `getReactNativePersistence`) | Without it the anonymous uid is lost on every restart, so a rider or driver would become a new user and lose their trip | `expo-secure-store`: encrypted, but not what Firebase's persistence helper expects |
| **@stripe/stripe-react-native** (PaymentSheet, decided 2026-12-08) | PaymentSheet in test mode | Native card UI; secret stays on the server | Hosted Checkout in a WebView |

---

## Code layout (planned)

```
app/                     Expo Router routes: thin screens, no business logic
  (rider)/  (driver)/    route groups per role
src/
  features/              map, rider, driver, trip, payments: UI + feature hooks
  hooks/                 shared hooks, e.g. useCurrentLocation
  services/              firebase.ts, api.ts (Cloud Functions client), locationStream.ts
  lib/                   pure TS: tripStateMachine, throttle, fare, shared types. No React/Expo/Firebase imports (unit tested)
                         the single source of shared code: copied to functions/src/shared/ by a prebuild script
  config/                reads EXPO_PUBLIC_* values once, typed
```

The rule that makes this work: **screens compose, features own UI, services own I/O, `lib/` owns logic.** Pure logic with no React or Expo imports can be tested with plain Jest.

**Shared code (decided 2026-12-08):** `src/lib/` is the one place the trip state machine, fare formula and shared types are written. A prebuild script copies it into `functions/src/shared/`, so the app and Cloud Functions run the same logic. No npm workspace or monorepo tooling: it would be more setup to explain than it saves for one shared folder. Rule: never edit `functions/src/shared/` by hand.

---

## State

There is no state library (decision #2, decided 2026-12-08; see [Tech Stack](README.md)). State comes from three places:

| Kind | Where it lives | Example |
|------|----------------|---------|
| Server state | Firestore `onSnapshot` listeners wrapped in hooks | `useTrip(tripId)`, `useDriverLocation(driverId)` |
| Device state | Hooks around native APIs | `useCurrentLocation()`, permission status |
| UI state | `useState` in the screen | selected destination, sheet open |
| Session | React context | role (rider or driver), Firebase user |

**Trip screen and `activeTripId` (decided 2026-12-08):** `activeTripId` is only used at app start, to route a user with an unfinished trip back to the trip screen. Once there, the screen holds the trip ID itself and listens to `trips/{tripId}` directly, so the completed or cancelled summary still shows after the server clears `activeTripId`.

**Rider closes PaymentSheet without paying (decided 2026-12-08):** the app cancels the request with the normal rider cancel (`cancelReason: 'payment_cancelled'`), so no unpaid trip is left waiting for the timeout.

---

## What runs where

| Feature | Expo Go | Dev / EAS build |
|---------|---------|-----------------|
| Map with Google tiles | yes (uses Expo Go's own Maps key) | yes, **with my own Maps SDK key** in app config |
| Foreground location | yes | yes |
| Background location (driver) | **no** | yes |
| Firebase JS SDK | yes | yes |
| Stripe PaymentSheet (cards) | expected yes, to verify against the SDK 58 docs | yes |

---

## Talking points

- Why Expo in 2026: it is the React Native team's recommended way to start a new app, and EAS covers builds and store submission.
- Why logic lives in `lib/`: testable without rendering, reusable by the simulated driver.
- Why there is no Redux: Firestore already is the shared, synced store.

---

## Related Notes

- [Tech Stack](README.md)
- [External_Services](External_Services.md)
- [Build_And_Release](Build_And_Release.md)
- [Testing](Testing.md)
