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
| Secrets | `STRIPE_SECRET_KEY` (cancel), `ROUTES_API_KEY` (first ETA on accept) |
| Writes | `trips/{tripId}`, `statusHistory`, `users/{uid}.activeTripId` (rider and driver), `driverLocations/{driverId}.activeTripId` |
| External | Routes API (accept: first ETA); Stripe `paymentIntents.cancel` (cancel) |
| State machine | `searching → accepted → arrived → in_progress`; `searching / accepted / arrived → cancelled` |

`completed` is **not** accepted here. It moves money, so it has its own function, [[Complete_Trip]]. `to: 'completed'` → `illegal_transition`.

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

---

## Who May Do What

From the transition table in [[Trips_State_Machine]]:

| `to` | From | Caller must be | Extra preconditions | Writes (same transaction) |
|------|------|----------------|---------------------|---------------------------|
| `accepted` | `searching` | any user with `role == 'driver'` | `payment.status == 'requires_capture'`; caller has no `activeTripId`; `driverLocations/{uid}.online == true` **and** `updatedAt` within the last 60 s (a stale driver counts as offline, decided 2026-12-08); caller ≠ `riderId` | `driverId`, `driverName` (from `users.displayName`), `acceptedAt`; driver `users.activeTripId`; `driverLocations.activeTripId`; first `etaSeconds` + `etaUpdatedAt` |
| `arrived` | `accepted` | the assigned driver | — | `arrivedAt`, `etaSeconds: 0` |
| `in_progress` | `arrived` | the assigned driver | — | `startedAt`; ETA switches to the dropoff (first value computed here) |
| `cancelled` | `searching` | the rider | — | `cancelledBy: 'rider'`, `cancelReason` (default `rider_cancelled`), `cancelledAt`, `payment.status: 'canceled'`; clear rider `activeTripId` |
| `cancelled` | `accepted`, `arrived` | the rider or the assigned driver | — | `cancelledBy` = caller's role, `cancelReason` (default `rider_cancelled` / `driver_cancelled`), `cancelledAt`, `payment.status: 'canceled'`; clear both `users.activeTripId` and `driverLocations.activeTripId` |

Every row also writes `updatedAt` and a statusHistory entry `{ from, to, byUid, byRole, reason }`.

There is no cancel from `in_progress` (the demo ends a started trip with `completed`). There is also **no decline transition**: a driver declining a request is app-only (the card is hidden locally), with no endpoint and no field (decided 2026-12-08).

---

## Behavior

1. `requireAuth`, validate input.
2. Accept only: compute the first ETA (driver location → pickup) with the shared ETA helper (the same one [[Refresh_Trip_Eta]] uses), **before** the transaction. On failure, accept anyway with `etaSeconds: null`; the driver app's next `refreshTripEta` fills it in.
3. **Transaction:**
   - Read the trip (`trip_not_found`), the caller's `users` doc and, on accept, `driverLocations/{uid}`.
   - Accept: if `status != 'searching'`, fail with `trip_already_accepted`, not `illegal_transition`, because that's the race the app must explain. Then check `payment.status == 'requires_capture'` (`payment_not_authorized`), role (`wrong_role`), `active_trip_exists` and `driver_offline`. The payment check matters even though drivers can't *see* unpaid trips: a driver could still send a guessed `tripId`.
   - Others: `canTransition(trip.status, to)` (`illegal_transition`), then the participant check (`not_trip_participant`).
   - Write the trip, history and pointers listed above.
4. Cancel only, **after** commit: `paymentIntents.cancel(paymentIntentId, { idempotencyKey: 'cancel-' + tripId })`. This releases the hold. If Stripe fails, the trip stays `cancelled`; the error is logged, and the `payment_intent.canceled` webhook won't arrive. **Decided 2026-12-08:** log it and clean up by hand in the Stripe dashboard. There is no retry queue.
5. Return `{ tripId, status }`.

**The accept race:** two drivers tap Accept together. Both transactions read `searching`; Firestore commits one, and the other retries, now reads `accepted`, and fails with `trip_already_accepted`. No lock is needed.

---

## Outcomes

`200 { tripId, status }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `not-found/trip_not_found` · `permission-denied/wrong_role` · `permission-denied/not_trip_participant` · `failed-precondition/illegal_transition` · `failed-precondition/trip_already_accepted` · `failed-precondition/driver_offline` · `already-exists/active_trip_exists` · `failed-precondition/payment_not_authorized` (accept only). See [[Error_Envelope]].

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
    Fn->>G: ETA driver → pickup
    G-->>Fn: durationSeconds
    Fn->>DB: transaction: read trip, user, driverLocation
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

- [[API_Endpoints/README|API Endpoints]]
- [[Trips_State_Machine]]
- [[Trips_Model]]
- [[Status_History_Model]]
- [[Driver_Locations_Model]]
- [[Complete_Trip]]
- [[Refresh_Trip_Eta]]
- [[Error_Envelope]]
