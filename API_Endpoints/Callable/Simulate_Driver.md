---
title: "simulateDriver"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, demo, later-phase]
---

# simulateDriver

> **Decision #8, decided 2026-12-08: kept, as a rider-started callable. LATER PHASE:** built only after the two-phone flow works. The form is decided; the detailed behavior below is still *(proposed)*, and the design gaps listed under [Open Questions](#open-questions-deferred-to-the-later-phase) are deferred to that phase. (A scheduled function was rejected: it runs at most once a minute, which is too slow to animate a car.)

A demo driver for one-phone demos. It accepts a simulated trip and moves a fake driver along the route, writing `driverLocations` every ~5 s with the Admin SDK. The rider screen can't tell it from a real driver.

---

## Summary

| | |
|---|---|
| Type | Callable (`onCall`), long timeout (e.g. 540 s; 2nd-gen callables allow up to 60 min) |
| Called by | The rider (demo toggle), for their own trip with `isSimulated: true` |
| Writes | `driverLocations/{simUid}` (with `isSimulated: true`), `users/{simUid}` (once), and trip transitions through the same internal code as [Update_Trip_Status](Update_Trip_Status.md) and [Complete_Trip](Complete_Trip.md) |
| External | Routes API (driver → pickup leg); Stripe capture via the shared completion code |

---

## Request / Response

```ts
export interface SimulateDriverInput {
  tripId: string;
  speedFactor?: number;   // 1 = real time; e.g. 5 to finish a demo quickly. Max 10.
}

export interface SimulateDriverOutput {
  tripId: string;
  finalStatus: TripStatus;   // 'completed', or 'cancelled' if the rider cancelled mid-run
}
```

---

## Behavior (proposed)

1. Caller must be the trip's `riderId`, the trip must be `isSimulated` and `searching`, and `payment.status == 'requires_capture'`.
2. Ensure a simulated driver exists: `users/{simUid}` `{ role: 'driver', displayName: 'Demo Driver' }` and `driverLocations/{simUid}` `{ online: true, isSimulated: true }`. `simUid` is a fixed ID per rider, e.g. `sim_{riderUid}`.
3. Accept through the shared transition code (same checks, history, `activeTripId`s), so the simulation exercises the real paths.
4. Step along the polyline (driver start → pickup, then pickup → dropoff), writing `location`, `heading` and `speedMps` every ~5 s ÷ `speedFactor`. ETA updates use the same helper as [Refresh_Trip_Eta](Refresh_Trip_Eta.md).
5. At pickup: `arrived`, pause, then `in_progress`. At dropoff: completion (final fare + capture).
6. Before each step, re-read the trip. If the rider cancelled, stop.

If the function times out mid-ride, the trip is left as it is. The rider can cancel (before `in_progress`), or the next call resumes from the current status.

---

## Open Questions (deferred to the later phase)

These are known gaps, left open on purpose until the phase starts:

| # | Gap |
|---|-----|
| a | "The next call resumes from the current status" (after a timeout) conflicts with the precondition in step 1 that the trip must be `searching`. |
| b | The function calls the Routes API and Stripe capture, but the Outcomes below omit `routes_unavailable` and `payment_failed`, and the Summary has no **Secrets** row (it would need `ROUTES_API_KEY`, `STRIPE_SECRET_KEY`). |
| c | [Client_Direct_Firestore](../Client_Direct_Firestore.md) says no endpoint sets `users.displayName`, but step 2 here sets `displayName: 'Demo Driver'` on the sim driver's user doc. |
| d | The simulated driver's start position (where the car appears before heading to pickup) is undefined. |
| e | Whether real drivers see `isSimulated` trips: the incoming-requests query ([Client_Direct_Firestore](../Client_Direct_Firestore.md) #3) has no `isSimulated` filter. |

---

## Outcomes

`200 { tripId, finalStatus }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `not-found/trip_not_found` · `permission-denied/not_trip_participant` · `failed-precondition/illegal_transition` · `failed-precondition/payment_not_authorized`. See [Error_Envelope](../Error_Envelope.md).

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant R as Rider app
    participant Fn as simulateDriver
    participant DB as Firestore
    R->>Fn: { tripId, speedFactor }
    Fn->>DB: accept as sim driver (shared transition code)
    loop every ~5 s along the polyline
        Fn->>DB: driverLocations/{simUid}.location
        DB-)R: car marker moves
    end
    Fn->>DB: arrived → in_progress → completed (+ capture)
    Fn-->>R: { finalStatus: 'completed' }
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid / dashed arrow | Call / response |
| Open arrow | Realtime listener update |
| `loop` | Position steps |

---

## Related Notes

- [API Endpoints](../README.md)
- [Update_Trip_Status](Update_Trip_Status.md)
- [Complete_Trip](Complete_Trip.md)
- [Driver_Locations_Model](../../Database/Driver_Locations/Driver_Locations_Model.md)
- [Backend](../../Tech_Stack/Backend.md)
