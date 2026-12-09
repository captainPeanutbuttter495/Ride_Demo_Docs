---
title: "API Conventions"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, conventions]
---

# API Conventions

The rules every RideDemo Cloud Function follows: function types, auth, input shapes, transactions, idempotency and shared types. Each endpoint note assumes these and lists only what differs.

*(planned)*

---

## Function Types

| Type | Firebase API | Used for | Auth |
|------|--------------|----------|------|
| Callable | `onCall` (2nd gen) | Everything the app calls | Firebase ID token checked automatically; `request.auth.uid` is the caller |
| HTTPS | `onRequest` | `stripeWebhook` only | No Firebase auth. The `Stripe-Signature` header is verified instead. |
| Scheduled | `onSchedule` | `cancelStaleRequests` | No caller; runs as the service account |

**Why callables, not REST routes:** the client SDK (`httpsCallable`) attaches the user's ID token, Firebase verifies it before the handler runs, and errors arrive as typed `FunctionsError`s. A REST route would need hand-written token checks, CORS and error parsing. There are no URLs, HTTP verbs or path params to design. The function name is the endpoint.

---

## The Shape of Every Callable

```ts
export const requestRide = onCall<RequestRideInput, Promise<RequestRideOutput>>(
  { secrets: [ROUTES_API_KEY, STRIPE_SECRET_KEY], region: FUNCTIONS_REGION },
  async (request) => {
    const uid = requireAuth(request);             // → unauthenticated / not_signed_in
    const input = parse(RequestRideSchema, request.data); // → invalid-argument / validation_error
    // ... authorization checks, transaction, external calls
    return { tripId, fare, status, paymentIntentClientSecret };
  },
);
```

1. **Authenticate:** `requireAuth()` throws `unauthenticated` if `request.auth` is missing. Sign-in is anonymous, so every installed app has a uid.
2. **Validate:** parse `request.data` against a schema. Unknown fields are stripped. Library: **zod** (decision #9, decided 2026-12-08), with schemas shared with the app.
3. **Authorize:** load `users/{uid}` and the trip, and check role and participation (`riderId` / `driverId`). Firestore rules don't apply to the Admin SDK, so **these checks are the only guard**.
4. **Act:** state change in a Firestore transaction; external calls (Routes, Stripe) where the endpoint note says.
5. **Return** a small typed object. The app gets the full trip from its realtime listener, not from the response.

Errors always go through `fail()`; see [Error_Envelope](Error_Envelope.md).

---

## Rules

| Rule | Why |
|------|-----|
| **The client never sends a price, a status it isn't allowed to set, a uid, or a role.** Identity comes from `request.auth.uid`; role from `users/{uid}`; `cancelledBy` from the caller's role. | Anything in `request.data` can be forged. |
| **Locations in, GeoPoints stored.** Inputs use `{ lat, lng, address }`; the server converts to `{ location: GeoPoint, address }` ([Trips_Model](../Database/Trips/Trips_Model.md) `Place`). | Plain JSON over the wire; GeoPoint is a Firestore type. |
| **Money in integer cents**, `currency: 'usd'`. | Matches Stripe `amount`; no float rounding. |
| **Server timestamps** (`FieldValue.serverTimestamp()`) for every time field. | Phone clocks are wrong. |
| **Every status change is one transaction** that also writes a [statusHistory](../Database/Trips/Status_History/Status_History_Model.md) entry and the `activeTripId` pointers. | The trip, the pointers and the audit trail can't disagree. |
| **External calls happen outside the transaction**, before it (Routes, create PaymentIntent) or after it commits (capture, cancel PaymentIntent). | Transactions can retry; a retried Stripe call would double-charge or double-cancel. Stripe calls also pass an `idempotencyKey` (e.g. `capture-{tripId}`). |
| **Responses are small.** Screens render from the trip listener ([Client_Direct_Firestore](Client_Direct_Firestore.md)). | One source of truth; no stale response data. |
| **Secrets via `defineSecret`**, listed per function in `secrets: [...]`. | A function only gets the secrets it declares ([Config_And_Secrets](../Tech_Stack/Config_And_Secrets.md)). |

---

## Shared Types *(planned)*

The request and response types live in one shared module, `src/lib/apiTypes.ts`, next to `TripStatus`, `canTransition`, `computeFare` and the zod schemas. **Sharing (decided 2026-12-08):** `src/lib/` is one folder of pure TypeScript in the app, and a prebuild script copies it to `functions/src/shared/`. There is no npm workspace. The app imports `src/lib/apiTypes.ts` and the functions import `functions/src/shared/apiTypes.ts`; both are the same file. Everything in `src/lib/` must be pure (no React Native, Firebase or Node imports), and `zod` is a dependency of both packages. Function-only code, like `errors.ts`, stays under `functions/src/lib/`.

```ts
export interface LatLngAddress { lat: number; lng: number; address: string }
export interface Fare { estimateCents: number; finalCents: number | null; currency: 'usd' }
export interface RouteSummary { polyline: string; distanceMeters: number; durationSeconds: number }
```

`TripStatus`, `PaymentStatus` and `TripDoc` come from [Trips_Model](../Database/Trips/Trips_Model.md) and are **not redefined** here.

---

## Settings

| Setting | Value | Status |
|---------|-------|--------|
| Region | `us-central1` for both Firestore and Functions, as one config value (`FUNCTIONS_REGION`) | Decided 2026-12-08 (#10) |
| App Check | Off for the demo; turn on before the Play Store release | Decided 2026-12-08 |
| `minInstances` | 0 (scale to zero). Cold starts of ~1–2 s are acceptable for a demo. | *(planned)* |
| Timeout | Default 60 s; `simulateDriver` *(later phase)* longer (see [Simulate_Driver](Callable/Simulate_Driver.md)) | *(planned)* |
| Emulator | The app calls `connectFunctionsEmulator()` in dev; same code paths | *(planned)* |

---

## Related Notes

- [API Endpoints](README.md)
- [Error_Envelope](Error_Envelope.md)
- [Client_Direct_Firestore](Client_Direct_Firestore.md)
- [Backend](../Tech_Stack/Backend.md)
- [Config_And_Secrets](../Tech_Stack/Config_And_Secrets.md)
- [Trips_Model](../Database/Trips/Trips_Model.md)
