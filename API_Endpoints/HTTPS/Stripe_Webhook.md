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
| Writes | `stripeEvents/{eventId}` (create), `trips/{tripId}.payment.status`, `updatedAt` |
| Reads | `trips/{tripId}` |

---

## Events Handled

From [[Stripe_Events_Model]]:

| Stripe event | `trips.payment.status` | Meaning |
|--------------|------------------------|---------|
| `payment_intent.amount_capturable_updated` | `requires_capture` | The rider confirmed the card in PaymentSheet; the hold exists. **The trip is now visible to drivers.** |
| `payment_intent.succeeded` | `succeeded` | Captured by [[Complete_Trip]] |
| `payment_intent.payment_failed` | `failed` | Card declined during confirmation, or capture failed |
| `payment_intent.canceled` | `canceled` | Hold released by a cancel or [[Cancel_Stale_Requests]] |
| anything else | — | `200 ignored_event_type`, nothing written |

Configure the Stripe endpoint to send only these four event types.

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
| Transaction or other failure | 500 | — (Stripe retries for up to 3 days) |

These are plain HTTP responses, not the callable envelope. See the webhook table in [[Error_Envelope]].

---

## Behavior

1. `stripe.webhooks.constructEvent(req.rawBody, sig, STRIPE_WEBHOOK_SECRET)` → 400 on failure, nothing written.
2. Reject `livemode`. Skip types not in the table.
3. `tripId = event.data.object.metadata.tripId` (set by [[Request_Ride]]).
4. **Transaction:**
   - `get(stripeEvents/{event.id})`. If it exists → commit nothing, 200 `duplicate_event`.
   - `get(trips/{tripId})`.
   - **Never move backwards:** events can arrive out of order (`succeeded` before `amount_capturable_updated`). Apply the new status only if it ranks higher: `requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`, where the last three are terminal and none overwrites another.
   - `create stripeEvents/{event.id}` with `type`, `paymentIntentId`, `tripId`, `livemode`, `receivedAt`, `processedAt`, `expireAt = receivedAt + 30 days`.
   - Update `trips/{tripId}.payment.status` and `updatedAt`.
5. Return 200 quickly. No Stripe API calls are made here.

The webhook **doesn't change `trips.status`**. A `payment_failed` during confirmation leaves the trip `searching` and invisible; the rider can retry in PaymentSheet, or [[Cancel_Stale_Requests]] cancels it with `payment_not_authorized`.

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

- [[API_Endpoints/README|API Endpoints]]
- [[Stripe_Events_Model]]
- [[Stripe_Events_Security_Rules]]
- [[Request_Ride]]
- [[Complete_Trip]]
- [[External_Services]]
- [[Error_Envelope]]
