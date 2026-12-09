# C4 Model - Dynamic Diagrams

> **Target architecture: not built yet (2026-12-08).**

One trip from start to finish, across all the containers. Each flow links to the endpoint note that specifies the call in detail ([API Endpoints](../API_Endpoints/README.md)); the statuses and their transitions are defined in [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md).

## 1. Request a Ride (and authorize the card)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    actor R as Rider
    participant RA as Rider app
    participant Fn as Cloud Functions
    participant G as Routes API
    participant S as Stripe
    participant DB as Firestore
    participant DA as Driver app

    rect rgb(232, 240, 250)
    Note over RA,G: Preview: getRoute (no writes)
    R->>RA: tap destination
    RA->>Fn: getRoute { origin, destination }
    Fn->>G: computeRoutes
    G-->>Fn: polyline, distance, duration
    Fn-->>RA: route + fare estimate
    end

    rect rgb(240, 240, 240)
    Note over RA,DB: Request: requestRide
    R->>RA: Request Ride
    RA->>Fn: requestRide { requestId, pickup, dropoff }
    Note over Fn: requestId = trip doc ID:<br/>a retry returns the existing trip
    Fn->>S: create PaymentIntent (capture_method: manual)
    Fn->>DB: trip searching, payment requires_payment_method
    Fn-->>RA: tripId, status, fare, client secret<br/>(null on a retry of a finished trip)
    end

    rect rgb(232, 240, 250)
    Note over RA,DA: Authorize, then the trip becomes visible
    RA->>S: PaymentSheet confirm (authorize only)
    alt card authorized
        S->>Fn: webhook amount_capturable_updated
        Fn->>DB: payment.status = requires_capture
        DB-)DA: incoming request appears
        DB-)RA: trip listener: Searching
    else card declined (first decline)
        S->>Fn: webhook payment_intent.payment_failed
        Fn->>DB: cancelled (system, payment_not_authorized),<br/>history, clear rider's activeTripId
        Fn->>S: cancel PaymentIntent
        DB-)RA: Cancelled: card declined
    else rider closes PaymentSheet without paying
        RA->>Fn: updateTripStatus { to: cancelled, reason: payment_cancelled }
        Fn->>DB: cancelled, history, clear rider's activeTripId
        Fn->>S: cancel PaymentIntent
        DB-)RA: Cancelled
    end
    end
```

**Why the gate:** a driver never sees a ride that can't be paid for. A declined card cancels the trip right away: `stripeWebhook` runs the same transition code as the other functions. If the rider closes PaymentSheet, the app cancels with the normal rider cancel (`payment_cancelled`). If the app dies before either happens, `cancelStaleRequests` cancels it after 2 minutes (flow 5). `stripeWebhook` also re-writes `payment.status` as a backup to what the functions already wrote, and never moves it backwards. Detail: [Get_Route](../API_Endpoints/Callable/Get_Route.md), [Request_Ride](../API_Endpoints/Callable/Request_Ride.md), [Stripe_Webhook](../API_Endpoints/HTTPS/Stripe_Webhook.md).

## 2. Driver Accepts

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    actor D as Driver
    participant DA as Driver app
    participant Fn as updateTripStatus
    participant G as Routes API
    participant DB as Firestore
    participant RA as Rider app

    D->>DA: Accept
    DA->>Fn: { tripId, to: accepted }
    Note over Fn: auth, validation, trip exists,<br/>who, state, payment
    Fn->>G: ETA driver → pickup (null if Routes fails)
    rect rgb(232, 240, 250)
    Note over Fn,DB: One transaction
    Fn->>DB: re-check: still searching + requires_capture?
    Fn->>DB: accepted, driverId, etaSeconds,<br/>statusHistory, both activeTripIds
    end
    Fn-->>DA: ok
    DB-)RA: Driver assigned + first ETA
    RA->>DB: start listening to driverLocations/{driverId}
```

**Check order** (every trip callable): auth → validation → trip exists → who (role / participant) → state → payment → external calls. The checks run before the Routes call so a rejected request costs nothing.

**Two drivers tap Accept together:** the transaction re-reads the trip; the second sees `accepted` and gets `trip_already_accepted`. If the Routes API fails, the accept still succeeds with `etaSeconds: null`, and the next `refreshTripEta` fills it in. Detail: [Update_Trip_Status](../API_Endpoints/Callable/Update_Trip_Status.md).

## 3. Live Location and ETA (during the trip)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant GPS as expo-location
    participant DA as Driver app
    participant DB as Firestore
    participant Fn as refreshTripEta
    participant G as Routes API
    participant RA as Rider app

    loop every GPS fix (foreground)
        GPS-->>DA: position
        rect rgb(232, 240, 250)
        alt (5 s AND 20 m) OR 30 s since last write
            DA->>DB: driverLocations/{uid} (rules)
            DB-)RA: marker moves
        end
        end
        rect rgb(240, 240, 240)
        alt (30 s AND 200 m since last ETA) OR etaSeconds is null
            DA->>Fn: { tripId }
            Fn->>G: computeRoutes
            Fn->>DB: etaSeconds
            DB-)RA: ETA countdown restarts
        end
        end
    end
