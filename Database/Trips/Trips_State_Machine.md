---
title: "Trips State Machine"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, state-machine]
---

# Trips State Machine

The legal values of `trips.status` and the only transitions allowed between them. Statuses confirmed 2026-12-08. The rules live in one pure TypeScript module, `src/lib/tripStateMachine.ts` (`canTransition(from, to)`). A prebuild script copies it to `functions/src/shared/`, so the app and the Cloud Functions run the same code. The Cloud Functions call it before every status write and which Jest tests directly (see [[Testing]]).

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
    searching --> cancelled: rider cancels, or cancelStaleRequests (no_driver / payment_not_authorized)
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

| From | To | Who may trigger | Function | Side effects (same transaction) |
|------|----|-----------------|----------|---------------------------------|
| *(none)* | `searching` | rider with no `activeTripId` | `requestRide` | Create trip, PaymentIntent (`capture_method: manual`, `metadata.tripId`), `payment.status = requires_payment_method`, set rider `activeTripId`, `requestExpiresAt`, history entry. The app then confirms the card with the client secret, and `stripeWebhook` sets `requires_capture`, which makes the trip visible to drivers. |
| `searching` | `accepted` | any online driver (`driverLocations.online` and `updatedAt` no more than 60 s old) with no `activeTripId`, and only if `payment.status == 'requires_capture'` | `updateTripStatus` | Set `driverId`, `driverName`, `acceptedAt`; set driver `users.activeTripId` and `driverLocations.activeTripId`; `etaSeconds` to pickup (shared ETA helper, same as `refreshTripEta`); history entry |
| `accepted` | `arrived` | the assigned driver | `updateTripStatus` | `arrivedAt`, `etaSeconds = 0`, history entry |
| `arrived` | `in_progress` | the assigned driver | `updateTripStatus` | `startedAt`, `etaSeconds` to dropoff (shared ETA helper), history entry |
| `in_progress` | `completed` | the assigned driver | `completeTrip` | `fare.finalCents = estimateCents` (upfront pricing), capture PaymentIntent, `completedAt`, `etaSeconds = null`, clear rider `users.activeTripId`, driver `users.activeTripId` and `driverLocations.activeTripId`, history entry |
| `searching` | `cancelled` | the rider | `updateTripStatus` | `cancelledBy: 'rider'`, `cancelReason` (default `'rider_cancelled'`), `cancelledAt`, cancel PaymentIntent (releases the hold), clear rider `users.activeTripId`, history entry |
| `searching` | `cancelled` | system, when `requestExpiresAt < now` | `cancelStaleRequests` (scheduled every minute) | `cancelledBy: 'system'`, `cancelReason: 'no_driver'` (or `'payment_not_authorized'` if the hold never went through), `cancelledAt`, cancel PaymentIntent, clear rider `users.activeTripId` (a `searching` trip has no driver), history entry with `byUid: 'system'` |
| `accepted` / `arrived` | `cancelled` | the rider or the assigned driver | `updateTripStatus` | `cancelledBy` (from the caller's role), `cancelReason` (default `'rider_cancelled'` or `'driver_cancelled'`), `cancelledAt`, `etaSeconds = null`, cancel PaymentIntent, clear rider `users.activeTripId`, driver `users.activeTripId` and `driverLocations.activeTripId`, history entry. `driverId` and `driverName` are kept. |

**ETA:** the accept and start transitions call the shared ETA helper (a Routes API call). If that call fails, the transition still succeeds and `etaSeconds` is `null` until the next `refreshTripEta`.

Everything not in this table is rejected with `failed-precondition`, e.g. `searching → completed` or anything out of `completed` / `cancelled`.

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

Tests (from [[Testing]]): `canTransition('searching', 'completed') === false`, `canTransition('in_progress', 'completed') === true`, plus every terminal state rejecting every target, and `in_progress → cancelled` being rejected.

---

## Why the Server Owns This

- The client could send any status. The rules deny all client writes to `trips`, so the only path is a function that calls `canTransition`.
- Status and money move together: `completed` and the capture happen in one function; a cancel and the PaymentIntent cancel happen in one function.
- Every transition writes a [[Status_History_Model|statusHistory]] entry in the same transaction, so the audit trail can't disagree with the trip.

---

## Related Notes

- [[Trips_Model]]
- [[Trips_Security_Rules]]
- [[Status_History_Model]]
- [[Database_Overview|Data Model]]
- [[Backend]]
- [[Testing]]
