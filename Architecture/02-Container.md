# C4 Model - Level 2: Container Diagram

> **Target architecture: not built yet (2026-12-08).**

The deployable pieces of RideDemo and how they talk to each other. The pattern to remember: **commands go through Cloud Functions; state comes back through Firestore listeners.**

## Diagram

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    rider["<b>Rider</b><br/>Android phone"]
    driver["<b>Driver</b><br/>Android phone"]

    subgraph rd ["RideDemo System (Firebase project, us-central1)"]
        app["<b>Mobile app</b><br/><i>Expo SDK 58, Expo Router, TS</i><br/>Expo_GPS: app/ + src/"]
        fn["<b>Cloud Functions</b><br/><i>2nd gen, TS, zod</i><br/>Expo_GPS: functions/"]
        rules["<b>Security rules</b><br/><i>firestore.rules</i><br/>the only guard on client access"]
        auth["<b>Firebase Auth</b><br/><i>anonymous sign-in</i>"]
        fs[("<b>Cloud Firestore</b><br/><i>users · trips (+ statusHistory)<br/>driverLocations · stripeEvents</i>")]
        sm["<b>Secret Manager</b><br/><i>Routes key · Stripe secret<br/>webhook secret</i>"]
    end

    sched["<b>Cloud Scheduler</b><br/>every minute"]
    gmaps["<b>Maps SDK for Android</b><br/>map tiles"]
    routes["<b>Google Routes API</b><br/>computeRoutes"]
    stripe["<b>Stripe</b><br/>test mode"]
    emu["<b>Firebase Emulator Suite</b><br/>local dev only"]
    eas["<b>EAS Build / Google Play</b><br/><i>(later phase)</i>"]

    rider -->|"uses"| app
    driver -->|"uses"| app
    app -->|"signInAnonymously<br/>(session kept in AsyncStorage)"| auth
    app -->|"callables (HTTPS + ID token)"| fn
    app -->|"own user doc, own GPS position"| rules
    rules --> fs
    fs -.->|"onSnapshot: trip, driverLocation, user"| app
    app -->|"renders map"| gmaps
    app -->|"PaymentSheet (publishable key)"| stripe
    fn -->|"Admin SDK (bypasses rules)"| fs
    fn -->|"defineSecret"| sm
    fn -->|"route, ETA"| routes
    fn -->|"PaymentIntents: create, capture, cancel"| stripe
    stripe -->|"webhook"| fn
    sched -->|"cancelStaleRequests"| fn
    emu -.->|"stands in for Auth, Firestore, Functions"| rd
    eas -.->|"builds AAB"| app

    style rider fill:#08427B,color:#fff,stroke:#073B6F
    style driver fill:#08427B,color:#fff,stroke:#073B6F
    style app fill:#438DD5,color:#fff,stroke:#3579B8
    style fn fill:#438DD5,color:#fff,stroke:#3579B8
    style rules fill:#438DD5,color:#fff,stroke:#3579B8
    style auth fill:#999,color:#fff,stroke:#888
    style fs fill:#999,color:#fff,stroke:#888
    style sm fill:#999,color:#fff,stroke:#888
    style sched fill:#999,color:#fff,stroke:#888
    style gmaps fill:#999,color:#fff,stroke:#888
    style routes fill:#999,color:#fff,stroke:#888
    style stripe fill:#999,color:#fff,stroke:#888
    style emu fill:#999,color:#fff,stroke:#888
    style eas fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style rd fill:#E8E8E8,color:#333,stroke:#BBB
