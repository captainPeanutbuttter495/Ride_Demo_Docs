---
title: "Trips State Machine"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, state-machine]
---

# Trips State Machine

The legal values of `trips.status` and the only transitions allowed between them. Statuses confirmed 2026-12-08. The rules live in one pure TypeScript module, `src/lib/tripStateMachine.ts` (`canTransition(from, to)`). A prebuild script copies it to `functions/src/shared/`, so the app and the Cloud Functions run the same code. The Cloud Functions call it before every status write and which Jest tests directly (see [Testing](../../Tech_Stack/Testing.md)).

*(planned)*

---

## Diagram

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
stateDiagram-v2
    [*] --> searching: requestRide (rider)
    searching --> accepted: updateTripStatus (driver accepts)
    accepted --> arrived: updateTripStatus (driver at pickup)
    arrived --> in_progress: updateTripStatus (driver starts trip)
    in_progress --> completed: completeTrip (driver)
    searching --> cancelled: rider cancels, cancelStaleRequests (no_driver / payment_not_authorized), or stripeWebhook (card declined)
    accepted --> cancelled: rider or driver cancels
    arrived --> cancelled: rider or driver cancels
    completed --> [*]
    cancelled --> [*]
    note right of searching
        PaymentIntent created (manual capture).
        Hidden from drivers until the hold is
        authorized (payment requires_capture).
        requestExpiresAt = createdAt + 2 min.
    end note
    note right of completed
        PaymentIntent captured for fare.finalCents
        (= estimateCents, upfront pricing).
    end note
```

### Legend

| Element | Meaning |
|---------|---------|
| State | A value of `trips.status` |
| Arrow label | The Cloud Function that performs the transition, and who calls it |
| `[*]` | Start (trip created) / end (terminal state, no transitions out) |

There is no `expired` status: a request no driver accepts becomes `cancelled` with `cancelledBy: 'system'`. There is no cancel once `in_progress` (the demo ends a started trip with `completed`). All *(planned)*.

---

## Transition Table

| From | To | Who may trigger | Function | Side effects (Firestore writes in one transaction; an external call runs before or after it, per the function) |
|------|----|-----------------|----------|---------------------------------|
| *(none)* | `searching` | rider with no `activeTripId` | `requestRide` | Trip doc ID = the app's `requestId`; a retry with the same ID returns the existing trip and creates nothing. Stripe customer (idempotency key `'customer-' + uid`) and PaymentIntent (`capture_method: manual`, `metadata.tripId`, idempotency key `'request-' + tripId`); trip with `payment.status = requires_payment_method`, set rider `activeTripId`, `requestExpiresAt`, history entry. The app then confirms the card with the client secret, and `stripeWebhook` sets `requires_capture`, which makes the trip visible to drivers. |
| `searching` | `accepted` | any online driver (`driverLocations.online` and `updatedAt` no more than 60 s old) with no `activeTripId`, and only if `payment.status == 'requires_capture'` | `updateTripStatus` | Set `driverId`, `driverName`, `acceptedAt`; set driver `users.activeTripId` and `driverLocations.activeTripId`; `etaSeconds` to pickup (shared ETA helper, same as `refreshTripEta`); history entry |
| `accepted` | `arrived` | the assigned driver | `updateTripStatus` | `arrivedAt`, `etaSeconds = 0`, history entry |
| `arrived` | `in_progress` | the assigned driver | `updateTripStatus` | `startedAt`, `etaSeconds` to dropoff (shared ETA helper), history entry |
| `in_progress` | `completed` | the assigned driver | `completeTrip` | `fare.finalCents = estimateCents` (upfront pricing), `completedAt`, `etaSeconds = null`, clear rider `users.activeTripId`, driver `users.activeTripId` and `driverLocations.activeTripId`, history entry. **Then** `paymentIntents.capture` (idempotency key `'capture-' + tripId`); only after it succeeds, `payment.status = succeeded`. If the capture fails, `payment.status = failed` and the trip stays `completed` (the ride happened). |
| `searching` | `cancelled` | the rider | `updateTripStatus` | `cancelledBy: 'rider'`, `cancelReason` (default `'rider_cancelled'`), `cancelledAt`, `etaSeconds = null`, clear rider `users.activeTripId`, history entry. **Then** `paymentIntents.cancel`; only after it succeeds, `payment.status = canceled`. If Stripe fails, `payment.status` stays as it was, the error is logged, and it is cleaned up by hand. The cancel releases the hold. |
| `searching` | `cancelled` | system, when `requestExpiresAt < now` | `cancelStaleRequests` (scheduled every minute) | `cancelledBy: 'system'`, `cancelReason: 'no_driver'` (or `'payment_not_authorized'` if the hold never went through), `cancelledAt`, `etaSeconds = null`, clear rider `users.activeTripId` (a `searching` trip has no driver), history entry with `byUid: 'system'`. **Then** `paymentIntents.cancel`; only after it succeeds, `payment.status = canceled`. If Stripe fails, `payment.status` stays as it was, the error is logged, and it is cleaned up by hand. |
| `searching` | `cancelled` | system, when the card is declined (`payment_intent.payment_failed`) | `stripeWebhook` | `cancelledBy: 'system'`, `cancelReason: 'payment_not_authorized'`, `cancelledAt`, `etaSeconds = null`, clear rider `users.activeTripId`, history entry with `byUid: 'system'`. **Then** `paymentIntents.cancel`; only after it succeeds, `payment.status = canceled`. If Stripe fails, `payment.status` stays as it was, the error is logged, and it is cleaned up by hand. Cancelled on the **first** decline: the rider requests again. |
| `accepted` / `arrived` | `cancelled` | the rider or the assigned driver | `updateTripStatus` | `cancelledBy` (from the caller's role), `cancelReason` (default `'rider_cancelled'` or `'driver_cancelled'`), `cancelledAt`, `etaSeconds = null`, clear rider `users.activeTripId`, driver `users.activeTripId` and `driverLocations.activeTripId`, history entry. `driverId` and `driverName` are kept. **Then** `paymentIntents.cancel`; only after it succeeds, `payment.status = canceled`. If Stripe fails, `payment.status` stays as it was, the error is logged, and it is cleaned up by hand. |

**ETA:** the accept and start transitions call the shared ETA helper (a Routes API call). If that call fails, the transition still succeeds and `etaSeconds` is `null` until the next `refreshTripEta`.

Everything not in this table is rejected. Calling `completeTrip` on a trip that isn't `in_progress`, or `updateTripStatus` from a terminal state, fails with `failed-precondition` (`illegal_transition`). Sending `to: 'completed'` to `updateTripStatus` is a validation error (`invalid-argument`), because `completed` isn't an allowed input there; only `completeTrip` completes a trip.

---

## Pure Logic (shared by app and functions)

```ts
const ALLOWED: Record<TripStatus, readonly TripStatus[]> = {
  searching:   ['accepted', 'cancelled'],
  accepted:    ['arrived', 'cancelled'],
  arrived:     ['in_progress', 'cancelled'],
  in_progress: ['completed'],
  completed:   [],
  cancelled:   [],
};

