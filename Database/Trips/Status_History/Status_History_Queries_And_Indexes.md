---
title: "Status History Queries and Indexes"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, status-history, indexes]
---

# Status History Queries and Indexes

*(planned)*

---

## Queries

| # | Who | Screen / function | Query | Index |
|---|-----|-------------------|-------|-------|
| 1 | Rider, driver | Trip Complete screen: timeline *(optional)* | `collection(db, 'trips', tripId, 'statusHistory')`, `orderBy('at', 'asc')` | none (single-field, automatic) |
| 2 | Functions | every status change | `transaction.create(historyRef, {...})` | none |
| 3 | Developer | debugging | Firebase console, or a collection-group query `collectionGroup('statusHistory').where('byUid', '==', 'system')` | single-field, but **collection-group scope** must be enabled (see below) |

Query 1 is a one-time `getDocs`, not a listener: the timeline doesn't need live updates.

---

## Indexes

Ordering one subcollection by one field uses the automatic single-field index. A collection-group query across all trips needs the field enabled at collection-group scope:

```json
{
  "indexes": [],
  "fieldOverrides": [
    {
      "collectionGroup": "statusHistory",
      "fieldPath": "byUid",
      "indexes": [
        { "order": "ASCENDING", "queryScope": "COLLECTION" },
        { "order": "ASCENDING", "queryScope": "COLLECTION_GROUP" }
      ]
    }
  ]
}
```

This override is optional: add it only if the debugging query is actually used.

---

## Reads and Writes per Trip

| Operation | Count |
|-----------|-------|
| Writes | one per transition: 5 for a completed trip, 2 for a timed-out request |
| Reads | ~5 if the timeline is shown on Trip Complete, otherwise 0 |

---

## Related Notes

- [Status_History_Model](Status_History_Model.md)
- [Status_History_Security_Rules](Status_History_Security_Rules.md)
- [Trips_Queries_And_Indexes](../Trips_Queries_And_Indexes.md)
- [Data Model](../../Database_Overview.md)
