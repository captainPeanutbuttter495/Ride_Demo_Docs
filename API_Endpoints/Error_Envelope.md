---
title: "Error Envelope"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, errors]
---

# Error Envelope

The one error shape every RideDemo endpoint uses: `{code, message, details}`. It is part of the contract between the app and Cloud Functions.

*(planned)*

---

## Overview

Callable functions (`onCall`) throw `HttpsError`. Firebase already sends it to the client as `{ code, message, details }`, and the client SDK rethrows it as a `FunctionsError` with the same three fields. RideDemo adds one rule on top: **`details.reason` is always set**, to a stable app-level code that the app switches on. `code` is Firebase's coarse category; `reason` says exactly what went wrong.

```json
{
  "code": "failed-precondition",
  "message": "This trip was already accepted by another driver.",
  "details": { "reason": "trip_already_accepted", "tripId": "Tq7vB2nXc9", "status": "accepted" }
}
```

A validation failure carries a field-error map, like a DRF `ValidationError`:

```json
{
  "code": "invalid-argument",
  "message": "The request contains invalid data.",
  "details": { "reason": "validation_error", "fields": { "dropoff.lat": ["Must be between -90 and 90."] } }
}
```

---

## Mapping: `functions/src/lib/errors.ts → fail()` *(planned)*

| Condition | `code` | HTTP | `details.reason` | `message` | `details` extras |
|-----------|--------|------|------------------|-----------|------------------|
| No Firebase Auth context | `unauthenticated` | 401 | `not_signed_in` | "Sign in to continue." | — |
| Input fails schema validation | `invalid-argument` | 400 | `validation_error` | "The request contains invalid data." | `fields`: field → messages |
| `users/{uid}` missing or `role` wrong for this call | `permission-denied` | 403 | `wrong_role` | "This action is for {role}s only." | `requiredRole` |
| Caller isn't the trip's rider or assigned driver | `permission-denied` | 403 | `not_trip_participant` | "You are not part of this trip." | `tripId` |
| `trips/{tripId}` doesn't exist | `not-found` | 404 | `trip_not_found` | "Trip not found." | `tripId` |
| `refreshTripEta` can't compute an ETA: the trip isn't `accepted` / `in_progress`, or the driver's location is missing or older than 60 s | `failed-precondition` | 400 | `eta_not_available` | "No ETA available right now." | `cause`: `trip_status` \| `driver_location_missing` \| `driver_location_stale`; `status` |
| `canTransition(from, to)` is false | `failed-precondition` | 400 | `illegal_transition` | "A {from} trip can't become {to}." | `from`, `to` |
| A driver tries to accept a trip that is no longer `searching` | `failed-precondition` | 400 | `trip_already_accepted` | "This trip was already accepted by another driver." | `tripId`, `status` |
| Driver accepting while `driverLocations/{uid}` is missing, `online` is false, or `updatedAt` is older than 60 s (stale counts as offline; no cleanup function) | `failed-precondition` | 400 | `driver_offline` | "Go online to accept trips." | — |
| `payment.status != 'requires_capture'` on accept or complete (card hold not authorized) | `failed-precondition` | 400 | `payment_not_authorized` | "Payment hasn't been authorized yet." | `paymentStatus` |
| `requestRide.requestId` already names a trip owned by another user | `already-exists` | 409 | `request_id_taken` | "Start a new request." | — (nothing about the other trip is returned) |
| Caller already has `users.activeTripId` set | `already-exists` | 409 | `active_trip_exists` | "You already have an active trip." | `activeTripId` |
| `refreshTripEta` called before the minimum interval | `resource-exhausted` | 429 | `eta_throttled` | "ETA was refreshed recently." | `retryAfterSeconds` |
| Routes API error, timeout, or no route found | `unavailable` | 503 | `routes_unavailable` | "Couldn't get a route. Try again." | — |
| Stripe API error (create, capture, cancel) | `unavailable` | 503 | `payment_failed` | "Payment service error. Try again." | `stripeCode` if known |
| Anything else (a bug) | `internal` | 500 | — | Firebase replaces it with "INTERNAL" | — |

