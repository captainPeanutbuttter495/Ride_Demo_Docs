---
title: "Phase 4: Trip Lifecycle"
updated: 2026-12-09
status: draft
tags: [tickets, phase-4, trips, state-machine, demo]
---

# Phase 4: Trip Lifecycle

**Goal: two phones take one ride from request to completion.** The rider requests, the driver accepts, arrives, starts and completes, and both screens follow the trip through Firestore listeners. This is the heart of the app and the largest phase.

*(planned)* · Tier: **Core** · Needs: [Phase_03_Route_Preview](../Phase_03_Route_Preview/Phase_03_Route_Preview.md) · Next: [Phase_05_Live_Tracking_And_ETA](../Phase_05_Live_Tracking_And_ETA/Phase_05_Live_Tracking_And_ETA.md)

---

## Scope

**In:** `requestRide`, `updateTripStatus`, `completeTrip`, `tripRepo`, the `trips`, `statusHistory` and `driverLocations` rules, driver online and location writes, all trip screens, cancel.

**Out:** real payments. This phase runs with the payments stub described in [Tickets](../README.md). The rider's view of the moving car and ETA refresh are Phase 5.

---

## Checklist

### Backend core
- [ ] `tripRepo`: one transaction writes the trip, its `statusHistory` entry and the `activeTripId` pointers together.
- [ ] `PAYMENTS_STUB` config, honoured only in the emulator.
- [ ] `requestRide`: `requestId` is the trip doc ID; route and fare computed on the server; trip created as `searching`; `requestExpiresAt` set; rider's `activeTripId` set. With the stub: `payment.status: 'requires_capture'`.
- [ ] `updateTripStatus`: `accepted`, `arrived`, `in_progress`, `cancelled`, with the documented check order and the accept preconditions (driver role, free, online, location under 60 s old).
- [ ] First ETA on accept and on start; a Routes failure still lets the transition succeed with `etaSeconds: null`.
- [ ] `completeTrip`: `completed`, `finalCents = estimateCents`, pointers cleared. With the stub: no capture.
- [ ] Functions tests: illegal transitions rejected, wrong role rejected, non-participant rejected.

### Rules and indexes
- [ ] `trips` rules: read for the rider, the assigned driver, or a driver when `searching` and `requires_capture`; all writes denied.
- [ ] `statusHistory` nested rules.
- [ ] `driverLocations` rules: owner writes, 4 s backstop, no client write to `activeTripId` or `isSimulated`, read by the active rider.
- [ ] Composite index A (`status`, `payment.status`, `createdAt`).
- [ ] A first pass of rule tests: a rider can't set `status`; a driver writes only their own location.

### Driver side
- [ ] Online toggle on Driver Home writes `driverLocations/{uid}`.
- [ ] `locationStream`: `watchPositionAsync` with `shouldSendLocation` and the 30 s heartbeat.
- [ ] Incoming requests list using both equality filters, oldest first, limit 10.
- [ ] Request card with accept; decline only hides the card.
- [ ] Driver Trip screen: route, rider and addresses, buttons from `nextActions` (Arrived, Start, Complete), cancel.

### Rider side
- [ ] Request button on Rider Home with one `requestId` per tap, reused on retry.
- [ ] `useTrip` listens to `trips/{tripId}` by the ID the screen was opened with.
- [ ] Rider Trip screen: status banner, driver name, first ETA, cancel while allowed.
- [ ] Root layout routes to the trip screen from `activeTripId` at app start only.

### Both
- [ ] `app/trip-complete.tsx` reads the trip by the ID passed in and shows the fare.
- [ ] Cancelled state shown with who cancelled and why.
- [ ] Envelope errors shown as readable messages (`trip_already_accepted`, `driver_offline`, `active_trip_exists`).
- [ ] Two-phone manual checklist: happy path, rider cancel while searching, driver cancel after accept, app restart mid-trip.

---

## Definition of Done

- Two phones on the emulator complete a ride, and each status change appears on the other phone within about a second.
- The emulator shows the trip, a `statusHistory` entry per change, and cleared `activeTripId` pointers at the end.
- No client write to `trips` succeeds.
- Functions and rules tests pass.

---

## Docs To Follow

- [Request_Ride](../../API_Endpoints/Callable/Request_Ride.md) · [Update_Trip_Status](../../API_Endpoints/Callable/Update_Trip_Status.md) · [Complete_Trip](../../API_Endpoints/Callable/Complete_Trip.md)
- [Trips_State_Machine](../../Database/Trips/Trips_State_Machine.md) · [Trips_Model](../../Database/Trips/Trips_Model.md) · [Trips_Security_Rules](../../Database/Trips/Trips_Security_Rules.md) · [Trips_Queries_And_Indexes](../../Database/Trips/Trips_Queries_And_Indexes.md)
- [Status_History_Model](../../Database/Trips/Status_History/Status_History_Model.md) · [Status_History_Security_Rules](../../Database/Trips/Status_History/Status_History_Security_Rules.md)
- [Driver_Locations_Model](../../Database/Driver_Locations/Driver_Locations_Model.md) · [Driver_Locations_Security_Rules](../../Database/Driver_Locations/Driver_Locations_Security_Rules.md)
- [Client_Direct_Firestore](../../API_Endpoints/Client_Direct_Firestore.md) · [06-Dynamic-Diagrams](../../Architecture/06-Dynamic-Diagrams.md) (flows 2, 4, 5)
- [04-Component-Functions](../../Architecture/04-Component-Functions.md)

---

## Talking Points

- Commands go through Cloud Functions; state comes back through Firestore listeners. The client never writes a trip.
- The state machine is one pure function used by the app (which buttons to show) and the server (what is allowed).
- The rider's `requestId` is the trip ID, so a double tap or a retry can't create two trips.
- The trip, its history entry and the pointers are written in one transaction, so they can't drift apart.
- Rules are not filters: the driver's query has to carry the same conditions the rules check.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_03_Route_Preview](../Phase_03_Route_Preview/Phase_03_Route_Preview.md)
- [Phase_05_Live_Tracking_And_ETA](../Phase_05_Live_Tracking_And_ETA/Phase_05_Live_Tracking_And_ETA.md)
- [Phase_06_Payments](../Phase_06_Payments/Phase_06_Payments.md)
