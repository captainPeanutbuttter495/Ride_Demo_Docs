---
title: "Database Overview (Data Model)"
updated: 2026-12-08
status: draft
tags: [database, firestore, data-model]
---

# Database Overview (Data Model)

The full **Cloud Firestore** data model for RideDemo: every collection, every field, who writes it, and who reads it. *Why* Firestore was chosen is covered in [Database](../Tech_Stack/Database.md). This note is the entry point to the `Database/` folder, which has one subfolder per collection.

> **Status:** *(planned)*. No app or backend code exists yet. Field names here are the contract the app (`src/`) and the backend (`functions/`) will share as TypeScript types.

---

## Entity-Relationship Diagram

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    USERS ||--o{ TRIPS : "requests (riderId)"
    USERS |o--o{ TRIPS : "drives (driverId)"
    USERS ||--o| DRIVER_LOCATIONS : "publishes (doc id = uid)"
    TRIPS ||--|{ STATUS_HISTORY : "subcollection"
    TRIPS ||--o{ STRIPE_EVENTS : "payment events (tripId)"
    DRIVER_LOCATIONS |o--o| TRIPS : "activeTripId"

    USERS {
        string uid PK "doc id = anonymous Auth uid"
        string role "rider | driver"
        string displayName "generated, e.g. Rider 4F2A"
        string activeTripId FK "ref trips, null when idle, functions only"
        string stripeCustomerId "null until first ride, functions only"
        timestamp createdAt "server timestamp"
        timestamp updatedAt "server timestamp"
    }
    TRIPS {
        string tripId PK "requestId from the app, used by requestRide"
        string riderId FK "ref users"
        string riderName "denormalized from users"
        string driverId FK "ref users, null while searching"
        string driverName "denormalized, null while searching"
        string status "searching | accepted | arrived | in_progress | completed | cancelled"
        map pickup "location geopoint + address"
        map dropoff "location geopoint + address"
        map route "polyline, distanceMeters, durationSeconds"
        map fare "estimateCents, finalCents, currency"
        number etaSeconds "throttled refresh"
        map payment "paymentIntentId, status (requires_payment_method first)"
        string cancelledBy "rider | driver | system | null"
        string cancelReason "e.g. no_driver"
        boolean isSimulated "demo driver"
        timestamp requestExpiresAt "createdAt + 2 min"
        timestamp createdAt "plus acceptedAt ... cancelledAt"
    }
    STATUS_HISTORY {
        string entryId PK "auto id"
        string from "previous status, null on create"
        string to "new status"
        string byUid "caller uid or system"
        string byRole "rider | driver | system"
        string reason "optional"
        timestamp at "server timestamp"
    }
    DRIVER_LOCATIONS {
        string driverUid PK "doc id = driver uid"
        boolean online "online toggle"
        geopoint location "lat, lng"
        number heading "degrees"
        number speedMps "metres per second"
        number accuracyM "GPS accuracy"
        string activeTripId FK "ref trips, functions only"
        boolean isSimulated "demo driver"
        timestamp updatedAt "server timestamp"
    }
    STRIPE_EVENTS {
        string eventId PK "Stripe evt_ id = idempotency key"
        string type "e.g. payment_intent.succeeded"
        string paymentIntentId "pi_ id"
        string tripId FK "ref trips"
        boolean livemode "always false (test mode)"
        timestamp receivedAt "server timestamp"
        timestamp processedAt "server timestamp"
        timestamp expireAt "TTL, receivedAt + 30 days"
    }
```

### Legend

| Notation    | Meaning                                                                                                                                                                |
| ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `PK`        | The document ID. Firestore has no other primary key.                                                                                                                   |
| `FK`        | A **stored reference** (a document ID kept in a string field). Firestore does **not** enforce it: no cascades, no integrity check. Cloud Functions keep it consistent. |
| `map`       | A nested object inside the same document (no separate read).                                                                                                           |
| `\|\|--o{`  | One to zero-or-many. `\|o--o{`: zero-or-one to zero-or-many (a trip has no driver while `searching`).                                                                  |
| `\|\|--o\|` | One to zero-or-one (the app creates a location doc only for drivers, and the server-side accept check requires role `driver`; the rules check ownership, not role).                                                                                                |
| `\|\|--\|{` | One to one-or-many (every trip has at least its creation entry).                                                                                                       |

Everything in this diagram is *(planned)*.

---

## Collections

| Collection | Path | Doc ID | One document per | Written by | Read by | Notes |
|------------|------|--------|------------------|------------|---------|-------|
| Users | `users/{uid}` | Auth uid | signed-in user | the user (`role`, `displayName`); functions (`activeTripId`, `stripeCustomerId`) | the user | [Users_Model](Users/Users_Model.md) |
| Trips | `trips/{tripId}` | the app's `requestId` (one per tap, reused on retry) | ride request | **Cloud Functions only** | the trip's rider and driver; drivers see `searching` trips only once `payment.status` is `requires_capture` | [Trips_Model](Trips/Trips_Model.md), [Trips_State_Machine](Trips/Trips_State_Machine.md) |
| Status History | `trips/{tripId}/statusHistory/{entryId}` | auto ID | status change | **Cloud Functions only** | the trip's rider and driver | [Status_History_Model](Trips/Status_History/Status_History_Model.md) |
| Driver Locations | `driverLocations/{driverUid}` | driver uid | driver | that driver only (throttled); functions (`activeTripId`) | the driver; the rider on that driver's active trip | [Driver_Locations_Model](Driver_Locations/Driver_Locations_Model.md) |
| Stripe Events | `stripeEvents/{eventId}` | Stripe `evt_` ID | processed webhook event | `stripeWebhook` only | nobody (server only) | [Stripe_Events_Model](Stripe_Events/Stripe_Events_Model.md) |

This matches the outline in [Database](../Tech_Stack/Database.md), plus the two collections added for auditing and webhook idempotency.

---

## Write Matrix: client vs Cloud Functions

The rule of thumb: **the client writes only what it alone knows** (its own role, its own GPS position). Anything that involves money, another user, or a rule that must not be bypassed is written by a function using the Admin SDK, which ignores security rules.

| Data | Writer | Function | Why not the client |
|------|--------|----------|--------------------|
| `users.role`, `users.displayName` | client | — | Only affects the user's own doc |
| `users.activeTripId` | functions | `requestRide`, `updateTripStatus`, `completeTrip`, `cancelStaleRequests`, `stripeWebhook` (declined card) | A rider could otherwise claim someone else's trip |
| `users.stripeCustomerId` | functions | `requestRide` | Created with the Stripe secret key |
| Create a trip | functions | `requestRide` | Fare and PaymentIntent are computed server-side |
| `trips.driverId` + `accepted` | functions | `updateTripStatus` | Transaction stops two drivers accepting the same trip |
| `arrived`, `in_progress`, rider/driver cancel | functions | `updateTripStatus` | Only legal transitions ([Trips_State_Machine](Trips/Trips_State_Machine.md)) |
| `completed`, `fare.finalCents`, capture | functions | `completeTrip` | Moves money |
| System cancel (`no_driver`, `payment_not_authorized`) | functions | `cancelStaleRequests` (scheduled, every minute); `stripeWebhook` on a declined card while `searching` | No user is present to do it |
| `trips.etaSeconds`, `etaUpdatedAt` | functions | `updateTripStatus` (set on accept and on start; `0` on arrived; `null` on cancel), `completeTrip` (`null`), and `refreshTripEta` in between (only the assigned driver may call it; server-side minimum interval) | Routes API key is server-only. `getRoute` stays a read-only preview. |
| `trips.payment.status` | functions | `requestRide` (`requires_payment_method`), `stripeWebhook` (`requires_capture`, plus a backup write of every later value), `completeTrip` (`succeeded` / `failed`), cancels (`canceled`) | Comes from Stripe. Each function writes the new value only **after** its Stripe call succeeds. Order `requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`; never moves backwards. Drivers see a trip only once it is `requires_capture`. |
| `statusHistory/*` | functions | same transaction as each status change | Audit trail must be trustworthy |
| `driverLocations/{uid}` position fields | client (driver) | — | High-frequency; a function hop would add latency and cost |
| `driverLocations.activeTripId` | functions | `updateTripStatus` (accept, cancel), `completeTrip` | Drives the rider's read permission |
| `stripeEvents/*` | functions | `stripeWebhook` | Idempotency record |

---

## Modeling Choices (NoSQL, not SQL)

| Choice | Why |
|--------|-----|
| **Stored references, no joins** | Firestore can't join. The rider screen listens to one trip doc and one driverLocations doc: two listeners, no join. |
| **Denormalize what a screen needs** | `pickup.address`, `route.polyline` and `fare` live on the trip, so the trip screen renders from one document read. |
| **Doc ID = uid for 1:1 data** | `users/{uid}` and `driverLocations/{uid}` are found without a query, and rules compare the doc ID to `request.auth.uid`. |
| **Driver location is its own collection** | It is written every ~5 s. Putting it on `users` or `trips` would wake every listener of that doc on each write and mix high-frequency data with data that rarely changes. |
| **Server timestamps** | `serverTimestamp()` avoids wrong phone clocks. Rules can compare against `request.time`. |
| **Money in integer cents** | No floating-point rounding (`0.1 + 0.2`). Matches Stripe's `amount` field. |
| **Status history as a subcollection** | Unbounded list; a subcollection keeps the trip doc small (1 MiB doc limit) and is only read when needed. |
| **`requestExpiresAt` on the trip** | Lets `cancelStaleRequests` run one simple indexed query instead of computing times. |

---

## Cost per Trip (rough, one 20-minute ride)

| Operation | Count | Notes |
|-----------|-------|-------|
| Trip writes | ~8 | create, payment authorized (`requires_capture`), accepted, arrived, in_progress, completed, payment `succeeded`, and the webhook's backup write of `succeeded` |
| Status history writes | ~5 | one per transition |
| ETA writes | ≤ 40 | `refreshTripEta`: client asks every 30 s *and* after 200 m; server minimum 20 s |
| Driver location writes | **~240** (vs 1,200 unthrottled) | (every 5 s *and* at least 20 m moved) *or* a 30 s heartbeat, see [Driver_Locations_Model](Driver_Locations/Driver_Locations_Model.md). An idle online driver adds about 2 writes a minute. |
| Rider listener reads | ~240 + ~48 | one read per location write, one per trip update |
| Driver listener reads | ~48 | trip doc updates |
| Stripe events | ~2 to 3 | per event: 1 read (existence check) + 1 write (event doc); its trip update is counted under trip writes |

So roughly **290 writes and 340 reads per trip** with throttling, against ~1,250 writes and ~1,300 reads without it. Location dominates, which is why throttling is the main cost lever.

---

## Open Decisions

None. Everything is either in **Decided** below or deferred to **Known Gaps Before Play Store Submission**.

### Decided

| Decision | Outcome | Date |
|----------|---------|------|
| Trip statuses | `searching`, `accepted`, `arrived`, `in_progress`, `completed`, `cancelled`; no `expired` (timeouts are system cancels) | 2026-12-08 |
| Who writes `etaSeconds` (decision #7, numbering from [Tech Stack](../Tech_Stack/README.md)) | A dedicated `refreshTripEta` callable. Only the assigned driver can call it, with a server-side minimum interval. `getRoute` stays a read-only preview. | 2026-12-08 |
| Final fare | Upfront pricing: `finalCents = estimateCents`, so the capture never exceeds the hold | 2026-12-08 |
| Who may read `driverLocations` | Only the rider on that driver's active trip. Rules keep `list: false`. Location is personal data (Play Store **Data safety** form), and a friend tests as a real second user. | 2026-12-08 |
| Geohash / nearby cars | *(later phase)*, out of scope for the demo. `geohash` is removed from the allowed keys in [Driver_Locations_Security_Rules](Driver_Locations/Driver_Locations_Security_Rules.md); the field, query and index are marked later phase. | 2026-12-08 |
| Driver declines | Hide the request card locally. No field, no endpoint. | 2026-12-08 |
| Request timeout | 2 minutes from creation (`requestExpiresAt = createdAt + 2 min`), not reset when the card is authorized. Known limitation in [Trips_Model](Trips/Trips_Model.md). | 2026-12-08 |
| Fare formula | `max(600, 250 + 120 per km + 30 per minute)`, integer USD cents ([05-Code](../Architecture/05-Code.md)) | 2026-12-08 |
| Shared pure logic | `src/lib/` in the app (state machine, throttle, fare), copied to `functions/src/shared/` by a prebuild script; no npm workspace | 2026-12-08 |
| Stale online drivers | A driver whose `driverLocations.updatedAt` is more than 60 s old is treated as offline: a read-side rule only, used by the rider's screen and by the accept check in `updateTripStatus`. No scheduled cleanup. | 2026-12-08 |
| `payment.status` writer | The function writes the new status only after its Stripe call succeeds; `stripeWebhook` writes the same value as a backup and never moves it backwards (`requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`, last three terminal). A failed Stripe cancel leaves the status, is logged and is fixed by hand. | 2026-12-08 |
| Declined card while `searching` | Cancelled on the first decline by `stripeWebhook` (`cancelledBy: 'system'`, `cancelReason: 'payment_not_authorized'`). `failed` now means only a failed capture in `completeTrip`. | 2026-12-08 |
| `requestRide` retries | The app sends a `requestId` (one per tap, reused on retry), used as the trip doc ID. A retry returns the existing trip. Stripe customer idempotency key `'customer-' + uid`. | 2026-12-08 |
| Driver heartbeat | While online, the driver app writes `driverLocations` at least every 30 s even when not moving, so a parked driver stays inside the 60 s rule. | 2026-12-08 |
| Unpaid requests | `payment.status` starts as `requires_payment_method`. Drivers see a `searching` trip only once it is `requires_capture`. | 2026-12-08 |


### Known Gaps Before Play Store Submission

Deferred by the user on 2026-12-08 to the pre-release phase. They are **not built for the demo** and must be settled before a Play Store submission, mainly for the **Data safety** form and the account-deletion policy.

| Gap | What's open | Where it's noted |
|-----|-------------|------------------|
| Open-request privacy | Drivers see the exact pickup, dropoff and rider name of a paid `searching` trip. A fix: a reduced `openRequests` collection with an approximate pickup until accept. | [Trips_Security_Rules](Trips/Trips_Security_Rules.md) |
| Account deletion | An in-app deletion path (a function), what it removes (user, trips, history, location), and whether anonymous-only accounts count | [Users_Security_Rules](Users/Users_Security_Rules.md) |
| Data retention | How long trips, `statusHistory` and pickup/dropoff locations are kept. Only `stripeEvents` has a TTL (30 days). | [Trips_Model](Trips/Trips_Model.md), [Status_History_Model](Trips/Status_History/Status_History_Model.md) |
| Location breadcrumbs | Only the latest driver position is stored. Whether to keep a trail (e.g. for disputes), and for how long. | [Driver_Locations_Model](Driver_Locations/Driver_Locations_Model.md) |

---

## Folder Map

- `Users/`: [Users_Model](Users/Users_Model.md) · [Users_Security_Rules](Users/Users_Security_Rules.md) · [Users_Queries_And_Indexes](Users/Users_Queries_And_Indexes.md)
- `Trips/`: [Trips_Model](Trips/Trips_Model.md) · [Trips_Security_Rules](Trips/Trips_Security_Rules.md) · [Trips_Queries_And_Indexes](Trips/Trips_Queries_And_Indexes.md) · [Trips_State_Machine](Trips/Trips_State_Machine.md)
  - `Trips/Status_History/`: [Status_History_Model](Trips/Status_History/Status_History_Model.md) · [Status_History_Security_Rules](Trips/Status_History/Status_History_Security_Rules.md) · [Status_History_Queries_And_Indexes](Trips/Status_History/Status_History_Queries_And_Indexes.md)
- `Driver_Locations/`: [Driver_Locations_Model](Driver_Locations/Driver_Locations_Model.md) · [Driver_Locations_Security_Rules](Driver_Locations/Driver_Locations_Security_Rules.md) · [Driver_Locations_Queries_And_Indexes](Driver_Locations/Driver_Locations_Queries_And_Indexes.md)
- `Stripe_Events/`: [Stripe_Events_Model](Stripe_Events/Stripe_Events_Model.md) · [Stripe_Events_Security_Rules](Stripe_Events/Stripe_Events_Security_Rules.md) · [Stripe_Events_Queries_And_Indexes](Stripe_Events/Stripe_Events_Queries_And_Indexes.md)

---

## Talking Points

- "Why can't the app write trip status?" The rules deny every client write to `trips`. Status changes go through a function that checks the state machine and moves money in the same step.
- "How do you stop two drivers accepting the same ride?" `updateTripStatus` runs in a Firestore transaction: it reads the trip, checks `status == 'searching'`, and writes `accepted` + `driverId`. The second driver's transaction retries, sees `accepted`, and fails.
- "What does a trip cost you in Firestore?" About 290 writes with throttling, and location is over 80% of it.
- "What happens if Stripe sends the same webhook twice?" `stripeEvents/{evt_id}` is created in a transaction; the second time it already exists and the event is skipped.

---

## Related Notes

- [Database](../Tech_Stack/Database.md)
- [Backend](../Tech_Stack/Backend.md)
- [Testing](../Tech_Stack/Testing.md)
- [Trips_State_Machine](Trips/Trips_State_Machine.md)
- [Tech Stack](../Tech_Stack/README.md)