HTTP statuses are what the callable protocol puts on the wire. The app never reads them; it reads `code` and `details.reason`.

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    call["<b>Callable invoked</b><br/>by the app"]
    auth{"1. request.auth?"}
    val{"2. input valid?"}
    trip{"3. trip exists?"}
    who{"4. caller allowed?<br/>(role / participant)"}
    sm{"5. state ok?<br/>(transition, free, online)"}
    pay{"6. payment ok?"}
    ext{"7. Routes / Stripe ok?"}
    ok["<b>Success</b><br/>typed response"]
    e401["<b>unauthenticated</b><br/>not_signed_in"]
    e400["<b>invalid-argument</b><br/>validation_error"]
    e404["<b>not-found</b><br/>trip_not_found"]
    e403["<b>permission-denied</b><br/>wrong_role · not_trip_participant"]
    epre["<b>failed-precondition / already-exists / resource-exhausted</b><br/>illegal_transition · trip_already_accepted · eta_not_available<br/>active_trip_exists · request_id_taken · driver_offline · eta_throttled"]
    epay["<b>failed-precondition</b><br/>payment_not_authorized"]
    e503["<b>unavailable</b><br/>routes_unavailable · payment_failed"]
    e500["<b>internal</b><br/>uncaught throw"]

    call --> auth
    auth -->|no| e401
    auth -->|yes| val
    val -->|no| e400
    val -->|yes| trip
    trip -->|no| e404
    trip -->|yes| who
    who -->|no| e403
    who -->|yes| sm
    sm -->|no| epre
    sm -->|yes| pay
    pay -->|no| epay
    pay -->|yes| ext
    ext -->|no| e503
    ext -->|yes| ok
    ext -.->|"unexpected throw"| e500

    style call fill:#08427B,color:#fff,stroke:#073B6F
    style ok fill:#1168BD,color:#fff,stroke:#0E5AA7
    style e401 fill:#438DD5,color:#fff,stroke:#3579B8
    style e400 fill:#438DD5,color:#fff,stroke:#3579B8
    style e404 fill:#438DD5,color:#fff,stroke:#3579B8
    style e403 fill:#438DD5,color:#fff,stroke:#3579B8
    style epre fill:#438DD5,color:#fff,stroke:#3579B8
    style epay fill:#438DD5,color:#fff,stroke:#3579B8
    style e503 fill:#438DD5,color:#fff,stroke:#3579B8
    style e500 fill:#999,color:#fff,stroke:#888