```

**Two throttles, two costs:** location writes are Firestore writes (plus one read per listening rider); ETA refreshes are Routes API calls. Between refreshes, the rider's app counts the ETA down locally. If `etaSeconds` is null (Routes failed on accept or start), the driver app refreshes immediately. `refreshTripEta` returns `eta_not_available` when the driver's location is missing or older than 60 s. Detail: [Refresh_Trip_Eta](../API_Endpoints/Callable/Refresh_Trip_Eta.md), [Client_Direct_Firestore](../API_Endpoints/Client_Direct_Firestore.md).

## 4. Arrive, Start, Complete (and capture)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant DA as Driver app
    participant Fn as Cloud Functions
    participant G as Routes API
    participant DB as Firestore
    participant S as Stripe
    participant RA as Rider app

    DA->>Fn: updateTripStatus { to: arrived }
    Fn->>DB: arrived + history
    DB-)RA: Driver arrived
    DA->>Fn: updateTripStatus { to: in_progress }
    Fn->>G: ETA → dropoff (null if Routes fails)
    Fn->>DB: in_progress, etaSeconds + history
    DB-)RA: On trip (ETA to dropoff)
    rect rgb(232, 240, 250)
    Note over DA,S: completeTrip
    DA->>Fn: completeTrip { tripId }
    Fn->>DB: completed, finalCents = estimate,<br/>clear activeTripIds
    Fn->>S: capture PaymentIntent (idempotency key)
    S-->>Fn: succeeded
    Fn->>DB: payment.status = succeeded
    end
    DB-)RA: trips/{tripId} listener: Trip Complete<br/>(the screen keeps its trip ID)
    S->>Fn: webhook payment_intent.succeeded<br/>(new event id: recorded, same value written again)
```

The trip screens hold the trip ID themselves, so clearing `activeTripId` never pulls the user off the final screen; the root layout uses `activeTripId` only at app start. Detail: [Update_Trip_Status](../API_Endpoints/Callable/Update_Trip_Status.md), [Complete_Trip](../API_Endpoints/Callable/Complete_Trip.md).

## 5. Cancel (rider, driver, or nobody accepted)

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant RA as Rider app
    participant C as Cloud Scheduler
    participant Fn as Cloud Functions
    participant DB as Firestore
    participant S as Stripe

    alt rider or driver cancels
        RA->>Fn: updateTripStatus { to: cancelled }
    else no driver / card never authorized
        C->>Fn: cancelStaleRequests (every minute)
        Fn->>DB: searching AND requestExpiresAt < now
    end
    rect rgb(232, 240, 250)
    Fn->>DB: cancelled, cancelledBy, cancelReason, history
    alt driver assigned (cancel after accept)
        Fn->>DB: clear rider's and driver's users.activeTripId<br/>and driverLocations.activeTripId
    else still searching (rider cancel or timeout)
        Fn->>DB: clear the rider's users.activeTripId only
    end
    Fn->>S: cancel PaymentIntent (releases the hold)
    alt Stripe cancel succeeded
        Fn->>DB: payment.status = canceled
    else Stripe cancel failed
        Note over Fn,DB: payment.status unchanged,<br/>cleanup is manual
    end
    end
    DB-)RA: Cancelled
```

Cancelling is allowed only from the statuses listed in [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md). A request expires **2 minutes after creation** (`requestExpiresAt`); authorizing the card does not reset the clock. A system cancel sets `cancelledBy: 'system'` with `no_driver` or `payment_not_authorized`. The trip is cancelled first; `payment.status` changes only after Stripe confirms the cancel. A declined card is cancelled by `stripeWebhook` (flow 1), not by this flow. Detail: [Update_Trip_Status](../API_Endpoints/Callable/Update_Trip_Status.md), [Cancel_Stale_Requests](../API_Endpoints/Scheduled/Cancel_Stale_Requests.md).

### Legend (all flows)

- `->>` call or write · `-->>` response · `-)` async push (listener or webhook)
- Blue `rect` = the step the flow is about, or one transaction · gray `rect` = a separate phase
- Driver **decline** is not drawn because it never leaves the phone: the app hides the request card locally. No endpoint, no field, no transition (decided 2026-12-08)

## Related Notes

- [04-Component-Functions](04-Component-Functions.md)
- [02-Container](02-Container.md)
- [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md)
- [API Endpoints](../API_Endpoints/README.md)
- [00-C4-Overview](00-C4-Overview.md)
