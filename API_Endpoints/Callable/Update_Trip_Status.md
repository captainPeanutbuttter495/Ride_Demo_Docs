---
title: "updateTripStatus"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, trips, state-machine]
---

# updateTripStatus

The only way the app changes a trip's status, except completion. It covers accepting, arriving, starting and cancelling. Every call checks `canTransition(from, to)` and the caller's right to make that move, in one Firestore transaction.

*(planned)*

---

## Summary

| | |
|---|---|
| Type | Callable (`onCall`) |
| Called by | Driver (accept, arrive, start, cancel); rider (cancel) |
| Secrets | `STRIPE_SECRET_KEY` (cancel), `ROUTES_API_KEY` (ETA on accept and start) |
| Writes | `trips/{tripId}`, `statusHistory`, `users/{uid}.activeTripId` (rider and driver), `driverLocations/{driverId}.activeTripId` |
| External | Routes API (accept: ETA to pickup; start: ETA to dropoff); Stripe `paymentIntents.cancel` (cancel) |
| State machine | `searching → accepted → arrived → in_progress`; `searching / accepted / arrived → cancelled` |

`completed` is **not** accepted here. It moves money, so it has its own function, [Complete_Trip](Complete_Trip.md). `to: 'completed'` fails input validation → `invalid-argument / validation_error`.

---

## Request / Response

```ts
export interface UpdateTripStatusInput {
  tripId: string;
  to: 'accepted' | 'arrived' | 'in_progress' | 'cancelled';
  reason?: string;          // cancel only, free text ≤ 200 chars, stored as cancelReason
}

export interface UpdateTripStatusOutput {
  tripId: string;
  status: TripStatus;       // the new status
}
```

`cancelledBy` is **never** an input. It comes from the caller's role on the trip.

**`cancelReason` values in use:**

| Value | Set by |
|-------|--------|
| `rider_cancelled` | Default for a rider cancel |
| `driver_cancelled` | Default for a driver cancel |
| `payment_cancelled` | The rider app, when the rider closes PaymentSheet without paying ([Request_Ride](Request_Ride.md)) |
| `payment_not_authorized` | System: a declined card ([Stripe_Webhook](../HTTPS/Stripe_Webhook.md)) or a card never confirmed ([Cancel_Stale_Requests](../Scheduled/Cancel_Stale_Requests.md)) |
| `no_driver` | System: no driver accepted in time ([Cancel_Stale_Requests](../Scheduled/Cancel_Stale_Requests.md)) |

The app may send other free text as `reason`, but it uses these values.

## Validation

- `tripId`: non-empty string, ≤ 128 chars (Firestore doc ID).
- `to`: one of the four values above; `'completed'` or anything else → `invalid-argument / validation_error`.
- `reason`: optional, string ≤ 200 chars, only accepted with `to: 'cancelled'`; sent with any other `to` → `validation_error`.

---

## Caller and Auth Check: Who May Do What

Signed in (`not_signed_in`), then per transition, from the transition table in [Trips_State_Machine](../../Database/Trips/Trips_State_Machine.md):

| `to` | From | Caller must be | Extra preconditions | Writes (same transaction) |
|------|------|----------------|---------------------|---------------------------|
| `accepted` | `searching` | any user with `role == 'driver'` | `payment.status == 'requires_capture'`; caller has no `activeTripId`; `driverLocations/{uid}.online == true` **and** `updatedAt` within the last 60 s (a stale driver counts as offline, decided 2026-12-08) | `driverId`, `driverName` (from `users.displayName`), `acceptedAt`; driver `users.activeTripId`; `driverLocations.activeTripId`; first `etaSeconds` + `etaUpdatedAt` |
| `arrived` | `accepted` | the assigned driver | — | `arrivedAt`, `etaSeconds: 0` |
| `in_progress` | `arrived` | the assigned driver | — | `startedAt`; `etaSeconds` + `etaUpdatedAt` to the dropoff (first value computed here; `null` if the Routes call failed) |
| `cancelled` | `searching` | the rider | — | `cancelledBy: 'rider'`, `cancelReason` (default `rider_cancelled`), `cancelledAt`, `etaSeconds: null`; clear rider `activeTripId`. `payment.status` is written **after** the Stripe cancel succeeds (step 5) |
| `cancelled` | `accepted`, `arrived` | the rider or the assigned driver | — | `cancelledBy` = caller's role, `cancelReason` (default `rider_cancelled` / `driver_cancelled`), `cancelledAt`, `etaSeconds: null`; clear both `users.activeTripId` and `driverLocations.activeTripId`. `driverId` and `driverName` are **kept** |

Every row also writes `updatedAt` and a statusHistory entry `{ from, to, byUid, byRole, reason }`.

- **A rider can't accept their own trip.** No separate check or reason is needed: the rider has `role == 'rider'` (`wrong_role`), and can't switch role while their `activeTripId` is set ([Users_Security_Rules](../../Database/Users/Users_Security_Rules.md)). Even a rider-turned-driver would still hit `active_trip_exists`.
- **A cancelled trip keeps `driverId` and `driverName`** after a cancel from `accepted` / `arrived` (default set 2026-12-08). The driver can still read the trip, and the history shows who was driving when it was cancelled.

