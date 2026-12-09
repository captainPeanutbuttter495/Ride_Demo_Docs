---
title: "Tech Stack"
updated: 2026-12-08
status: draft
tags: [tech-stack, overview]
---

# Tech Stack

Every technology RideDemo will use, why it was chosen, and what was rejected. Nothing is built yet (2026-12-08), so the "Status" column says whether a choice is **confirmed** and, where it came from a decision below, which one and when. Versions are the npm `latest` on 2026-12-08; the app scaffold pins the exact versions that match Expo SDK 58.

---

## The stack on one page

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    rider(["<b>Rider</b><br/>Android phone"])
    driver(["<b>Driver</b><br/>Android phone (or simulated)"])

    subgraph app_b ["RideDemo app"]
        app["<b>Mobile app</b><br/>Expo SDK 58 · Expo Router · TypeScript<br/>react-native-maps · expo-location<br/>Firebase JS SDK · Stripe RN SDK"]
    end

    subgraph fb_b ["Firebase project"]
        fn["<b>Cloud Functions (2nd gen)</b><br/>TypeScript · Node<br/>routes proxy · trip transitions · payments · webhook"]
        auth["<b>Firebase Auth</b><br/>anonymous sign-in"]
        fs[("<b>Cloud Firestore</b><br/>users · trips · driverLocations")]
        sm["<b>Secret Manager</b><br/>Routes key · Stripe secret · webhook secret"]
    end

    gmaps["<b>Google Maps SDK for Android</b><br/>map tiles"]
    routes["<b>Google Routes API</b><br/>route polyline · duration · distance"]
    stripe["<b>Stripe</b><br/>test mode"]
    eas["<b>EAS Build / Submit</b><br/>AAB for Google Play"]

    rider --> app
    driver --> app
    app -->|"sign in"| auth
    app -->|"realtime listeners"| fs
    app -->|"HTTPS + ID token"| fn
    app -->|"renders map"| gmaps
    app -->|"card sheet"| stripe
    fn -->|"Admin SDK"| fs
    fn -->|"reads secrets"| sm
    fn -->|"computeRoutes"| routes
    fn -->|"PaymentIntents"| stripe
    stripe -->|"webhook"| fn
    eas -.->|"builds (planned)"| app

    style rider fill:#08427B,color:#fff,stroke:#052E56
    style driver fill:#08427B,color:#fff,stroke:#052E56
    style app fill:#438DD5,color:#fff,stroke:#3579B8
    style fn fill:#438DD5,color:#fff,stroke:#3579B8
    style auth fill:#999,color:#fff,stroke:#888
    style fs fill:#999,color:#fff,stroke:#888
    style sm fill:#999,color:#fff,stroke:#888
    style gmaps fill:#999,color:#fff,stroke:#888
    style routes fill:#999,color:#fff,stroke:#888
    style stripe fill:#999,color:#fff,stroke:#888
    style eas fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style app_b fill:#E8E8E8,stroke:#ccc
    style fb_b fill:#E8E8E8,stroke:#ccc