export function canTransition(from: TripStatus, to: TripStatus): boolean {
  return ALLOWED[from].includes(to);
}
```

Who may trigger a transition (rider vs assigned driver vs any driver) is checked separately in the function, from the caller's uid and the trip's `riderId` / `driverId`.

Tests (from [Testing](../../Tech_Stack/Testing.md)): `canTransition('searching', 'completed') === false`, `canTransition('in_progress', 'completed') === true`, plus every terminal state rejecting every target, and `in_progress → cancelled` being rejected.

---

## Why the Server Owns This

- The client could send any status. The rules deny all client writes to `trips`, so the only path is a function that calls `canTransition`.
- Status and money are handled by the same function: `completeTrip` commits `completed` and then captures; a cancel commits `cancelled` and then cancels the PaymentIntent. A Stripe call can't run inside a Firestore transaction (the transaction body may re-run), so the trip status is committed first and `payment.status` is written only after Stripe confirms. A retried call then fails with `illegal_transition` instead of charging twice.
- `payment.status` only moves forward: `requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`. The last three are terminal and none overwrites another. `stripeWebhook` writes the same value again as a backup and never moves it backwards.
- Every transition writes a [statusHistory](Status_History/Status_History_Model.md) entry in the same transaction, so the audit trail can't disagree with the trip.

---

## Related Notes

- [Trips_Model](Trips_Model.md)
- [Trips_Security_Rules](Trips_Security_Rules.md)
- [Status_History_Model](Status_History/Status_History_Model.md)
- [Data Model](../Database_Overview.md)
- [Backend](../../Tech_Stack/Backend.md)
- [Testing](../../Tech_Stack/Testing.md)