There is no cancel from `in_progress` (the demo ends a started trip with `completed`). There is also **no decline transition**: a driver declining a request is app-only (the card is hidden locally), with no endpoint and no field (decided 2026-12-08).

---

## Behavior

Checks run in the one order shared by every trip callable ([Error_Envelope](../Error_Envelope.md)): trip exists → who → state → payment → external calls.

1. `requireAuth`, validate input.
2. **Pre-check (outside the transaction, fail fast):** read the trip, the caller's `users` doc and, on accept, `driverLocations/{uid}`, then run checks a–d below. A request that would fail never costs a Routes call.
3. **Accept and start only:** compute the ETA with the shared helper (the same one [Refresh_Trip_Eta](Refresh_Trip_Eta.md) uses), still **before** the transaction. Accept: driver → pickup. Start: driver → dropoff. If the Routes call fails, the transition **still succeeds** with `etaSeconds: null`; the driver app's next `refreshTripEta` fills it in.
4. **Transaction:** re-read the same docs and re-run checks a–d in the same order (the trip may have changed since step 2), then write the trip, history and pointers listed above.
   - **a. Trip exists:** `trip_not_found`.
   - **b. Who:**
     - Accept: the caller's `role == 'driver'` (`wrong_role`).
     - Others: the caller is `riderId` or `driverId`, and `arrived` / `in_progress` need the caller to be `driverId` (`not_trip_participant`).
   - **c. State:**
     - Accept: `status == 'searching'`. Otherwise `trip_already_accepted` if a driver is set (the race the app must explain), or `illegal_transition` if the trip is cancelled. Then `active_trip_exists`, then `driver_offline`.
     - Others: `canTransition(trip.status, to)` (`illegal_transition`).
   - **d. Payment (accept only):** `payment.status == 'requires_capture'` (`payment_not_authorized`). This check matters even though drivers can't *see* unpaid trips: a driver could still send a guessed `tripId`.
5. Cancel only, **after** commit: `paymentIntents.cancel(paymentIntentId, { idempotencyKey: 'cancel-' + tripId })`. This releases the hold. **On success, write `payment.status: 'canceled'`** (decided 2026-12-08: the function writes the payment status only after its Stripe call succeeds; the `payment_intent.canceled` webhook writes the same value again as a backup). **On failure**, the trip stays `cancelled` and `payment.status` stays as it was, which is still true, because Stripe still holds the card. The error is logged and cleaned up by hand in the Stripe dashboard; there is no retry queue. The stored status is never ahead of Stripe.
6. Return `{ tripId, status }`.

**The accept race:** two drivers tap Accept together. Both transactions read `searching`; Firestore commits one, and the other retries, now reads `accepted`, and fails with `trip_already_accepted`. No lock is needed.

---

## Outcomes

`200 { tripId, status }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `not-found/trip_not_found` · `permission-denied/wrong_role` · `permission-denied/not_trip_participant` · `failed-precondition/illegal_transition` · `failed-precondition/trip_already_accepted` · `failed-precondition/driver_offline` · `already-exists/active_trip_exists` · `failed-precondition/payment_not_authorized` (accept only). See [Error_Envelope](../Error_Envelope.md).

---

## Sequence: accept

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant D as Driver app
    participant Fn as updateTripStatus
    participant G as Routes API
    participant DB as Firestore
    participant R as Rider app
    D->>Fn: { tripId, to: 'accepted' }
    Fn->>DB: pre-check: read trip, user, driverLocation
    Fn->>G: ETA driver → pickup
    G-->>Fn: durationSeconds
    Fn->>DB: transaction: re-read and re-check
    alt searching, requires_capture, driver free, online and fresh (≤ 60 s)
        Fn->>DB: write accepted, driverId, ETA, history, both activeTripIds
        Fn-->>D: { status: 'accepted' }
        DB-)R: trip listener: accepted + driverName + ETA
    else already accepted
        Fn-->>D: failed-precondition / trip_already_accepted
    end
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid / dashed arrow | Call / response |
| Open arrow | Realtime listener update |
| `alt` box | The two outcomes of the transaction |

---

## Example

```json
// driver accepts
{ "tripId": "Tq7vB2nXc9", "to": "accepted" }
→ { "tripId": "Tq7vB2nXc9", "status": "accepted" }

// rider cancels
{ "tripId": "Tq7vB2nXc9", "to": "cancelled", "reason": "Changed my plans" }
→ { "tripId": "Tq7vB2nXc9", "status": "cancelled" }
```

---

## Talking Points

- "Why one function for four transitions?" They share the same checks (load, `canTransition`, participant, history), and the state machine table is the spec. `completeTrip` is separate because it captures money.
- "Why does the server decide `cancelledBy`?" A rider could otherwise send `cancelledBy: 'driver'` to blame the driver.

---

## Related Notes

- [API Endpoints](../README.md)
- [Trips_State_Machine](../../Database/Trips/Trips_State_Machine.md)
- [Trips_Model](../../Database/Trips/Trips_Model.md)
- [Status_History_Model](../../Database/Trips/Status_History/Status_History_Model.md)
- [Driver_Locations_Model](../../Database/Driver_Locations/Driver_Locations_Model.md)
- [Complete_Trip](Complete_Trip.md)
- [Refresh_Trip_Eta](Refresh_Trip_Eta.md)
- [Error_Envelope](../Error_Envelope.md)