```

### Legend

- **Dark blue** = people (rider, driver)
- **Blue** = what I build (the app, the Cloud Functions code)
- **Gray** = managed or third-party services I configure but don't write
- **Gray, dashed** = later phase (EAS builds come after the Expo Go phases)
- **The key rule visible here:** the app never talks to the Routes API or Stripe's secret API directly. Secret-bearing calls go through Cloud Functions.

---

## Summary

| Layer | Choice | Version (2026-12-08) | Status | Note |
|-------|--------|----------------------|--------|------|
| Framework | Expo (managed workflow) | SDK 58 (`expo` 58.1.2, React Native 0.88) | confirmed | [Frontend](Frontend.md) |
| Navigation | Expo Router | 58.x | confirmed | [Frontend](Frontend.md) |
| Language | TypeScript, `strict` | version pinned by the Expo template | confirmed | [Tooling](Tooling.md) |
| Map | `react-native-maps` (Google Maps on Android) | 1.29.x | confirmed | [Frontend](Frontend.md), [External_Services](External_Services.md) |
| Location | `expo-location` (+ `expo-task-manager` for background) | 58.x | confirmed | [Frontend](Frontend.md) |
| Auth | Firebase Auth, anonymous | — | confirmed | [Backend](Backend.md) |
| Database | Cloud Firestore, location `us-central1` | — | confirmed (location #10, decided 2026-12-08) | [Database](Database.md) |
| Firebase client | Firebase JS SDK (`firebase`) + `@react-native-async-storage/async-storage` for auth persistence | 13.x | confirmed (#1, decided 2026-12-08) | [Frontend](Frontend.md) |
| Backend | Cloud Functions for Firebase, 2nd gen, TypeScript, region `us-central1` | `firebase-functions` 7.x, `firebase-admin` 14.x | confirmed (region #10, decided 2026-12-08) | [Backend](Backend.md) |
| Routing / ETA | Google Routes API (`computeRoutes`) | v2 REST | confirmed | [External_Services](External_Services.md) |
| Payments | Stripe test mode: `@stripe/stripe-react-native` + `stripe` (Node) | 0.87.x / 23.x | confirmed (#6 PaymentSheet, decided 2026-12-08) | [External_Services](External_Services.md) |
| State | React state + context + Firestore listeners, no library | — | confirmed (#2, decided 2026-12-08) | [Frontend](Frontend.md) |
| Unit tests | Jest with the `jest-expo` preset | Jest 30, jest-expo 58 | confirmed | [Testing](Testing.md) |
| Component tests | React Native Testing Library | 14.x | confirmed for 1 or 2 screens (#3, decided 2026-12-08) | [Testing](Testing.md) |
| Rules tests | `@firebase/rules-unit-testing` + Firestore emulator | 6.x | confirmed (#4, decided 2026-12-08) | [Testing](Testing.md) |
| Local backend | Firebase Emulator Suite | `firebase-tools` 15.x | confirmed | [Tooling](Tooling.md) |
| Builds | EAS Build / EAS Submit | `eas-cli` 28.x | confirmed (later phase) | [Build_And_Release](Build_And_Release.md) |
| Lint / format | `expo lint` (ESLint) + Prettier (default config + `eslint-config-prettier`) | — | confirmed (#5, decided 2026-12-08) | [Tooling](Tooling.md) |
| Input validation | `zod` (Cloud Functions; schemas shareable with the app) | — | confirmed (#9, decided 2026-12-08) | [Backend](Backend.md) |

---

## Decisions (all 11 decided 2026-12-08)

| # | Question | Decision | Why |
|---|----------|----------------|-----|
| 1 | Firebase JS SDK or React Native Firebase (`@react-native-firebase/*`)? | **JS SDK** (**decided 2026-12-08**), plus `@react-native-async-storage/async-storage` for auth persistence | Runs in Expo Go, so days 1 to 5 need no native build. AsyncStorage keeps the anonymous uid across app restarts (`getReactNativePersistence`). RN Firebase is faster and has native background support, but it requires a dev build from day 1. |
| 2 | State library (Zustand, Redux Toolkit) or plain React? | **Plain React + context** (**decided 2026-12-08**) | The real "state" is Firestore documents arriving through listeners. A store library adds code I'd have to explain without solving a problem I have yet. |
| 3 | Add React Native Testing Library for screen tests? | **Yes, but only for 1 or 2 screens** (**decided 2026-12-08**) | Unit tests cover the pure logic. One permission-denied screen test is a good interview example. |
| 4 | Test Firestore security rules with the emulator? | **Yes** (**decided 2026-12-08**) | The trip state machine is enforced partly by rules. "I tested that a rider can't mark a trip completed" is a strong answer. |
| 5 | Prettier? | **Yes**, default config + `eslint-config-prettier` (**decided 2026-12-08**) | Zero-config formatting keeps diffs small and commits readable. |
| 6 | `@stripe/stripe-react-native` on the client, or a hosted Checkout page? | **The RN SDK (PaymentSheet)** (**decided 2026-12-08**) | Native UI, and it is what a rideshare app actually ships. |
| 7 | Who writes `trips.etaSeconds`: `getRoute`, or a dedicated `refreshTripEta` function? | **`refreshTripEta`** (**decided 2026-12-08**) | Keeps `getRoute` free of side effects, and only the assigned driver can trigger an ETA write. See [Backend](Backend.md). |
| 8 | `simulateDriver`: callable or scheduled? | **Callable, started by the rider per trip** (**decided 2026-12-08**). Later phase: built only after the two-phone flow works | It steps along the route every ~5 s; a scheduled function runs at most once a minute. |
| 9 | Input validation library in Cloud Functions? | **zod** (**decided 2026-12-08**) | Typed schemas, readable errors, and the app can reuse the same schemas. |
| 10 | Cloud Functions region? | **`us-central1` for both Firestore and Cloud Functions** (**decided 2026-12-08**) | Same region, so no cross-region latency or egress cost. The Firestore location is chosen when the database is created and can't be changed later; `us-central1` is the Functions default, so no per-function region config is needed. |
| 11 | Final fare: charge the upfront estimate, or recompute from actual distance and time? | **Upfront pricing** (final = estimate) (**decided 2026-12-08**) | A manual capture can't exceed the authorized amount, so a higher metered fare would fail. Upfront pricing is also what riders see in major rideshare apps. See [Complete_Trip](../API_Endpoints/Callable/Complete_Trip.md). |

Each answer becomes a note in `Decisions/` once that folder exists.

---

## Related Notes

- [Frontend](Frontend.md) · [Backend](Backend.md) · [Database](Database.md) · [External_Services](External_Services.md)
- [Testing](Testing.md) · [Build_And_Release](Build_And_Release.md) · [Config_And_Secrets](Config_And_Secrets.md) · [Tooling](Tooling.md)
