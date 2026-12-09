---
title: "Stripe Events Model"
updated: 2026-12-08
status: draft
tags: [database, firestore, stripe-events, payments]
---

# Stripe Events Model

One document per Stripe webhook event that `stripeWebhook` has processed. Its only job is **idempotency**: Stripe delivers webhooks *at least once*, so the same event can arrive twice. The document ID is the Stripe event ID, so "have I seen this event?" is a single existence check.

*(planned)*

---

## Path and Document ID

| | |
|---|---|
| Path | `stripeEvents/{eventId}` |
| Doc ID | Stripe's `evt_...` ID, which makes the doc ID itself the idempotency key |
| Written | By `stripeWebhook` only, after verifying the `Stripe-Signature` header |
| Lifetime | Deleted automatically by a Firestore **TTL policy** on `expireAt` (30 days). Stripe retries for up to 3 days, so 30 days is a wide margin. |

---

## Fields

| Field | Type | Required | Written by | Notes |
|-------|------|----------|------------|-------|
| `type` | string | yes | `stripeWebhook` | `payment_intent.amount_capturable_updated` → `requires_capture` (the trip becomes visible to drivers); `payment_intent.succeeded` → `succeeded` (backup of `completeTrip`'s write); `payment_intent.canceled` → `canceled` (backup of the cancel path's write); `payment_intent.payment_failed` on a `searching` trip → **cancel the trip** (`cancelledBy: 'system'`, `cancelReason: 'payment_not_authorized'`, then cancel the PaymentIntent), not `failed`. `failed` is written only by `completeTrip` after a failed capture. Ranking: `requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`; the last three are terminal, and the webhook never moves a status backwards. |
| `paymentIntentId` | string | yes | `stripeWebhook` | `pi_...` |
| `tripId` | string (FK `trips`) \| null | yes | `stripeWebhook` | From the PaymentIntent's `metadata.tripId`, set by `requestRide`. `null` if missing or the trip isn't found: the event is still recorded and the webhook returns 200. |
| `livemode` | boolean | yes | `stripeWebhook` | Always `false` in this project (test mode). A `true` value is rejected. |
| `receivedAt` | timestamp | yes | `stripeWebhook` | Server timestamp |
| `processedAt` | timestamp \| null | yes | `stripeWebhook` | Written in the **same transaction** as the event doc. It is set (equal to `receivedAt`) whenever the event was handled, including when the never-backwards rule skipped the status write and when `payment_failed` arrived for a trip that isn't `searching`. It is `null` only when no trip document was found (`tripId` null or the trip missing). It is never written later. |
| `expireAt` | timestamp | yes | `stripeWebhook` | `receivedAt + 30 days`, the TTL field |

```ts
export interface StripeEventDoc {
  type: string;
  paymentIntentId: string;
  tripId: string | null;
  livemode: boolean;
  receivedAt: Timestamp;
  processedAt: Timestamp | null;
  expireAt: Timestamp;
}
```

---

## Example Document

`stripeEvents/evt_3Q1a2B3c4D5e6F7g`

```json
{
  "type": "payment_intent.succeeded",
  "paymentIntentId": "pi_3Q1a2B3c4D",
  "tripId": "Tq7vB2nXc9",
  "livemode": false,
  "receivedAt": "2026-12-10T18:22:14Z",
  "processedAt": "2026-12-10T18:22:14Z",
  "expireAt": "2027-01-09T18:22:14Z"
}
```

---

## How `stripeWebhook` Uses It

1. Verify the signature with `stripe.webhooks.constructEvent(rawBody, sig, STRIPE_WEBHOOK_SECRET)`. If it fails, return **400** and write nothing.
2. Start a Firestore transaction:
   - `get(stripeEvents/{event.id})`. If it exists, this is a retry: **commit nothing, return 200**.
   - Otherwise `create` the event doc and update `trips/{tripId}.payment.status` in the same transaction. If there is no trip, the event doc is still created (`tripId` and `processedAt` null) and the webhook returns 200, so Stripe stops retrying.
3. Return **200** quickly. Stripe treats anything other than 2xx as a failure and retries.

Because the event doc and the trip update commit together, a crash halfway can't leave "marked processed but trip not updated".

---

## Relationships

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    TRIPS ||--o{ STRIPE_EVENTS : "payment events (tripId)"

    STRIPE_EVENTS {
        string eventId PK "Stripe evt_ id"
        string type "payment_intent.*"
        string paymentIntentId "pi_ id"
        string tripId FK "ref trips, from PI metadata"
        boolean livemode "always false here"
        timestamp receivedAt "server timestamp"
        timestamp processedAt "server timestamp"
        timestamp expireAt "TTL, +30 days"
    }
```

### Legend

| Notation | Meaning |
|----------|---------|
| `PK` | Doc ID = Stripe event ID (the idempotency key) |
| `FK` | Stored reference from the PaymentIntent metadata, not enforced by Firestore |
| `\|\|--o{` | A trip has zero or many events (authorized, captured or canceled, failed) |

All *(planned)*. The Stripe API itself is an external system and isn't drawn here; see the architecture notes.

---

## Who Writes, Who Reads

| Actor | Read | Write |
|-------|------|-------|
| Any client | no | no |
| `stripeWebhook` | yes | create only (all fields in one transaction) |

---

## Talking Points

- **At-least-once delivery** is normal for webhooks (Stripe, GitHub, Shopify). The handler has to be idempotent; storing the event ID is the standard way.
- **Why not just check `trips.payment.status`?** That would only tell you the status, not whether *this* event was handled. Events can also arrive out of order (`succeeded` before `amount_capturable_updated`). The event-ID doc handles duplicates, and the status ranking (`requires_payment_method` < `requires_capture` < `succeeded` / `canceled` / `failed`) handles order: a late, lower-ranked event never overwrites a later status.
- **TTL** deletes old docs automatically, so the collection doesn't grow forever. Each delete is billed like a normal delete, but no code is needed.

---

## Related Notes

- [Stripe_Events_Security_Rules](Stripe_Events_Security_Rules.md)
- [Stripe_Events_Queries_And_Indexes](Stripe_Events_Queries_And_Indexes.md)
- [Trips_Model](../Trips/Trips_Model.md)
- [External_Services](../../Tech_Stack/External_Services.md)
- [Backend](../../Tech_Stack/Backend.md)
- [Data Model](../Database_Overview.md)
