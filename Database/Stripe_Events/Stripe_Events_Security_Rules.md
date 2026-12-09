---
title: "Stripe Events Security Rules"
updated: 2026-12-08
status: draft
tags: [database, firestore, stripe-events, security-rules]
---

# Stripe Events Security Rules

Planned `firestore.rules` for `stripeEvents/{eventId}`. This collection is **server-only**: no client has any reason to read or write it.

*(planned)*

---

## Rules

```js
match /stripeEvents/{eventId} {
  allow read, write: if false;   // stripeWebhook (Admin SDK) only
}
```

---

## Line by Line

| Rule | Why |
|------|-----|
| `allow read, write: if false` | Clients get no access. The Admin SDK in `stripeWebhook` bypasses rules. Firestore denies by default anyway, but an explicit block documents the intent and stops a future broad `match /{document=**}` rule from opening it. |

The real security for this flow is **not** in Firestore rules. It is:

| Control | Where |
|---------|-------|
| Webhook signature check (`Stripe-Signature` + signing secret) | `stripeWebhook` |
| Signing secret held in Secret Manager (`defineSecret`) | [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md) |
| Reject `livemode: true` events | `stripeWebhook` |
| Idempotency through the event doc | [Stripe_Events_Model](Stripe_Events_Model.md) |

---

## Rule Tests (Firestore emulator)

| # | Case | Expected |
|---|------|----------|
| 1 | Signed-in user reads an event doc | denied |
| 2 | Signed-in user creates an event doc | denied |
| 3 | Unauthenticated read | denied |

The webhook itself is tested in the Functions emulator with `stripe trigger payment_intent.succeeded` and by sending the same event twice (the second must change nothing). See [Testing](../../Tech_Stack/Testing.md).

---

## Related Notes

- [Stripe_Events_Model](Stripe_Events_Model.md)
- [Stripe_Events_Queries_And_Indexes](Stripe_Events_Queries_And_Indexes.md)
- [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md)
- [Data Model](../Database_Overview.md)
