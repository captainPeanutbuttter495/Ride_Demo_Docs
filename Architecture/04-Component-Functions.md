# C4 Model - Level 3b: Component Diagram (Cloud Functions)

> **Target architecture: not built yet (2026-12-08).**

Inside the `functions/` container. Each function's request, response, checks and errors are specified in its own note in [API Endpoints](../API_Endpoints/README.md); this diagram shows how the pieces fit together.

## Diagram

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    app["<b>Mobile app</b><br/>rider / driver"]
    stripeIn["<b>Stripe</b><br/>webhook sender"]
    sched["<b>Cloud Scheduler</b>"]

    subgraph fnb ["Cloud Functions (functions/, us-central1)"]
        subgraph call_b ["Callables (onCall)"]
            getRoute["<b>getRoute</b><br/>preview only, no writes"]
            requestRide["<b>requestRide</b><br/>trip + manual PaymentIntent"]
            updateTripStatus["<b>updateTripStatus</b><br/>accept · arrived · start · cancel"]
            completeTrip["<b>completeTrip</b><br/>completed + capture"]
            refreshTripEta["<b>refreshTripEta</b><br/>assigned driver only"]
            simulateDriver["<b>simulateDriver</b><br/><i>(later phase)</i><br/>rider-started demo driver"]
        end
        stripeWebhook["<b>stripeWebhook</b><br/>onRequest, raw body<br/>backup status writer, declines"]
        cancelStale["<b>cancelStaleRequests</b><br/>onSchedule, every minute"]

        subgraph shared_b ["Shared modules"]
            guard["<b>auth + validation</b><br/>request.auth, zod schemas"]
            sm["<b>tripStateMachine</b><br/>allowed transitions"]
            fare["<b>fare</b><br/>computeFare"]
            routesC["<b>routesClient</b><br/>computeRoutes wrapper"]
            stripeC["<b>stripeClient</b><br/>idempotency keys"]
            repo["<b>tripRepo</b><br/>transactions: trip, statusHistory,<br/>activeTripId"]
        end
    end

    fs[("<b>Firestore</b>")]
    routes["<b>Google Routes API</b>"]
    stripeApi["<b>Stripe API</b>"]
    secrets["<b>Secret Manager</b>"]

    app --> getRoute
    app --> requestRide
    app --> updateTripStatus
    app --> completeTrip
    app --> refreshTripEta
    app -.-> simulateDriver
    simulateDriver -.-> sm
    simulateDriver -.-> repo
    stripeIn --> stripeWebhook
    sched --> cancelStale

    call_b --> guard
    updateTripStatus --> sm
    completeTrip --> sm
    getRoute --> fare
    requestRide --> fare
    getRoute --> routesC
    requestRide --> routesC
    updateTripStatus --> routesC
    refreshTripEta --> routesC
    requestRide --> stripeC
    completeTrip --> stripeC
    updateTripStatus --> stripeC
    cancelStale --> stripeC
    requestRide --> repo
    updateTripStatus --> repo
    completeTrip --> repo
    cancelStale --> repo
    refreshTripEta --> repo
    stripeWebhook --> repo
    stripeWebhook --> sm
    stripeWebhook --> stripeC

    repo -->|"Admin SDK"| fs
    routesC --> routes
    stripeC --> stripeApi
    routesC -.->|"ROUTES_API_KEY"| secrets
    stripeC -.->|"STRIPE_SECRET_KEY"| secrets
    stripeWebhook -.->|"STRIPE_WEBHOOK_SECRET"| secrets

    style app fill:#08427B,color:#fff,stroke:#073B6F
    style getRoute fill:#438DD5,color:#fff,stroke:#3579B8
    style requestRide fill:#438DD5,color:#fff,stroke:#3579B8
    style updateTripStatus fill:#438DD5,color:#fff,stroke:#3579B8
    style completeTrip fill:#438DD5,color:#fff,stroke:#3579B8
    style refreshTripEta fill:#438DD5,color:#fff,stroke:#3579B8
    style simulateDriver fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style stripeWebhook fill:#438DD5,color:#fff,stroke:#3579B8
    style cancelStale fill:#438DD5,color:#fff,stroke:#3579B8
    style guard fill:#438DD5,color:#fff,stroke:#3579B8
    style sm fill:#438DD5,color:#fff,stroke:#3579B8
    style fare fill:#438DD5,color:#fff,stroke:#3579B8
    style routesC fill:#438DD5,color:#fff,stroke:#3579B8
    style stripeC fill:#438DD5,color:#fff,stroke:#3579B8
    style repo fill:#438DD5,color:#fff,stroke:#3579B8
    style stripeIn fill:#999,color:#fff,stroke:#888
    style sched fill:#999,color:#fff,stroke:#888
    style fs fill:#999,color:#fff,stroke:#888
    style routes fill:#999,color:#fff,stroke:#888
    style stripeApi fill:#999,color:#fff,stroke:#888
    style secrets fill:#999,color:#fff,stroke:#888
    style fnb fill:#E8E8E8,color:#333,stroke:#BBB
    style call_b fill:#E8E8E8,stroke:#ccc
    style shared_b fill:#E8E8E8,stroke:#ccc
