---
title: "completeTrip"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, stripe, trips]
---

# completeTrip

The driver ends the ride. The function sets `completed`, fixes the final fare and **captures** the PaymentIntent that `requestRide` authorized.

*(planned)*

---

## Summary

| | |
|---|---|
| Type | Callable (`onCall`) |
| Called by | The trip's assigned driver |
| Secrets | `STRIPE_SECRET_KEY` |
| Writes | `trips/{tripId}`, `statusHistory`, both `users.activeTripId`, `driverLocations.activeTripId` |
| External | Stripe `paymentIntents.capture` |
| State machine | `in_progress → completed` |

---

## Caller and Auth Check

| Check | Failure |
|-------|---------|
| Signed in | `unauthenticated / not_signed_in` |
| Trip exists | `not-found / trip_not_found` |
| Caller is the trip's `driverId` (the rider can't end the ride) | `permission-denied / not_trip_participant` |

---

## Request / Response

```ts
export interface CompleteTripInput { tripId: string }

export interface CompleteTripOutput {
  tripId: string;
  finalCents: number;
  paymentStatus: PaymentStatus;   // 'succeeded' after a successful capture
}
```

## Validation

- `tripId`: non-empty string, ≤ 128 chars. The client sends **no amount**: `finalCents` is computed on the server.

---

## Final Fare (decision #11, confirmed 2026-12-08: upfront pricing)

`finalCents = estimateCents`. A manual-capture PaymentIntent **can't capture more than it authorized**, so the price the rider saw at request is the price charged. The options that were considered:

| Option | How | Trade-off |
|--------|-----|-----------|
| **A. Upfront pricing** *(chosen)* | `finalCents = estimateCents` | Simple, always capturable, and what the rider saw. Matches "price is fixed at request" in [Trips_Model](../../Database/Trips/Trips_Model.md). |
| B. Cap at the authorized amount | Recompute from the driven route, `min(recomputed, estimateCents)` | Only ever lowers the price, and needs the driven distance, which isn't stored. |
| C. Authorize estimate + buffer (e.g. +20 %) | Capture the recomputed fare up to the buffer | Most realistic; holds more on the card than the rider expects. |

The capture uses `amount_to_capture: finalCents`, which equals the authorized amount.

---

## Behavior

1. `requireAuth`, validate.
2. **Transaction 1 (claim):**
   - Read the trip (`trip_not_found`).
   - Caller must be `driverId` (`not_trip_participant`).
   - `canTransition(status, 'completed')` (`illegal_transition`).
   - `payment.status` must be `requires_capture` (`payment_not_authorized`).
   - Write `status: 'completed'`, `completedAt`, `fare.finalCents`, `etaSeconds: null`, history `{ from: 'in_progress', to: 'completed' }`, and clear rider and driver `users.activeTripId` and `driverLocations.activeTripId`.
3. **After commit:** `paymentIntents.capture(paymentIntentId, { amount_to_capture: finalCents }, { idempotencyKey: 'capture-' + tripId })`.
   - Success: update `payment.status: 'succeeded'`. The `payment_intent.succeeded` webhook writes the same value again, which is harmless.
   - Failure: set `payment.status: 'failed'`, log, and return `payment_failed`. The trip stays `completed`: the ride happened.
4. Return `{ tripId, finalCents, paymentStatus }`.

**Why the status is written before the capture:** a capture can't run inside a transaction (it isn't retry-safe). Committing `completed` first means a double-tap or a retried call fails with `illegal_transition` instead of capturing twice. The Stripe idempotency key covers the rest.

---

## Outcomes

`200 { tripId, finalCents, paymentStatus }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `not-found/trip_not_found` · `permission-denied/not_trip_participant` · `failed-precondition/illegal_transition` · `failed-precondition/payment_not_authorized` · `unavailable/payment_failed`. See [Error_Envelope](../Error_Envelope.md).

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant D as Driver app
    participant Fn as completeTrip
    participant DB as Firestore
    participant S as Stripe API
    participant W as stripeWebhook
    participant R as Rider app
    D->>Fn: { tripId }
    Fn->>DB: transaction: check in_progress + driver + requires_capture
    Fn->>DB: write completed, finalCents, history, clear activeTripIds
    Fn->>S: paymentIntents.capture (idempotencyKey)
    S-->>Fn: status succeeded
    Fn->>DB: payment.status = succeeded
    Fn-->>D: { finalCents, paymentStatus }
    DB-)R: trip listener: completed → Trip Complete screen
    S-)W: payment_intent.succeeded (idempotent confirm)
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid / dashed arrow | Call / response |
| Open arrow | Asynchronous: listener update or webhook |

---

## Example

```json
{ "tripId": "Tq7vB2nXc9" }
→ { "tripId": "Tq7vB2nXc9", "finalCents": 1158, "paymentStatus": "succeeded" }
```

---

## Talking Points

- "Why manual capture?" The hold proves the card works before a driver drives over; the rider is charged only for a completed ride.
- "What if the capture fails after the ride?" The trip is still `completed`, and `payment.status: failed` flags it. A real app would retry and contact the rider; the demo shows the state.
- **Authorization expiry:** a Stripe card authorization lasts about 7 days. That's no problem for a 20-minute ride, but it's worth knowing.

---

## Related Notes

- [API Endpoints](../README.md)
- [Request_Ride](Request_Ride.md)
- [Stripe_Webhook](../HTTPS/Stripe_Webhook.md)
- [Trips_State_Machine](../../Database/Trips/Trips_State_Machine.md)
- [Trips_Model](../../Database/Trips/Trips_Model.md)
- [Error_Envelope](../Error_Envelope.md)
