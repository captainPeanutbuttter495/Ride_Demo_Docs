---
title: "Phase 7: Hardening"
updated: 2026-12-09
status: draft
tags: [tickets, phase-7, hardening, testing, edge-cases]
---

# Phase 7: Hardening

**Goal: the edge cases the design docs describe are handled and tested.** Each item is independent, so this phase can be done in any order and stopped at any point.

*(planned)* · Tier: **Plus** · Needs: [[Phase_06_Payments]] · Next: [[Phase_08_Simulated_Driver]]

---

## Scope

**In:** the stale-request job, retry and race paths, the declined-card cancel, full rules test suites, UI states, trip history.

**Out:** App Check and the pre-release privacy gaps (Phase 10).

---

## Checklist

Ordered by value for the demo.

### Requests that go nowhere
- [ ] `cancelStaleRequests` every minute: `searching` trips past `requestExpiresAt`, cancelled by `system` with `no_driver` or `payment_not_authorized`.
- [ ] Composite index D (`status`, `requestExpiresAt`).
- [ ] Rider sees a clear "no driver found" state.
- [ ] Webhook `payment_intent.payment_failed` on a `searching` trip: system cancel, pointer cleared, Stripe cancel.

### Retries and races
- [ ] `requestRide` retry: same `requestId` returns the same trip, with the client secret fetched again from Stripe.
- [ ] `request_id_taken` when another user owns the ID.
- [ ] `active_trip_exists` inside the transaction, with the new PaymentIntent cancelled afterwards.
- [ ] Two drivers accepting at once: one wins, the other gets `trip_already_accepted`. *Covered by a Functions test.*
- [ ] Double tap on Complete gives `illegal_transition`, never a second capture.

### Rules test suites
- [ ] `trips` (12 cases plus 7b and 7c).
- [ ] `statusHistory` (6 cases).
- [ ] `driverLocations` (13 cases).
- [ ] `stripeEvents` (3 cases).

### App states
- [ ] Every screen reviewed for loading, error and permission-denied states.
- [ ] Every `ApiErrorReason` mapped to a message in `apiErrors.ts`.
- [ ] Null ETA shown as "calculating" and refreshed at once.
- [ ] Offline or slow network: buttons disabled while a call is in flight.

### Nice to have
- [ ] Trip history lists for rider and driver (indexes B and C).
- [ ] Status timeline on Trip Complete from `statusHistory`.
- [ ] Field overrides: `route.polyline` and `driverLocations.location` not indexed.

---

## Definition of Done

- An abandoned request disappears within about three minutes and frees the rider.
- A declined test card cancels the request with a clear message.
- All rules suites and the race test pass.

---

## Docs To Follow

- [[Cancel_Stale_Requests]] · [[Stripe_Webhook]] · [[Request_Ride]]
- [[Error_Envelope]] · [[API_Conventions]]
- [[Trips_Security_Rules]] · [[Status_History_Security_Rules]] · [[Driver_Locations_Security_Rules]] · [[Stripe_Events_Security_Rules]]
- [[Trips_Queries_And_Indexes]] · [[Status_History_Queries_And_Indexes]]
- [[06-Dynamic-Diagrams]] (flow 5)

---

## Talking Points

- A request has a fixed two-minute life, so a crashed app can't leave a rider stuck on a ghost trip.
- The accept race is settled by re-checking inside the transaction. The loser gets a specific error, not a generic failure.
- Known limit, stated openly: if a Stripe cancel fails, the status is left as it was and cleaned up by hand. A retry queue is the production answer.

---

## Related Notes

- [[Tickets/README|Tickets]]
- [[Phase_06_Payments]]
- [[Phase_08_Simulated_Driver]]
