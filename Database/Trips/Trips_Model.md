---
title: "Trips Model"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips]
---

# Trips Model

One document per ride request: the center of the data model. Both apps render their trip screens from this single document through a realtime listener. **Only Cloud Functions write it**, because it holds the status, the fare and the payment.

*(planned)*

---

## Path and Document ID

| | |
|---|---|
| Path | `trips/{tripId}` |
| Doc ID | The app's `requestId` (one per Request Ride tap, reused on retry), used by `requestRide` as the trip ID. A retried request returns the existing trip and creates nothing. |
| Subcollection | `statusHistory/{entryId}`, see [Status_History_Model](Status_History/Status_History_Model.md) |
| Lifetime | Kept after `completed` / `cancelled` for history and the Trip Complete screen. How long trips (with their pickup and dropoff locations) are kept is a **Known gap, to settle before a Play Store submission** (not built for the demo; see [Data Model](../Database_Overview.md)). |

---

## Fields

| Field | Type | Required | Written by | Notes |
|-------|------|----------|------------|-------|
| `riderId` | string (FK `users`) | yes | `requestRide` | Caller's uid |
| `riderName` | string | yes | `requestRide` | Copied from `users.displayName` so the driver never reads the rider's user doc |
| `driverId` | string (FK `users`) \| null | yes | `updateTripStatus` (accept) | `null` while `searching` |
| `driverName` | string \| null | yes | `updateTripStatus` (accept) | Denormalized, same reason. If the driver cancels after accepting, `driverId` and `driverName` are **kept** (the trip records who cancelled). |
| `status` | `TripStatus` | yes | `requestRide`, `updateTripStatus`, `completeTrip`, `cancelStaleRequests`, `stripeWebhook` (declined card while `searching`) | See [Trips_State_Machine](Trips_State_Machine.md) |
| `pickup` | `{ location: GeoPoint, address: string }` | yes | `requestRide` | Rider's position at request time. `address` comes from `expo-location` reverse geocoding on the device, falling back to the coordinates as text (`'lat, lng'`). |
| `dropoff` | `{ location: GeoPoint, address: string }` | yes | `requestRide` | Tapped on the map. `address` comes from `expo-location` reverse geocoding on the device, falling back to the coordinates as text (`'lat, lng'`). |
| `route` | `{ polyline: string, distanceMeters: number, durationSeconds: number }` | yes | `requestRide` | From the Routes API (pickup to dropoff). `polyline` is Google's encoded polyline. |
| `fare` | `{ estimateCents: number, finalCents: number \| null, currency: 'usd' }` | yes | `requestRide`, `completeTrip` | Integer cents. Formula: `max(600, 250 + 120 per km + 30 per minute)` from `route` (see [05-Code](../../Architecture/05-Code.md)). **Upfront pricing:** the estimate is computed at request, and `completeTrip` sets `finalCents = estimateCents`. The capture can never exceed the hold. |
| `etaSeconds` | number \| null | yes | `updateTripStatus` (accept, start), `refreshTripEta` | To pickup while `accepted` (set on accept), `0` on `arrived`, to dropoff while `in_progress` (set on start), `null` on complete or cancel. Accept and start use the shared ETA helper; if its Routes call fails, the transition still succeeds with `null`. Only the assigned driver can call `refreshTripEta`, and the server enforces a minimum interval using `etaUpdatedAt`. |
| `etaUpdatedAt` | timestamp \| null | yes | functions | Lets the app count down between refreshes |
| `payment` | `{ paymentIntentId: string, status: PaymentStatus }` | yes | `requestRide`, `completeTrip`, the cancel paths, `stripeWebhook` (backup) | `requires_payment_method` when created (the app hasn't confirmed the card yet). `requires_capture` once the hold is authorized (`amount_capturable_updated` webhook); **only then can drivers see the trip**. Then `succeeded` (capture), `canceled` (cancel) or `failed` (a failed capture in `completeTrip` only). **Writer rule:** the function writes the new status only **after** its Stripe call succeeds; `stripeWebhook` writes the same value again as a backup. Order: `requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`; the last three are terminal and none overwrites another, so nothing ever moves backwards. If a Stripe cancel fails, the status stays as it was, is logged, and is fixed by hand. |
| `cancelledBy` | `'rider' \| 'driver' \| 'system'` \| null | yes | `updateTripStatus`, `cancelStaleRequests`, `stripeWebhook` | `system` = `cancelStaleRequests` (timeout) or `stripeWebhook` (card declined while `searching`) |
| `cancelReason` | string \| null | yes | `updateTripStatus`, `cancelStaleRequests`, `stripeWebhook` | e.g. `no_driver`, `payment_not_authorized`, `rider_cancelled`, `payment_cancelled` (the rider closed PaymentSheet without paying; the app sends the normal rider cancel from `searching`) |
| `isSimulated` | boolean | yes | `requestRide` | `true` when the demo driver (`simulateDriver`, a rider-started callable, *(later phase)*) serves it. `false` until that phase ships. |
| `requestExpiresAt` | timestamp | yes | `requestRide` | `createdAt + 2 min`. `cancelStaleRequests` cancels `searching` trips past it. **Known limitation:** the clock starts before the card is authorized and is not reset at authorization, so time spent in PaymentSheet shortens the driver search. |
| `createdAt` | timestamp | yes | `requestRide` | Server timestamp |
| `acceptedAt`, `arrivedAt`, `startedAt`, `completedAt`, `cancelledAt` | timestamp \| null | yes | the function doing that transition (`cancelledAt` also by `stripeWebhook`) | One per milestone, for the receipt and analytics |
| `updatedAt` | timestamp | yes | every write | Server timestamp |

```ts
export type TripStatus =
  | 'searching' | 'accepted' | 'arrived' | 'in_progress' | 'completed' | 'cancelled';

export type PaymentStatus =
  | 'requires_payment_method' | 'requires_capture' | 'succeeded' | 'canceled' | 'failed';

export interface Place { location: GeoPoint; address: string; }

export interface TripDoc {
  riderId: string;
  riderName: string;
  driverId: string | null;
  driverName: string | null;
  status: TripStatus;
  pickup: Place;
  dropoff: Place;
  route: { polyline: string; distanceMeters: number; durationSeconds: number };
  fare: { estimateCents: number; finalCents: number | null; currency: 'usd' };
  etaSeconds: number | null;
  etaUpdatedAt: Timestamp | null;
  payment: { paymentIntentId: string; status: PaymentStatus };
  cancelledBy: 'rider' | 'driver' | 'system' | null;
  cancelReason: string | null;
  isSimulated: boolean;
  requestExpiresAt: Timestamp;
  createdAt: Timestamp;
  acceptedAt: Timestamp | null;
  arrivedAt: Timestamp | null;
  startedAt: Timestamp | null;
  completedAt: Timestamp | null;
  cancelledAt: Timestamp | null;
  updatedAt: Timestamp;
}
```

---

## Example Document (in progress)

`trips/Tq7vB2nXc9`

```json
{
  "riderId": "k3Jd8sQ2xYb9LmN4F2A",
  "riderName": "Rider 4F2A",
  "driverId": "Zp0aW1eR5tY6uI7oP8C1",
  "driverName": "Driver P8C1",
  "status": "in_progress",
  "pickup":  { "location": { "latitude": 34.2410, "longitude": -118.5290 }, "address": "18111 Nordhoff St" },
  "dropoff": { "location": { "latitude": 34.2165, "longitude": -118.5540 }, "address": "Reseda Blvd & Vanowen St" },
  "route": { "polyline": "a~l~Fjk~uOwHJy@P...", "distanceMeters": 4820, "durationSeconds": 660 },
  "fare": { "estimateCents": 1158, "finalCents": null, "currency": "usd" },
  "etaSeconds": 420,
  "etaUpdatedAt": "2026-12-10T18:14:02Z",
  "payment": { "paymentIntentId": "pi_3Q1a2B3c4D", "status": "requires_capture" },
  "cancelledBy": null,
  "cancelReason": null,
  "isSimulated": false,
  "requestExpiresAt": "2026-12-10T18:07:40Z",
  "createdAt": "2026-12-10T18:05:40Z",
  "acceptedAt": "2026-12-10T18:06:05Z",
  "arrivedAt": "2026-12-10T18:10:31Z",
  "startedAt": "2026-12-10T18:11:50Z",
  "completedAt": null,
  "cancelledAt": null,
  "updatedAt": "2026-12-10T18:14:02Z"
}
```

---

## Relationships

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    USERS ||--o{ TRIPS : "requests (riderId)"
    USERS |o--o{ TRIPS : "drives (driverId)"
    TRIPS ||--|{ STATUS_HISTORY : "subcollection"
    TRIPS ||--o{ STRIPE_EVENTS : "payment events (tripId)"
    DRIVER_LOCATIONS |o--o| TRIPS : "activeTripId"

    TRIPS {
        string tripId PK "requestId from the app"
        string riderId FK "ref users"
        string driverId FK "ref users, null while searching"
        string status "TripStatus"
        map pickup "location + address"
        map dropoff "location + address"
        map route "polyline, distanceMeters, durationSeconds"
        map fare "estimateCents, finalCents, currency"
        number etaSeconds "throttled"
        map payment "paymentIntentId, status"
        string cancelledBy "rider | driver | system"
        timestamp requestExpiresAt "createdAt + 2 min"
        timestamp createdAt "server timestamp"
    }
```

### Legend

| Notation | Meaning |
|----------|---------|
| `PK` / `FK` | Doc ID / stored reference (not enforced by Firestore) |
| `map` | Nested object in the same doc |
| `\|o--o{` | A trip has no driver until it is accepted |
| `\|\|--\|{` | Every trip has at least one history entry (its creation) |

Some fields (names, milestone timestamps) are left out of the diagram for space; the fields table is complete. All *(planned)*.

---

## Who Writes, Who Reads

| Actor | Read | Write |
|-------|------|-------|
| The rider (`riderId`) | yes | **no**: calls `requestRide`, `updateTripStatus` (cancel) |
| The assigned driver (`driverId`) | yes | **no**: calls `updateTripStatus`, `completeTrip`, `refreshTripEta` |
| Any driver | only while `status == 'searching'` **and** `payment.status == 'requires_capture'` | no |
| Everyone else | no | no |
| Cloud Functions | yes | yes (Admin SDK) |

---

## Talking Points

- **One doc per screen:** the rider trip screen needs the trip doc plus one `driverLocations` doc, nothing else. That's why addresses, names, route and fare are copied onto the trip.
- **Hidden until paid:** a new trip is `searching` but invisible to drivers until Stripe confirms the hold (`payment.status` becomes `requires_capture`). No driver can accept a ride whose card never authorized.
- **Price is fixed at request (upfront pricing):** `fare.estimateCents` is computed on the server from the Routes API result, and the final charge equals it. The client never sends a price. With manual capture you can't capture more than you authorized, so a metered fare would need a cap or a bigger hold.
- **Why `requestExpiresAt` instead of computing `createdAt + 2 min` in the query:** Firestore queries compare a field to a value; they can't do arithmetic on fields.
- Accepting a trip is a **transaction** (read status, check `searching`, write `accepted`), so two drivers can't both win.

---

## Related Notes

- [Trips_State_Machine](Trips_State_Machine.md)
- [Trips_Security_Rules](Trips_Security_Rules.md)
- [Trips_Queries_And_Indexes](Trips_Queries_And_Indexes.md)
- [Status_History_Model](Status_History/Status_History_Model.md)
- [Stripe_Events_Model](../Stripe_Events/Stripe_Events_Model.md)
- [Data Model](../Database_Overview.md)
- [Backend](../../Tech_Stack/Backend.md)
