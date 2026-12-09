---
title: "Stripe Events Queries and Indexes"
updated: 2026-12-08
status: draft
tags: [database, firestore, stripe-events, indexes]
---

# Stripe Events Queries and Indexes

*(planned)*

---

## Queries

| # | Who | Function | Query | Index |
|---|-----|----------|-------|-------|
| 1 | Functions | `stripeWebhook` | `transaction.get(doc(db, 'stripeEvents', event.id))`, then `transaction.create(...)` | none (doc get) |
| 2 | Developer | debugging | Console filter `tripId == ...` | automatic single-field |

---

## Indexes and TTL

No composite indexes. Two pieces of configuration:

1. **TTL policy** on `expireAt` (set once with the console or `gcloud firestore fields ttls update expireAt --collection-group=stripeEvents --enable-ttl`). Firestore deletes expired docs in the background, usually within a day of expiry. Each TTL delete is billed as a normal document delete, so it costs little but is not free.
2. **Index override:** don't index `expireAt` (it is never queried). Firestore's docs recommend this for TTL fields with timestamp values written in sequence, to avoid hotspots.

```json
{
  "indexes": [],
  "fieldOverrides": [
    {
      "collectionGroup": "stripeEvents",
      "fieldPath": "expireAt",
      "ttl": true,
      "indexes": []
    }
  ]
}
```

---

## Reads and Writes per Trip

| Operation | Count |
|-----------|-------|
| Events per completed trip | ~2 to 3 (`amount_capturable_updated` after the hold, `succeeded` after capture) |
| Per event | 1 read (existence check) + 1 write (event doc) + 1 write (trip `payment.status`, also counted under trip writes in [Data Model](../Database_Overview.md)) |
| A Stripe retry | 1 read, no writes |

Small next to driver location.

---

## Related Notes

- [Stripe_Events_Model](Stripe_Events_Model.md)
- [Stripe_Events_Security_Rules](Stripe_Events_Security_Rules.md)
- [Trips_Queries_And_Indexes](../Trips/Trips_Queries_And_Indexes.md)
- [Data Model](../Database_Overview.md)
