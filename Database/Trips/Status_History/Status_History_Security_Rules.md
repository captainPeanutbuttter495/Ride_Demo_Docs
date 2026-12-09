---
title: "Status History Security Rules"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, status-history, security-rules]
---

# Status History Security Rules

Planned `firestore.rules` for `trips/{tripId}/statusHistory/{entryId}`. Read access follows the parent trip: only its rider and assigned driver. No client writes.

*(planned)*

---

## Rules

```js
match /trips/{tripId}/statusHistory/{entryId} {
  function trip() {
    return get(/databases/$(database)/documents/trips/$(tripId)).data;
  }

  allow get, list: if signedIn()
    && (request.auth.uid == trip().riderId || request.auth.uid == trip().driverId);

  allow create, update, delete: if false;   // Cloud Functions only
}
```

---

## Line by Line

| Rule | Why |
|------|-----|
| Nested `match` | Rules do **not** cascade: the parent `trips` rule doesn't cover subcollections, so this needs its own block. |
| `get(... trips/$(tripId))` | Looks up the parent to check participants. One extra read per request (the two `trip()` calls share it). |
| No `status == 'searching'` clause | Other drivers browsing open requests don't need the history. |
| `if false` for writes | The history must only come from the functions that change the status. |

---

## Rule Tests (Firestore emulator)

| # | Case | Expected |
|---|------|----------|
| 1 | Rider lists history of own trip | allowed |
| 2 | Assigned driver lists it | allowed |
| 3 | Another driver lists history of a `searching` trip | denied |
| 4 | Rider creates an entry | denied |
| 5 | Rider deletes an entry | denied |
| 6 | Unauthenticated read | denied |

---

## Related Notes

- [Status_History_Model](Status_History_Model.md)
- [Status_History_Queries_And_Indexes](Status_History_Queries_And_Indexes.md)
- [Trips_Security_Rules](../Trips_Security_Rules.md)
- [Data Model](../../Database_Overview.md)
