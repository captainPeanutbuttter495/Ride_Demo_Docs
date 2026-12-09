---
title: "Trips Queries and Indexes"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, indexes]
---

# Trips Queries and Indexes

Every query against `trips`, who runs it, and the composite indexes they need. Firestore builds single-field indexes automatically, but a query that combines an equality filter with a range filter or `orderBy` on a **different** field needs a composite index in `firestore.indexes.json`.

*(planned)*

---

## Queries

| # | Who | Screen / function | Query | Index |
|---|-----|-------------------|-------|-------|
| 1 | Rider, driver | Trip screens and Trip Complete | `onSnapshot(doc(db, 'trips', tripId))`, kept open while the trip screen is open, including after `completed` / `cancelled` when `users.activeTripId` is already `null` (the rules still let the rider and assigned driver read a finished trip; no `lastTripId` field) | none (doc get) |
| 2 | Driver | Driver Home: incoming requests | `where('status', '==', 'searching')`, `where('payment.status', '==', 'requires_capture')`, `orderBy('createdAt', 'asc')`, `limit(10)` | **composite A** |
| 3 | Rider | Trip history *(planned)* | `where('riderId', '==', uid)`, `orderBy('createdAt', 'desc')`, `limit(20)` | **composite B** |
| 4 | Driver | Trip history *(planned)* | `where('driverId', '==', uid)`, `orderBy('createdAt', 'desc')`, `limit(20)` | **composite C** |
| 5 | `cancelStaleRequests` | scheduled, every minute | `where('status', '==', 'searching')`, `where('requestExpiresAt', '<', now)` | **composite D** |
| 6 | Functions | `updateTripStatus`, `completeTrip`, `stripeWebhook` | `transaction.get(tripRef)` by ID | none |

Query 2 is a listener: the request card appears the moment a rider requests. Query 5 runs on the server with the Admin SDK; rules don't apply, but indexes still do.

---

## Indexes (`firestore.indexes.json`)

```json
{
  "indexes": [
    {
      "collectionGroup": "trips",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "status", "order": "ASCENDING" },
        { "fieldPath": "payment.status", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "ASCENDING" }
      ]
    },
    {
      "collectionGroup": "trips",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "riderId", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "trips",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "driverId", "order": "ASCENDING" },
        { "fieldPath": "createdAt", "order": "DESCENDING" }
      ]
    },
    {
      "collectionGroup": "trips",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "status", "order": "ASCENDING" },
        { "fieldPath": "requestExpiresAt", "order": "ASCENDING" }
      ]
    }
  ],
  "fieldOverrides": [
    {
      "collectionGroup": "trips",
      "fieldPath": "route.polyline",
      "indexes": []
    }
  ]
}
```

| Index | Serves | Note |
|-------|--------|------|
| A `status, payment.status, createdAt` | Query 2 | Oldest paid request first |
| B `riderId, createdAt desc` | Query 3 | |
| C `driverId, createdAt desc` | Query 4 | |
| D `status, requestExpiresAt` | Query 5 | Equality on `status`, range on `requestExpiresAt` |
| Override: `route.polyline` not indexed | — | Long string never queried; skipping its index saves storage and write cost |

If an index is missing, the emulator and the SDK return an error with a link that creates it; the JSON file keeps them in source control and deploys them with `firebase deploy --only firestore:indexes`.

---

## Reads and Writes per Trip

| Operation | Count |
|-----------|-------|
| Writes to the trip doc | ~8 status/payment writes (including the webhook's backup write) + up to ~40 ETA writes from `refreshTripEta` (client 30 s and 200 m, server minimum 20 s) |
| Rider listener reads | one per trip write, ~48 |
| Assigned driver listener reads | ~48 |
| Other online drivers | one read when a request appears, one when it leaves the `searching` result set |
| `cancelStaleRequests` | 1 query per minute; **an empty result still costs 1 read**, so ~1,440 reads/day with no traffic |

The ETA writes are the part to keep throttled: each one also triggers a read for both listeners and a paid Routes API call.

---

## Related Notes

- [Trips_Model](Trips_Model.md)
- [Trips_Security_Rules](Trips_Security_Rules.md)
- [Trips_State_Machine](Trips_State_Machine.md)
- [Status_History_Queries_And_Indexes](Status_History/Status_History_Queries_And_Indexes.md)
- [Data Model](../Database_Overview.md)
