---
title: "Phase 5: Live Tracking and ETA"
updated: 2026-12-09
status: draft
tags: [tickets, phase-5, location, eta, demo]
---

# Phase 5: Live Tracking and ETA

**Goal: the rider watches the driver's car move on the map while the ETA counts down and corrects itself.** The end of this phase is the **demo milestone**.

*(planned)* · Tier: **Core** · Needs: [Phase_04_Trip_Lifecycle](../Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md) · Next: [Phase_06_Payments](../Phase_06_Payments/Phase_06_Payments.md)

---

## Scope

**In:** the rider's driver-location listener, `refreshTripEta`, the ETA countdown, stale-driver handling, the demo script.

**Out:** background streaming with the screen off (Phase 9), nearby cars before a trip (out of scope for the demo).

---

## Checklist

### Car marker
- [ ] `useDriverLocation` listens to `driverLocations/{trip.driverId}` from `accepted`.
- [ ] Driver marker with heading on Rider Trip; map fits rider, driver and destination.
- [ ] Listener detached at `completed` or `cancelled`.
- [ ] Confirm the read rule works only for the rider of the driver's active trip.

### ETA
- [ ] `refreshTripEta` callable: assigned driver only, reads the driver's stored location, writes `etaSeconds` and `etaUpdatedAt` with a precondition so a late write can't land after completion.
- [ ] Server minimum of 20 s between refreshes, returning `eta_throttled` with `retryAfterSeconds`.
- [ ] `eta_not_available` when the status is wrong or the location is missing or stale.
- [ ] `locationStream` calls it when `shouldRefreshEta` is true (30 s and 200 m), or at once when `etaSeconds` is null.
- [ ] Rider counts the ETA down locally between refreshes and restarts on each new value.
- [ ] Functions tests for the throttle and the not-available causes.

### Stale driver
- [ ] Rider Trip shows a "driver's location is out of date" state when `updatedAt` is older than 60 s.

### Demo readiness
- [ ] Short walk or drive test with two phones.
- [ ] A written demo script: the steps, what to say at each one, and what to do if something fails.
- [ ] Seed or reset steps for the emulator so the demo starts clean.

---

## Definition of Done

- On a real trip the rider's map shows the car moving and an ETA that drops and corrects.
- Location writes follow the throttle; the emulator shows no write faster than every 4 s.
- The demo script has been run start to finish at least twice.

---

## Docs To Follow

- [Refresh_Trip_Eta](../../API_Endpoints/Callable/Refresh_Trip_Eta.md)
- [Driver_Locations_Model](../../Database/Driver_Locations/Driver_Locations_Model.md) · [Driver_Locations_Security_Rules](../../Database/Driver_Locations/Driver_Locations_Security_Rules.md) · [Driver_Locations_Queries_And_Indexes](../../Database/Driver_Locations/Driver_Locations_Queries_And_Indexes.md)
- [06-Dynamic-Diagrams](../../Architecture/06-Dynamic-Diagrams.md) (flow 3)
- [05-Code](../../Architecture/05-Code.md) (throttle rules)

---

## Talking Points

- Location writes are throttled by time and distance with a heartbeat, which keeps cost and battery down without the marker freezing.
- ETA is computed on the server from the stored location, so the client sends no coordinates and can't spoof it.
- The rider counts down locally between refreshes, so a paid Routes call is needed only every 30 s or so.
- A driver's location is readable only by the rider on that driver's active trip.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_04_Trip_Lifecycle](../Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md)
- [Phase_06_Payments](../Phase_06_Payments/Phase_06_Payments.md)
