---
title: "Phase 8: Simulated Driver"
updated: 2026-12-09
status: draft
tags: [tickets, phase-8, simulate-driver, later-phase]
---

# Phase 8: Simulated Driver

**Goal: a full ride runs on one phone, with the server playing the driver.** Useful when a second phone or a second person is not available, and a safe fallback for the interview.

*(planned)* · Tier: **Plus** · Needs: [Phase_04_Trip_Lifecycle](../Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md) (better after [Phase_06_Payments](../Phase_06_Payments/Phase_06_Payments.md)) · Next: [Phase_09_Dev_Build_And_Background_Location](../Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md)

---

## Scope

**In:** the `simulateDriver` callable, the simulated user and location docs, the rider's demo toggle.

**Out:** several simulated drivers, realistic traffic, any change to the real driver flow.

---

## Checklist

### Decide first
- [ ] Settle open questions a to e in [Simulate_Driver](../../API_Endpoints/Callable/Simulate_Driver.md) (resume behaviour, secrets and errors, `displayName`, start position, whether real drivers see simulated trips) and record the answers there.

### Server
- [ ] `simulateDriver` callable: rider only, own trip only, `isSimulated: true`, long timeout.
- [ ] Creates `users/sim_{riderUid}` and its `driverLocations` doc with `isSimulated: true`.
- [ ] Accepts through the same transition code as a real driver.
- [ ] Steps along the trip polyline about every 5 s, writing the location.
- [ ] Runs `arrived`, `in_progress` and completion in order.
- [ ] Re-reads the trip before each step and stops if it was cancelled.
- [ ] `speedFactor` up to 10 for a short demo.
- [ ] Functions test: simulation stops on cancel.

### App
- [ ] Demo toggle on Rider Home that sends `simulated: true` with `requestRide` and then calls `simulateDriver`.
- [ ] A visible "simulated" label on the trip screen.

---

## Definition of Done

- With one phone, a requested ride is accepted, the car drives the route, and the trip completes.
- Cancelling mid-simulation stops it cleanly.
- Real drivers are not affected by simulated trips.

---

## Docs To Follow

- [Simulate_Driver](../../API_Endpoints/Callable/Simulate_Driver.md)
- [Update_Trip_Status](../../API_Endpoints/Callable/Update_Trip_Status.md) · [Complete_Trip](../../API_Endpoints/Callable/Complete_Trip.md)
- [Driver_Locations_Model](../../Database/Driver_Locations/Driver_Locations_Model.md) · [Trips_Model](../../Database/Trips/Trips_Model.md)

---

## Talking Points

- The simulator goes through the same transition code as a real driver, so it tests the real path and is not a separate fake.
- It was built last on purpose: the two-phone flow had to work first, so the simulator could not hide a broken real flow.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_07_Hardening](../Phase_07_Hardening/Phase_07_Hardening.md)
- [Phase_09_Dev_Build_And_Background_Location](../Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md)
