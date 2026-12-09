---
title: "Backend"
updated: 2026-12-08
status: draft
tags: [tech-stack, backend]
---

# Backend

**Cloud Functions for Firebase (2nd gen), written in TypeScript** (confirmed 2026-12-08). The backend is small on purpose. It exists for three reasons the client can't handle safely:

1. **Holding secrets:** the Google Routes API key and the Stripe secret key.
2. **Enforcing rules that must not be bypassed:** trip status transitions and fare amounts.
3. **Receiving webhooks:** Stripe calls a public HTTPS URL, which a phone can't provide.

Everything else (live trip status, driver location) flows **directly between the app and Firestore** through realtime listeners, guarded by security rules.

---

## Choices

| Technology | Purpose | Why |
|-----------|---------|-----|
| Cloud Functions 2nd gen | HTTPS + callable functions, Firestore triggers | Same project as Auth and Firestore; verifies Firebase ID tokens for me; scales to zero |
| TypeScript | Same language as the app | Shared types (`Trip`, `TripStatus`) and shared pure logic (fare, state machine) |
| `firebase-admin` 14.x | Server-side Firestore writes | Bypasses security rules, so the server is the only writer of protected fields |
| `firebase-functions` 7.x | Function definitions, `defineSecret` | Secrets come from Google Secret Manager, not from `.env` in production |
| `stripe` 23.x | PaymentIntents, webhook signature check | Official Node SDK |
| Firebase Emulator Suite | Local Auth, Firestore, Functions | Free, offline, resettable; the whole demo can run without deploying |

**Rejected:** a Node/Express server on Vercel or Render. It is fine technically, but it would need its own auth (verifying Firebase tokens by hand), its own secrets setup, and a second deploy target.

**Cost note:** deploying functions needs the **Blaze (pay-as-you-go) plan**. The free tier still applies under Blaze, and a budget alert is set before the first deploy. Local development uses the emulators.

---

## Endpoints (summary; full contracts in [[API_Endpoints/README|API Endpoints]])

| Function | Type | Called by | Does |
|----------|------|-----------|------|
| `getRoute` | callable | rider app, driver app | Read-only preview: proxies Routes API `computeRoutes`; returns polyline, duration, distance and the fare estimate. Writes nothing |
| `requestRide` | callable | rider | Creates the trip (`searching`, `payment.status: 'requires_payment_method'`) and a PaymentIntent with `capture_method: manual`; returns its client secret |
| `updateTripStatus` | callable | driver, rider (cancel) | Validates the transition with the shared state machine, then writes it |
| `completeTrip` | callable | driver | Sets `completed`, computes the final fare, **captures** the PaymentIntent |
| `stripeWebhook` | HTTPS | Stripe | Verifies the signature, dedupes via `stripeEvents`, and records payment status. When the card is authorized it sets `payment.status: 'requires_capture'`, and only then do drivers see the `searching` trip |
| `refreshTripEta` | callable | assigned driver (on its ETA throttle, e.g. 30 s *and* 200 m) | Checks the caller is the trip's driver, calls the Routes API, writes `trips.etaSeconds` |
| `cancelStaleRequests` | scheduled (`onSchedule`, every minute) | Cloud Scheduler | Cancels `searching` trips no driver accepted in time (`cancelledBy: 'system'`, `cancelReason: 'no_driver'`) and cancels the PaymentIntent to release the hold |
| `simulateDriver` *(planned)* | callable or scheduled | demo mode | Moves a fake driver along the route polyline |

**Decided 2026-12-08: `refreshTripEta` writes `trips.etaSeconds`.** `getRoute` stays a read-only preview, because riders use it before a trip exists, and the ETA write gets its own check that only the assigned driver can trigger it. Rejected: having `getRoute` also write the ETA (a preview with side effects), and a Firestore trigger on every `driverLocations` write (a Routes API call per location ping).

**Payment gate (decided 2026-12-08):** a trip is created with `payment.status: 'requires_payment_method'`. Drivers only see it after the rider's card is authorized and `stripeWebhook` sets `'requires_capture'`, so no driver accepts a ride that can't be paid. Details: [[Trips_Model]].

Trip statuses (confirmed 2026-12-08): `searching`, `accepted`, `arrived`, `in_progress`, `completed`, `cancelled`. There is no `expired` status: a timed-out request is `cancelled` by the system. Transitions: [[Trips_State_Machine]].

Callable functions (`onCall`) receive the caller's verified Firebase Auth context automatically, so every function knows *who* is asking.

---

## Talking points

- "Why not call Google from the app?" Anything shipped in an APK can be extracted. A Routes key in the app is a billing risk.
- "Why do status changes go through a function and not straight to Firestore?" The server is the single place that decides which transitions are legal and when money moves.
- "Why manual capture?" The card is authorized when the ride is requested and charged only when it completes. Cancelling before pickup releases the hold.

---

## Related Notes

- [[Tech_Stack/README|Tech Stack]]
- [[Database]]
- [[External_Services]]
- [[Config_And_Secrets]]