```

### Legend

- **Dark blue** = the app (the only caller of the callables)
- **Blue** = functions and shared modules I build
- **Gray** = Firebase-managed or external systems
- **Gray, dashed** = later phase (`simulateDriver`, decision #8: kept, rider-started callable)
- **Dashed arrow to Secret Manager** = secret read at cold start via `defineSecret`

## Functions

| Function | Trigger | Called by | Writes | Calls out to | Contract |
|----------|---------|-----------|--------|--------------|----------|
| `getRoute` | `onCall` | rider, driver | nothing | Routes API | [Get_Route](../API_Endpoints/Callable/Get_Route.md) |
| `requestRide` | `onCall` | rider | trip (`searching`, payment `requires_payment_method`) with doc ID = the app's `requestId`, so a retry returns the same trip; statusHistory, `users.activeTripId` | Routes API, Stripe (customer with key `customer-`+uid, PaymentIntent with manual capture) | [Request_Ride](../API_Endpoints/Callable/Request_Ride.md) |
| `updateTripStatus` | `onCall` | driver; rider (cancel) | status, `driverId`, ETA (on accept and start), statusHistory, both `activeTripId`s | Routes API (ETA on accept and on start; transition still succeeds with `etaSeconds: null` if Routes fails), Stripe (cancel) | [Update_Trip_Status](../API_Endpoints/Callable/Update_Trip_Status.md) |
| `completeTrip` | `onCall` | assigned driver | `completed`, `fare.finalCents`, payment status, clears `activeTripId`s | Stripe (capture) | [Complete_Trip](../API_Endpoints/Callable/Complete_Trip.md) |
| `refreshTripEta` | `onCall` | assigned driver | `etaSeconds`, `etaUpdatedAt` (server minimum interval 20 s) | Routes API | [Refresh_Trip_Eta](../API_Endpoints/Callable/Refresh_Trip_Eta.md) |
| `stripeWebhook` | `onRequest` | Stripe | `stripeEvents/{evt_id}`; `trips.payment.status` as a **backup** (never moves backwards); on `payment_intent.payment_failed` for a `searching` trip: system cancel (`payment_not_authorized`), history, clears the rider's `activeTripId` | Stripe (cancel the PaymentIntent, declines only) | [Stripe_Webhook](../API_Endpoints/HTTPS/Stripe_Webhook.md) |
| `cancelStaleRequests` | `onSchedule` (every minute) | Cloud Scheduler | `cancelled` (`cancelledBy: 'system'`), statusHistory, clears `activeTripId` | Stripe (cancel) | [Cancel_Stale_Requests](../API_Endpoints/Scheduled/Cancel_Stale_Requests.md) |
| `simulateDriver` *(later phase, #8)* | `onCall` | rider (demo toggle) | drives the trip: `driverLocations` and status changes with `isSimulated`, via Admin SDK and the shared transition code | Routes API; Stripe (capture, through the shared completion code) | [Simulate_Driver](../API_Endpoints/Callable/Simulate_Driver.md) |

Shared rules every callable follows (auth check, zod validation, error envelope, region): [API_Conventions](../API_Endpoints/API_Conventions.md), [Error_Envelope](../API_Endpoints/Error_Envelope.md).

## Shared Modules

| Module | Responsibility | Why it's separate |
|--------|----------------|-------------------|
| auth + validation | Reject unauthenticated calls; parse `request.data` with zod (#9) | Same first two steps in every callable. Full check order: auth → validation → trip exists → who (role / participant) → state → payment → external calls |
| `tripStateMachine` | `canTransition(from, to)`; who may trigger it is checked separately in each function | Pure TS, the same logic the app uses to show buttons; unit tested. States: [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md) |
| `fare` | `computeFare(distanceMeters, durationSeconds)` | Pure TS; `getRoute` and `requestRide` must quote the same number (upfront pricing, #11). Formula in [05-Code](05-Code.md) |
| `routesClient` | Calls `computeRoutes` with a field mask | One place that holds the Routes key and the billing-sensitive field mask |
| `stripeClient` | Create / capture / cancel with idempotency keys (customer key `customer-`+uid) | Retries never double-charge. A function writes the new `payment.status` only **after** its Stripe call succeeds; if a cancel fails, the status stays as it was and cleanup is manual |
| `tripRepo` | Firestore transactions that write the trip, its statusHistory entry and `activeTripId`s together | Status, audit trail and permissions never drift apart |

## Related Notes

- [02-Container](02-Container.md) (zoom out)
- [05-Code](05-Code.md) (zoom in)
- [06-Dynamic-Diagrams](06-Dynamic-Diagrams.md)
- [API Endpoints](../API_Endpoints/README.md)
- [Backend](../Tech_Stack/Backend.md)