```

### Legend

- **Dark blue** = users
- **Blue** = what I build: the app, the functions, the security rules
- **Gray** = managed or third-party services I configure but don't write
- **Gray, dashed** = later phase (EAS / Play release)
- **Dashed arrow** = realtime listener push, or a dev/later-phase relationship
- **Light border** = the system boundary (one Firebase project, `us-central1` for both Firestore and Functions, decision #10)

## Container Details

| Container | Technology | Purpose | Runs on | Status |
|-----------|-----------|---------|---------|--------|
| **Mobile app** | Expo SDK 58, Expo Router, TS, `react-native-maps`, `expo-location`, Firebase JS SDK + AsyncStorage (#1), Stripe RN SDK (PaymentSheet, #6), plain React + context (#2) | Both roles: map, request, trip screens, location streaming | Expo Go (foreground), dev/EAS build later | Planned |
| **Cloud Functions** | 2nd gen, TypeScript, `firebase-admin`, `stripe`, zod (#9) | Secrets, trip transitions, payments, webhook, scheduled cleanup | Google Cloud, `us-central1` | Planned |
| **Security rules** | `firestore.rules`, tested with the emulator | Allow only the client writes in [Client_Direct_Firestore](../API_Endpoints/Client_Direct_Firestore.md); deny all client writes to `trips` | Firestore | Planned |
| **Firebase Auth** | Anonymous provider | Gives each phone a stable uid without sign-up | Firebase | Planned |
| **Cloud Firestore** | Native mode, `us-central1` | All app data; realtime listeners | Firebase | Planned. Model: [Data Model](../Database/Database_Overview.md) |
| **Secret Manager** | `defineSecret` | Routes key, Stripe secret key, webhook signing secret | Google Cloud | Planned |
| **Cloud Scheduler** | Created by `onSchedule` | Triggers `cancelStaleRequests` every minute | Google Cloud | Planned |
| **Emulator Suite** | `firebase-tools` | Local Auth, Firestore, Functions; rules tests | My laptop | Planned |

## Data Flow Summary

| Flow | Direction | Data | Format |
|------|-----------|------|--------|
| App → Auth | Request | Anonymous sign-in, persisted uid | Firebase SDK |
| App → Functions | Command | `getRoute`, `requestRide`, `updateTripStatus`, `completeTrip`, `refreshTripEta` | Callable (HTTPS + ID token), errors per [Error_Envelope](../API_Endpoints/Error_Envelope.md) |
| App → Firestore | Write (rules) | Own `users` doc, own `driverLocations` position ((5 s **and** 20 m) **or** a 30 s heartbeat while online) | Firebase SDK |
| Firestore → App | Push | Trip doc, driver location, user doc | `onSnapshot` |
| Functions → Firestore | Write | Trips, status history, `activeTripId`, ETA, payment status, `stripeEvents` | Admin SDK, transactions |
| Functions → Routes API | Request | Route preview, first ETA, throttled ETA refresh | REST, server-side key |
| Functions ↔ Stripe | Request | Create (manual capture), capture, cancel PaymentIntents | `stripe` Node SDK |
| Stripe → Functions | Webhook | `amount_capturable_updated`, `payment_intent.succeeded`, ... | HTTPS, signature-verified |
| App → Stripe | Request | PaymentSheet confirms the card with the client secret | Stripe RN SDK |
| Cloud Scheduler → Functions | Trigger | Every minute | `onSchedule` |

## Key Relationships

| Relationship | Protocol | Purpose |
|-------------|----------|---------|
| App ↔ Functions | Callables | The only way to change a trip or move money |
| App ↔ Firestore | SDK + rules | Reads via listeners; writes only to the user's own doc and the driver's own location. A driver's location is readable only by the rider on that driver's active trip (no nearby-cars view; geo queries are a later phase) |
| App ↔ Routes API | **none** | The Routes key is billable and secret; only functions call it |
| App ↔ Stripe secret API | **none** | The app holds only the publishable key and a per-intent client secret |
| Rider app ↔ Driver app | **none directly** | They see each other only through the trip and `driverLocations` docs |

## Related Notes

- [01-SystemContext](01-SystemContext.md) (zoom out)
- [03-Component-App](03-Component-App.md) · [04-Component-Functions](04-Component-Functions.md) (zoom in)
- [00-C4-Overview](00-C4-Overview.md)
- [Client_Direct_Firestore](../API_Endpoints/Client_Direct_Firestore.md)
- [Data Model](../Database/Database_Overview.md)
- [Config_And_Secrets](../Tech_Stack/Config_And_Secrets.md)
