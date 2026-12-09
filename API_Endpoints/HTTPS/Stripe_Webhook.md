---
title: "stripeWebhook"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, https, stripe, webhook]
---

# stripeWebhook

A public HTTPS endpoint Stripe calls when a PaymentIntent changes. It verifies the signature, records the event once (`stripeEvents/{evt_id}`), and updates `trips.payment.status`. The `requires_capture` update is the one that **makes a new trip visible to drivers**.

*(planned)*

---

## Summary

| | |
|---|---|
| Type | HTTPS (`onRequest`), `POST` only |
| Called by | Stripe (test mode). Locally: `stripe listen --forward-to <emulator URL>/stripeWebhook` |
| Auth | `Stripe-Signature` header verified with `STRIPE_WEBHOOK_SECRET`. No Firebase auth. |
| Secrets | `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET` |
| Writes | `stripeEvents/{eventId}` (create), `trips/{tripId}.payment.status`, `updatedAt`; on a declined card while `searching`: the trip cancel fields, `statusHistory`, rider `users.activeTripId` |
| Reads | `trips/{tripId}` |

---

## Events Handled

From [Stripe_Events_Model](../../Database/Stripe_Events/Stripe_Events_Model.md):

| Stripe event | `trips.payment.status` | Meaning |
|--------------|------------------------|---------|
| `payment_intent.amount_capturable_updated` | `requires_capture` | The rider confirmed the card in PaymentSheet; the hold exists. **The trip is now visible to drivers.** |
| `payment_intent.succeeded` | `succeeded` | Captured by [Complete_Trip](../Callable/Complete_Trip.md) |
| `payment_intent.payment_failed` | see below | Card declined. On a `searching` trip, the webhook **cancels the trip** (decided 2026-12-08). |
| `payment_intent.canceled` | `canceled` | Backup: the function that cancelled already wrote it |
| anything else | — | `200 ignored_event_type`, nothing written |

Configure the Stripe endpoint to send only these four event types.

**Who writes `payment.status`** (decided 2026-12-08): the function that calls Stripe writes the new status, and only **after** its Stripe call succeeds. The webhook writes the same value again as a backup and never moves a status backwards. The stored status is never ahead of Stripe. `requires_capture` is the one value only the webhook writes, because the card is confirmed in the app, not by a function. `failed` now means only a failed capture in [Complete_Trip](../Callable/Complete_Trip.md).

### Declined card while `searching` (decided 2026-12-08)

The trip is **cancelled on the first decline**. On `payment_intent.payment_failed` for a trip whose `status == 'searching'`:

1. In the webhook's transaction, along with the `stripeEvents` record:
   - Trip: `status: 'cancelled'`, `cancelledBy: 'system'`, `cancelReason: 'payment_not_authorized'`, `cancelledAt`, `etaSeconds: null`, `updatedAt`.
   - A statusHistory entry `{ from: 'searching', to: 'cancelled', byUid: 'system', byRole: 'system', reason: 'payment_not_authorized' }`.
   - Clear the rider's `users.activeTripId`.
2. After commit: `paymentIntents.cancel(paymentIntentId, { idempotencyKey: 'cancel-' + tripId })`. On success, write `payment.status: 'canceled'`. On failure, log it; `payment.status` stays as it was, and cleanup is manual.
3. Return 200.

If the trip isn't `searching`, the event is recorded and the trip is left alone. If it's `completed`, the webhook writes `failed` as a backup of [Complete_Trip](../Callable/Complete_Trip.md). A late `amount_capturable_updated` on a cancelled trip can't make it visible again: the drivers' query also requires `status == 'searching'`.

The rider app sees the trip go `cancelled` with `cancelReason: 'payment_not_authorized'` through its trip listener. It closes PaymentSheet, and the rider starts a **new** request (a new `requestId`; see [Request_Ride](../Callable/Request_Ride.md)).

---

## Request / Response

Request: Stripe's raw JSON event body plus the `Stripe-Signature` header. The function uses `req.rawBody`, because the signature is computed over the exact bytes, so parsed-and-reserialized JSON fails verification.

| Condition | Status | Body |
|-----------|--------|------|
| Not `POST` | 405 | — |
| Signature invalid or missing | 400 | `{ "reason": "invalid_signature" }` |
| `event.livemode == true` | 400 | `{ "reason": "livemode_rejected" }` |
| Unhandled event type | 200 | `{ "reason": "ignored_event_type" }` |
| `stripeEvents/{evt_id}` already exists | 200 | `{ "reason": "duplicate_event" }` |
| Processed | 200 | `{ "received": true }` |
| `metadata.tripId` missing or trip not found | 200 | `{ "reason": "trip_not_found" }`, event recorded with `tripId: null`, logged |
| Declined card on a `searching` trip: trip cancelled, but the Stripe cancel failed | 200 | `{ "received": true }`, failure logged, manual cleanup |
| Transaction or other failure | 500 | — (Stripe retries for up to 3 days) |

