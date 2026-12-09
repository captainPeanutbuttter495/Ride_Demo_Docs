# C4 Model - Level 1: System Context

> **Target architecture: not built yet (2026-12-08).**

RideDemo as one box: who uses it, and which outside systems it depends on. Firebase (Auth, Firestore, Cloud Functions) is not drawn here. It is the platform RideDemo is built on, so it appears inside the system at [[02-Container|Level 2]].

## Diagram

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    rider["<b>Rider</b><br/>A friend, on their own Android phone<br/>Requests a ride, watches the driver arrive"]
    driver["<b>Driver</b><br/>Me, on my Android phone<br/>Goes online, accepts, drives the trip"]
    sim["<b>Simulated driver</b><br/><i>(optional fallback)</i><br/>Drives the route for solo demos"]

    ridedemo["<b>RideDemo</b><br/>Mini rideshare app + Firebase backend<br/>Maps, routing, live ETA, trip lifecycle, payments"]

    gmaps["<b>Google Maps Platform</b><br/>Maps SDK for Android (tiles)<br/>Routes API (route, duration, distance)"]
    stripe["<b>Stripe</b><br/>Test mode<br/>PaymentIntents, PaymentSheet, webhooks"]
    play["<b>Google Play</b><br/><i>(later phase)</i><br/>Distribution via EAS Build / Submit"]

    rider -->|"requests rides, watches<br/>live location + ETA"| ridedemo
    driver -->|"accepts trips,<br/>streams location"| ridedemo
    sim -.->|"same calls as a driver"| ridedemo
    ridedemo -->|"renders map tiles;<br/>computes routes (server-side key)"| gmaps
    ridedemo -->|"authorizes and captures<br/>card payments"| stripe
    stripe -->|"payment events (webhook)"| ridedemo
    ridedemo -.->|"AAB release"| play

    style rider fill:#08427B,color:#fff,stroke:#073B6F
    style driver fill:#08427B,color:#fff,stroke:#073B6F
    style sim fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style ridedemo fill:#1168BD,color:#fff,stroke:#0B4884
    style gmaps fill:#999,color:#fff,stroke:#888
    style stripe fill:#999,color:#fff,stroke:#888
    style play fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
```

### Legend

- **Dark blue** = people (rider, driver)
- **Strong blue** = RideDemo, the system I build
- **Gray** = external systems
- **Gray, dashed** = later phase or optional (simulated driver, Play Store release)

## Actors

| Actor | Device | Goals | Status |
|-------|--------|-------|--------|
| **Rider** | A friend's Android phone | Pick a destination, see the route, ETA and fare, request a ride, watch the driver's live location and ETA, pay | Core |
| **Driver** | My Android phone | Go online, accept or decline requests, navigate to pickup then dropoff, mark Arrived / Start / Complete | Core |
| **Simulated driver** | Script or demo mode | Let one person demo the whole flow | Optional fallback (later phase) |

Both real users sign in anonymously and pick a role on the first screen. Same app, two roles.

## External Systems

| System | Used for | Called from | Why it sits outside |
|--------|----------|-------------|---------------------|
| **Google Maps SDK for Android** | Map tiles under `react-native-maps` | The app (Android key restricted to the app's package and SHA-1) | Google-hosted; the key is restricted, not secret |
| **Google Routes API** | Route polyline, duration, distance (ETA) | **Cloud Functions only** | The key is billable, so it never ships in the APK |
| **Stripe** | Authorize at request, capture at completion; card entry via PaymentSheet | Secret API from Functions; publishable key in the app | Card data never touches my servers |
| **Google Play** | Distribution of the production AAB | EAS Submit | Later phase: needs the background-location declaration, privacy policy and Data safety form |

## Key Relationships

| Relationship | Direction | Note |
|-------------|-----------|------|
| Rider ↔ Driver | **Never direct** | They only see each other through the trip and driver-location data in RideDemo |
| RideDemo → Routes API | Server-side | The cost of each call is why ETA refreshes are throttled |
| Stripe → RideDemo | Webhook | The only inbound call from outside; signature-verified |

## Related Notes

- [[00-C4-Overview]]
- [[Architecture/README|Architecture]]
- [[Tech_Stack/README|Tech Stack]]
- [[External_Services]]
- [[Build_And_Release]]
