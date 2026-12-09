---
title: "Testing"
updated: 2026-12-08
status: draft
tags: [tech-stack, testing, jest]
---

# Testing

Jest is the test runner everywhere: in the app (with the `jest-expo` preset) and in `functions/`. The priority is **pure logic first**, because that is where rideshare bugs cost money or strand riders, and it is cheap to test.

---

## Layers

| Layer | Tool | What it covers | Status |
|-------|------|----------------|--------|
| Pure logic | Jest 30 + `jest-expo` 58 | trip state transitions, location throttle (time *and* distance, plus the 30 s heartbeat), fare calculation, polyline decode, ETA formatting | confirmed |
| Cloud Functions logic | Jest (in `functions/`) | `updateTripStatus` rejects illegal transitions; webhook rejects bad signatures; Stripe mocked | confirmed |
| Security rules | `@firebase/rules-unit-testing` + Firestore emulator | a rider can't set `status`; a driver can only write their own location | confirmed (decided 2026-12-08) |
| Screens | React Native Testing Library 14 | permission-denied state shows the explanation and the Settings button | confirmed, 1 or 2 screens (decided 2026-12-08) |
| On device | manual, Android phone, with a checklist per ticket | real GPS, the map following the user, foreground location streaming on two phones (background location is a later phase) | confirmed |

**Not planned:** end-to-end UI automation (Detox, Maestro). It is too much setup for 9 days. It is worth mentioning as the next step for the Play Store app.

---

## Examples of tests worth writing

- `canTransition('searching', 'completed') === false`
- `canTransition('in_progress', 'completed') === true`
- Throttle (rule: (≥ 5 s *and* ≥ 20 m) *or* ≥ 30 s): a point 3 s later and 50 m away is skipped; 6 s later and 50 m away is sent; 10 s later but 2 m away (parked) is skipped; 30 s later but 2 m away is sent (heartbeat).
- Fare (decided 2026-12-08): `fare = max(600, 250 + 120 × km + 30 × minutes)` in integer USD **cents** (never floating-point dollars), so a minimum fare of $6.00, base $2.50, $1.20/km, $0.30/min. Test the minimum, a normal trip and rounding. Reference: [05-Code](../Architecture/05-Code.md).

---

## Commands (once scaffolded)

| Command | Does |
|---------|------|
| `npx jest` | Run all app tests |
| `npx jest src/lib/fare.test.ts` | Run one file |
| `npx jest -t "rejects completed from searching"` | Run one test by name |
| `cd functions && npm test` | Run backend tests |
| `firebase emulators:exec "npm test"` | Run rules tests against a fresh emulator |

The exact scripts get written into the repo `README.md` and `CLAUDE.md` when they exist.

---

## Talking points

- Why test the state machine: it is the contract between rider, driver and payments.
- Money in integer cents.
- Emulators make rules tests deterministic and free.

---

## Related Notes

- [Tech Stack](README.md)
- [Database](Database.md)
- [Backend](Backend.md)
- [Tooling](Tooling.md)