These are plain HTTP responses, not the callable envelope. See the webhook table in [Error_Envelope](../Error_Envelope.md).

---

## Behavior

1. `stripe.webhooks.constructEvent(req.rawBody, sig, STRIPE_WEBHOOK_SECRET)` → 400 on failure, nothing written.
2. Reject `livemode`. Skip types not in the table.
3. `tripId = event.data.object.metadata.tripId` (set by [Request_Ride](../Callable/Request_Ride.md)).
4. **Transaction:**
   - `get(stripeEvents/{event.id})`. If it exists → commit nothing, 200 `duplicate_event`.
   - `get(trips/{tripId})`.
   - **Never move backwards:** events can arrive out of order (`succeeded` before `amount_capturable_updated`). Apply the new status only if it ranks higher: `requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`, where the last three are terminal and none overwrites another.
   - `create stripeEvents/{event.id}` with `type`, `paymentIntentId`, `tripId`, `livemode`, `receivedAt`, `processedAt`, `expireAt = receivedAt + 30 days`. `processedAt` is a server timestamp whenever the event was handled, including when the never-backwards rule skips the write. It's `null` **only** when no trip document was found (`tripId` missing, or no such trip). It's written in this same transaction and never later ([Stripe_Events_Model](../../Database/Stripe_Events/Stripe_Events_Model.md)).
   - Update `trips/{tripId}.payment.status` and `updatedAt` (backup write, never backwards), or, for `payment_failed` on a `searching` trip, cancel the trip as described above.
5. `payment_failed` on a `searching` trip only, after commit: `paymentIntents.cancel`, then write `payment.status: 'canceled'` if it succeeded. Every other event makes no Stripe API call.
6. Return 200 quickly. A failed cancel is logged and still returns 200, because a Stripe retry wouldn't help: the trip is already cancelled, and cleanup is manual.

The webhook changes `trips.status` in exactly one case: a declined card on a `searching` trip → `cancelled`. A rider who never confirms the card at all (no decline event) is cancelled by [Cancel_Stale_Requests](../Scheduled/Cancel_Stale_Requests.md) at `requestExpiresAt`, also with `payment_not_authorized`.

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant S as Stripe
    participant Fn as stripeWebhook
    participant DB as Firestore
    participant D as Driver app
    S->>Fn: POST event + Stripe-Signature
    Fn->>Fn: constructEvent(rawBody, sig, whsec)
    alt bad signature
        Fn-->>S: 400 invalid_signature
    else valid
        Fn->>DB: transaction: get stripeEvents/{evt_id}
        alt already exists
            Fn-->>S: 200 duplicate_event
        else new
            Fn->>DB: create stripeEvents/{evt_id}, trips.payment.status
            Fn-->>S: 200 received
            DB-)D: requires_capture → trip appears in incoming requests
        end
    end
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid / dashed arrow | Request / response |
| Open arrow | Realtime listener update (driver query matches the trip) |
| `alt` | Branches of the handler |

---

## Example

```json
// POST /stripeWebhook, header Stripe-Signature: t=...,v1=...  (body trimmed)
{ "id": "evt_3Q1a2B3c4D5e6F7g", "type": "payment_intent.amount_capturable_updated", "livemode": false,
  "data": { "object": { "id": "pi_3Q1a2B3c4D", "status": "requires_capture",
                        "metadata": { "tripId": "Tq7vB2nXc9", "riderId": "k3Jd8sQ2xYb9LmN4F2A" } } } }
// response
200 { "received": true }
// same event delivered again
200 { "reason": "duplicate_event" }
```

Effect: `stripeEvents/evt_3Q1a2B3c4D5e6F7g` is created, and `trips/Tq7vB2nXc9.payment.status` goes from `requires_payment_method` to `requires_capture`, so the trip now shows in drivers' incoming requests.

---

## Talking Points

- "Why verify signatures?" Anyone can POST to a public URL. Without the check, a forged `amount_capturable_updated` would show an unpaid trip to drivers.
- "Why store event IDs instead of checking the trip's status?" Stripe delivers at least once and out of order. The event ID is an order-independent idempotency key, and the "never move backwards" rule handles ordering.
- "Why is the status update in the same transaction as the event record?" A crash between them can't leave the event "processed" while the trip isn't updated.

---

## Related Notes

- [API Endpoints](../README.md)
- [Stripe_Events_Model](../../Database/Stripe_Events/Stripe_Events_Model.md)
- [Stripe_Events_Security_Rules](../../Database/Stripe_Events/Stripe_Events_Security_Rules.md)
- [Request_Ride](../Callable/Request_Ride.md)
- [Complete_Trip](../Callable/Complete_Trip.md)
- [External_Services](../../Tech_Stack/External_Services.md)
- [Error_Envelope](../Error_Envelope.md)
