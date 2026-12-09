---
title: "cancelStaleRequests"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, scheduled, trips]
---

# cancelStaleRequests

Runs every minute. It cancels `searching` trips that passed `requestExpiresAt` (created + 2 min, not reset when the card is authorized; decided 2026-12-08) and releases their card holds. This is the "no driver found" path; there is no `expired` status.

*(planned)*

---

## Summary

| | |
|---|---|
| Type | Scheduled (`onSchedule('every 1 minutes')`), Cloud Scheduler |
| Called by | Nobody. Runs as the functions service account. |
| Secrets | `STRIPE_SECRET_KEY` |
| Writes | `trips/{tripId}` (incl. `payment.status` after the Stripe cancel), `statusHistory`, rider `users.activeTripId` |
| External | Stripe `paymentIntents.cancel` |
| State machine | `searching → cancelled` (`cancelledBy: 'system'`) |
| Index | Composite D in [Trips_Queries_And_Indexes](../../Database/Trips/Trips_Queries_And_Indexes.md): `(status, requestExpiresAt)` |

There is no request or response. Failures are logged, not returned ([Error_Envelope](../Error_Envelope.md)).

---

## Behavior

1. Query `trips` with `where('status', '==', 'searching')`, `where('requestExpiresAt', '<', now)`, `limit(100)`.
2. For each trip, a **transaction**:
   - Re-read the trip. If it's no longer `searching` (a driver accepted at that moment), skip it.
   - `cancelReason` = `'payment_not_authorized'` if `payment.status == 'requires_payment_method'` (the rider never confirmed the card), else `'no_driver'`.
   - Write `status: 'cancelled'`, `cancelledBy: 'system'`, `cancelReason`, `cancelledAt`, `etaSeconds: null`, `updatedAt`.
   - History entry `{ from: 'searching', to: 'cancelled', byUid: 'system', byRole: 'system', reason: cancelReason }`.
   - Clear the rider's `users.activeTripId`. There is no driver to clear.
3. After each commit: `paymentIntents.cancel(paymentIntentId, { idempotencyKey: 'cancel-' + tripId })`. This releases the hold, or just closes an unconfirmed PaymentIntent. On success, the function writes `payment.status: 'canceled'` itself; the `payment_intent.canceled` webhook writes the same value again as a backup. On failure, `payment.status` stays as it was, and the error is logged and cleaned up by hand (decided 2026-12-08, the same rule as [Update_Trip_Status](../Callable/Update_Trip_Status.md)).
4. Each trip is independent: one failure is logged (`logger.error({ tripId, reason })`) and the loop continues. The next run picks the trip up again if it's still `searching`.

A trip may live up to ~3 minutes in total (2 min timeout + up to 1 min until the next run). The rider app can show "no drivers found" at `requestExpiresAt` from its own timer, and the server catches up.

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant C as Cloud Scheduler
    participant Fn as cancelStaleRequests
    participant DB as Firestore
    participant S as Stripe API
    participant R as Rider app
    C->>Fn: every 1 minute
    Fn->>DB: query searching AND requestExpiresAt < now
    loop each stale trip
        Fn->>DB: transaction: still searching? → cancelled, history, clear activeTripId
        Fn->>S: paymentIntents.cancel (idempotencyKey)
        DB-)R: trip listener: cancelled (no_driver / payment_not_authorized)
    end
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid arrow | Call |
| Open arrow | Realtime listener update |
| `loop` | Once per stale trip |

---

## Example

Trip `Tq7vB2nXc9`, created 18:05:40, `requestExpiresAt` 18:07:40, the card hold authorized, no driver accepted. The run at 18:08:00:

```json
// trips/Tq7vB2nXc9 after the run (changed fields)
{ "status": "cancelled", "cancelledBy": "system", "cancelReason": "no_driver",
  "cancelledAt": "2026-12-10T18:08:00Z", "payment": { "paymentIntentId": "pi_3Q1a2B3c4D", "status": "requires_capture" } }
// statusHistory entry
{ "from": "searching", "to": "cancelled", "byUid": "system", "byRole": "system", "reason": "no_driver" }
```

Then `paymentIntents.cancel` succeeds, and the function sets `payment.status` to `canceled`; the webhook repeats it. Had the rider never confirmed the card, `cancelReason` would be `payment_not_authorized`.

---

## Talking Points

- "Why a stored `requestExpiresAt` instead of `createdAt + 2 min`?" Firestore queries can't do arithmetic on fields.
- "Why re-check inside the transaction?" The query result is a snapshot. A driver may accept between the query and the write, and the transaction makes that a skip instead of cancelling an accepted trip.
- **Cost:** 1,440 runs a day, each one indexed query, which usually returns nothing. That's well within the free tier.

---

## Related Notes

- [API Endpoints](../README.md)
- [Trips_State_Machine](../../Database/Trips/Trips_State_Machine.md)
- [Trips_Queries_And_Indexes](../../Database/Trips/Trips_Queries_And_Indexes.md)
- [Request_Ride](../Callable/Request_Ride.md)
- [Stripe_Webhook](../HTTPS/Stripe_Webhook.md)
- [Error_Envelope](../Error_Envelope.md)
