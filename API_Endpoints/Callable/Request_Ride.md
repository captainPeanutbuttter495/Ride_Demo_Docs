---
title: "requestRide"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, stripe, trips]
---

# requestRide

Creates a trip in `searching` and a Stripe PaymentIntent with `capture_method: manual`. It returns the PaymentIntent's client secret so the app can show PaymentSheet and **authorize** the card. The card is charged later, by [[Complete_Trip]].

*(planned)*

---

## Summary

| | |
|---|---|
| Type | Callable (`onCall`) |
| Called by | Rider |
| Secrets | `ROUTES_API_KEY`, `STRIPE_SECRET_KEY` |
| Writes | `trips/{tripId}` (create), `trips/{tripId}/statusHistory/{id}`, `users/{uid}.activeTripId`, `users/{uid}.stripeCustomerId` (first ride) |
| External | Routes API `computeRoutes`; Stripe `customers.create` (first ride), `paymentIntents.create` |
| State machine | `[*] → searching` ([[Trips_State_Machine]]) |

---

## Caller and Auth Check

| Check | Failure |
|-------|---------|
| Signed in | `unauthenticated / not_signed_in` |
| `users/{uid}` exists with `role == 'rider'` | `permission-denied / wrong_role` |
| `users/{uid}.activeTripId == null` (re-checked inside the transaction) | `already-exists / active_trip_exists` |

---

## Request / Response

```ts
export interface RequestRideInput {
  pickup: LatLngAddress;      // { lat, lng, address }
  dropoff: LatLngAddress;
  simulated?: boolean;        // demo: serve with simulateDriver (later phase); sets trips.isSimulated
}

export interface RequestRideOutput {
  tripId: string;
  fare: { estimateCents: number; currency: 'usd' };
  paymentIntentClientSecret: string;   // for PaymentSheet (decision #6, decided 2026-12-08)
}
```

The client sends **no price and no route**. Both are recomputed on the server.

## Validation

- Coordinates in range; `address` a non-empty string, ≤ 200 chars.
- Pickup and dropoff more than ~20 m apart.

---

## Behavior

1. Checks above (outside the transaction, for a fast failure).
2. **Routes API** pickup → dropoff (same call as [[Get_Route]]); `computeFare()` → `estimateCents`. Failure → `routes_unavailable`.
3. Generate the trip ID up front (`db.collection('trips').doc()`), so Stripe metadata can carry it.
4. **Stripe**, before the transaction:
   - If `users.stripeCustomerId` is null: `customers.create({ metadata: { uid } })`.
   - `paymentIntents.create({ amount: estimateCents, currency: 'usd', customer, capture_method: 'manual', metadata: { tripId, riderId: uid } }, { idempotencyKey: 'request-' + tripId })`.
   - `metadata.tripId` is **required**: [[Stripe_Webhook]] finds the trip through it.
   - Failure → `payment_failed`.
5. **Transaction**:
   - Re-read `users/{uid}`; if `activeTripId` is now set → `active_trip_exists`. Then cancel the PaymentIntent just created, after the transaction (it was never authorized, so nothing is held).
   - Create `trips/{tripId}` (fields below).
   - Write a statusHistory entry `{ from: null, to: 'searching', byUid: uid, byRole: 'rider' }`.
   - Update `users/{uid}`: `activeTripId`, `stripeCustomerId` (if new), `updatedAt`.
6. Return `{ tripId, fare, paymentIntentClientSecret }`.

### Trip document written

| Field | Value |
|-------|-------|
| `riderId` / `riderName` | `uid` / copied from `users.displayName` |
| `driverId`, `driverName` | `null` |
| `status` | `searching` |
| `pickup`, `dropoff` | `{ location: GeoPoint(lat, lng), address }` |
| `route` | `{ polyline, distanceMeters, durationSeconds }` from step 2 |
| `fare` | `{ estimateCents, finalCents: null, currency: 'usd' }` |
| `etaSeconds`, `etaUpdatedAt` | `null` |
| `payment` | `{ paymentIntentId, status: 'requires_payment_method' }` |
| `cancelledBy`, `cancelReason` | `null` |
| `isSimulated` | `input.simulated ?? false` |
| `requestExpiresAt` | now + 2 min. **Not reset** when the card is authorized (decided 2026-12-08). |
| `createdAt`, `updatedAt` | server timestamp |
| `acceptedAt` … `cancelledAt` | `null` |

**Unpaid trips are hidden from drivers** (decided 2026-12-08). The trip starts at `payment.status: 'requires_payment_method'`. The app confirms the card in PaymentSheet with `paymentIntentClientSecret`. Stripe then sends `payment_intent.amount_capturable_updated`, and [[Stripe_Webhook]] sets `requires_capture`. Only then does the trip match the drivers' query and rules (`status == 'searching' && payment.status == 'requires_capture'`). If the rider never confirms, [[Cancel_Stale_Requests]] cancels the trip at `requestExpiresAt` with `cancelReason: 'payment_not_authorized'`.

---

## Outcomes

`200 { tripId, fare, paymentIntentClientSecret }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `permission-denied/wrong_role` · `already-exists/active_trip_exists` · `unavailable/routes_unavailable` · `unavailable/payment_failed`. See [[Error_Envelope]].

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant App as Rider app
    participant Fn as requestRide
    participant G as Routes API
    participant S as Stripe API
    participant DB as Firestore
    App->>Fn: { pickup, dropoff }
    Fn->>DB: get users/{uid} (role, activeTripId)
    Fn->>G: computeRoutes
    G-->>Fn: route
    Fn->>S: paymentIntents.create (manual, metadata.tripId)
    S-->>Fn: pi_..., client_secret
    Fn->>DB: transaction: create trip, history, users.activeTripId
    Fn-->>App: { tripId, fare, paymentIntentClientSecret }
    App->>S: PaymentSheet confirm (authorize only)
    S-)DB: webhook amount_capturable_updated → payment.status requires_capture (via stripeWebhook)
    DB-)App: trip listener: searching, now visible to drivers
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid arrow | Synchronous call |
| Dashed arrow | Response |
| Open arrow (`-)`) | Asynchronous: a webhook or a listener update |

---

## Example

```json
// request
{ "pickup":  { "lat": 34.2410, "lng": -118.5290, "address": "18111 Nordhoff St" },
  "dropoff": { "lat": 34.2165, "lng": -118.5540, "address": "Reseda Blvd & Vanowen St" } }
// response
{ "tripId": "Tq7vB2nXc9", "fare": { "estimateCents": 1158, "currency": "usd" },
  "paymentIntentClientSecret": "pi_3Q1a2B3c4D_secret_xyz" }
```

---

## Talking Points

- **Why the Stripe call is outside the transaction:** Firestore may re-run a transaction body. A Stripe call inside it could create two PaymentIntents. The idempotency key covers a retried *function* call too.
- **Why the client secret is safe to return:** it can only confirm this one PaymentIntent. It can't change the amount or capture.
- **Why authorize, not charge:** the card is held when the ride is requested, charged when it completes, and released on cancel.

---

## Related Notes

- [[API_Endpoints/README|API Endpoints]]
- [[Trips_Model]]
- [[Trips_State_Machine]]
- [[Stripe_Webhook]]
- [[Complete_Trip]]
- [[Cancel_Stale_Requests]]
- [[Get_Route]]
- [[Error_Envelope]]
