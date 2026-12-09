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
| Cloud Functions 2nd gen, region `us-central1` (decided 2026-12-08) | HTTPS + callable functions, Firestore triggers | Same project as Auth and Firestore; verifies Firebase ID tokens for me; scales to zero |
| TypeScript | Same language as the app | Shared types (`Trip`, `TripStatus`) and shared pure logic (fare, state machine), written once in the app's `src/lib/` and copied into `functions/src/shared/` by a prebuild script (decided 2026-12-08; no npm workspace) |
| `firebase-admin` 14.x | Server-side Firestore writes | Bypasses security rules, so the server is the only writer of protected fields |
| `firebase-functions` 7.x | Function definitions, `defineSecret` | Secrets come from Google Secret Manager, not from `.env` in production |
| `stripe` 23.x | PaymentIntents, webhook signature check | Official Node SDK |
| `zod` (decided 2026-12-08) | Validate every function's input | Typed schemas and readable error messages; the app can reuse the same schemas |
| Firebase Emulator Suite | Local Auth, Firestore, Functions | Free, offline, resettable; the whole demo can run without deploying |

**Rejected:** a Node/Express server on Vercel or Render. It is fine technically, but it would need its own auth (verifying Firebase tokens by hand), its own secrets setup, and a second deploy target.

**Cost note:** deploying functions needs the **Blaze (pay-as-you-go) plan**. The free tier still applies under Blaze. A **$10/month budget alert** is set in Google Cloud Billing before the first deploy (decided 2026-12-08). An alert only **emails** at the threshold; it does **not** cap spending. Capping would need a function that disables billing, which is too drastic for a demo. Local development uses the emulators.

---

## Endpoints (summary)

Full contracts (inputs, outputs, errors, auth checks) live in [API Endpoints](../API_Endpoints/README.md). This is the one-line version.

| Function | Type | Purpose | Contract |
|----------|------|---------|----------|
| `getRoute` | callable | Route preview + fare estimate (writes nothing) | [Get_Route](../API_Endpoints/Callable/Get_Route.md) |
| `requestRide` | callable | Create the trip and an authorize-only PaymentIntent. Idempotent: the app's `requestId` (one per tap, reused on retry) is the trip document ID, so a retry returns the existing trip | [Request_Ride](../API_Endpoints/Callable/Request_Ride.md) |
| `refreshTripEta` | callable | Assigned driver refreshes `trips.etaSeconds` | [Refresh_Trip_Eta](../API_Endpoints/Callable/Refresh_Trip_Eta.md) |
| `updateTripStatus` | callable | Legal status transitions only | [Update_Trip_Status](../API_Endpoints/Callable/Update_Trip_Status.md) |
| `completeTrip` | callable | Complete the trip and capture the payment | [Complete_Trip](../API_Endpoints/Callable/Complete_Trip.md) |
| `stripeWebhook` | HTTPS | Signed Stripe events → payment status (backup writer, never moves a status backwards). On `payment_intent.payment_failed` for a `searching` trip: cancels the trip (`system`, `payment_not_authorized`) and the PaymentIntent | [Stripe_Webhook](../API_Endpoints/HTTPS/Stripe_Webhook.md) |
| `cancelStaleRequests` | scheduled | Cancel requests no driver accepted | [Cancel_Stale_Requests](../API_Endpoints/Scheduled/Cancel_Stale_Requests.md) |
| `simulateDriver` *(planned, later phase)* | callable, rider-started (decided 2026-12-08) | Fake driver for solo demos; built after the two-phone flow works | [Simulate_Driver](../API_Endpoints/Callable/Simulate_Driver.md) |

**Decided 2026-12-08: `refreshTripEta` writes `trips.etaSeconds`.** `getRoute` stays a read-only preview, because riders use it before a trip exists, and the ETA write gets its own check that only the assigned driver can trigger it. Rejected: having `getRoute` also write the ETA (a preview with side effects), and a Firestore trigger on every `driverLocations` write (a Routes API call per location ping).

**Payment gate (decided 2026-12-08):** a trip is created with `payment.status: 'requires_payment_method'`. Drivers only see it after the rider's card is authorized and `stripeWebhook` sets `'requires_capture'`, so no driver accepts a ride that can't be paid. Details: [Trips_Model](../Database/Trips/Trips_Model.md).

**Who writes `payment.status` (decided 2026-12-08):** a function that calls Stripe (capture, cancel) writes the new status **only after the Stripe call succeeds**. `stripeWebhook` writes the same value again as a **backup** and never moves a status backwards, so a late or repeated webhook can't undo progress.

**Retries are safe (decided 2026-12-08):** the app generates a `requestId` per tap and reuses it on retry, and `requestRide` uses it as the trip document ID, so a retried call returns the existing trip instead of creating a second one. The Stripe customer is created with the idempotency key `'customer-' + uid`, so it is never created twice.

Trip statuses (confirmed 2026-12-08): `searching`, `accepted`, `arrived`, `in_progress`, `completed`, `cancelled`. There is no `expired` status: a timed-out request is `cancelled` by the system. Transitions: [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md).

Callable functions (`onCall`) receive the caller's verified Firebase Auth context automatically, so every function knows *who* is asking.

---

## Talking points

- "Why not call Google from the app?" Anything shipped in an APK can be extracted. A Routes key in the app is a billing risk.
- "Why do status changes go through a function and not straight to Firestore?" The server is the single place that decides which transitions are legal and when money moves.
- "Why manual capture?" The card is authorized when the ride is requested and charged only when it completes. Cancelling before pickup releases the hold.

---

## Related Notes

- [Tech Stack](README.md)
- [Database](Database.md)
- [External_Services](External_Services.md)
- [Config_And_Secrets](Config_And_Secrets.md)
- [API Endpoints](../API_Endpoints/README.md)