```

### Legend

- **Dark blue**: entry point
- **Mid blue**: success
- **Blue**: envelope outputs (`code` / `details.reason`)
- **Gray**: an uncaught error, which Firebase turns into a generic `internal`
- **Dashed arrow**: can happen at any step, not only after the external call

**One check order for every trip callable:** auth → validation → trip exists → who (role / participant) → state (transition, `trip_already_accepted`, `active_trip_exists`, `driver_offline`, ETA state and throttle) → payment → external calls. The first failing check decides the error, so the same bad request always gets the same `reason`.

**Where external calls sit:** some endpoints call Routes or Stripe *before* their transaction (`requestRide`; `updateTripStatus` on accept and start). They first run checks 1–6 outside the transaction as a fast pre-check, so a request that would fail never costs a Routes or Stripe call. The transaction then re-runs checks 3–6 in the same order, because the trip may have changed in between. Calls that must follow the commit (capture, cancel PaymentIntent) come last.

Not every endpoint runs every check: `getRoute` has no trip (it skips 3–6), and `requestRide` creates one: its step 3 is the idempotency lookup of `trips/{requestId}` (an existing trip of the caller's → return it; another user's → `request_id_taken`), and `active_trip_exists` is its state check. Each endpoint note lists only the outcomes it can return.

---

## Non-callable endpoints

**`stripeWebhook`** (`onRequest`) answers Stripe, not the app, so it uses plain HTTP statuses and Stripe's retry rules:

| Condition | Status | Body | Stripe does |
|-----------|--------|------|-------------|
| Not `POST` | 405 | — | Retries (non-2xx) |
| `Stripe-Signature` invalid or missing | 400 | `{ "reason": "invalid_signature" }` | Retries (non-2xx); will keep failing until the webhook secret is fixed |
| `livemode: true` event | 400 | `{ "reason": "livemode_rejected" }` | Retries (non-2xx); can't happen on a test-mode endpoint |
| Event type not handled | 200 | `{ "reason": "ignored_event_type" }` | Done |
| `stripeEvents/{evt_id}` already exists | 200 | `{ "reason": "duplicate_event" }` | Done |
| Processed | 200 | `{ "received": true }` | Done |
| `metadata.tripId` missing or trip not found | 200 | `{ "reason": "trip_not_found" }` (event recorded with `tripId: null`, logged) | Done |
| Declined card on a `searching` trip: trip cancelled, but the Stripe cancel failed | 200 | `{ "received": true }` (failure logged, manual cleanup) | Done |
| Transaction or other failure | 500 | — | Retries for up to 3 days |

Stripe retries **every** non-2xx response, not only 5xx.

**`cancelStaleRequests`** (scheduled) has no caller. A failure on one trip is logged with `logger.error({ tripId, reason })` and the loop moves on; the next run retries it.

---

## Rules for New Endpoints

- Throw through one helper, `fail(code, reason, message, extras?)` in `functions/src/lib/errors.ts` *(planned)*. Don't build `HttpsError`s by hand, and never throw without a `reason`.
- Add each new `reason` to the shared `ApiErrorReason` union type (in the shared types next to `TripStatus`), so the app's `switch` won't compile until it handles the new reason.
- The app maps `reason` to user-facing text in **one place** (`src/services/apiErrors.ts` *(planned)*). Screens don't read `message` directly; it's for logs and debugging.
- The app may pre-check things for better UX, e.g. hide "Accept" when a trip isn't `searching`. It must still handle the server's error, because the server is the source of truth.
- Wrap external calls (Routes, Stripe) so their errors become `routes_unavailable` / `payment_failed`, never a raw SDK error that leaks into `internal`.

```ts
export type ApiErrorReason =
  | 'not_signed_in' | 'validation_error' | 'wrong_role' | 'not_trip_participant'
  | 'trip_not_found' | 'illegal_transition' | 'trip_already_accepted'
  | 'driver_offline' | 'payment_not_authorized' | 'eta_not_available'
  | 'active_trip_exists' | 'request_id_taken' | 'eta_throttled' | 'routes_unavailable' | 'payment_failed';
```

---

## Key Files *(planned)*

| File | Purpose |
|------|---------|
| `functions/src/lib/errors.ts` | `fail()` helper, `ApiErrorReason` → `code` mapping |
| `src/lib/apiTypes.ts` → copied to `functions/src/shared/apiTypes.ts` | `ApiErrorReason`, request/response types (shared; see [API_Conventions](API_Conventions.md)) |
| `src/services/apiErrors.ts` | Maps `FunctionsError.details.reason` to UI text |

---

## Talking Points

- "Why not just use Firebase's codes?" `failed-precondition` covers both "illegal transition" and "another driver got it first". The app shows different messages for those, so it needs `reason`.
- "Why does an uncaught error say only INTERNAL?" Firebase hides the message of a non-`HttpsError` so stack traces and secrets don't leak to clients. That's why every expected failure goes through `fail()`.

---

## Related Notes

- [API Endpoints](README.md)
- [API_Conventions](API_Conventions.md)
- [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md)
- [Stripe_Webhook](HTTPS/Stripe_Webhook.md)
- [Backend](../Tech_Stack/Backend.md)
