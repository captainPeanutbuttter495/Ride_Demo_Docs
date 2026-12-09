---
title: "Users Queries and Indexes"
updated: 2026-12-08
status: draft
tags: [database, firestore, users, indexes]
---

# Users Queries and Indexes

`users` is only ever accessed **by document ID**, never queried. That is the point of using the uid as the doc ID: no index, one read.

*(planned)*

---

## Access Patterns

| Who | Where | Operation | Reads / writes |
|-----|-------|-----------|----------------|
| App | Role Select screen | `setDoc(doc(db, 'users', uid), {...})` (create) | 1 write |
| App | App start / root layout | `onSnapshot(doc(db, 'users', uid))` to get `role` and `activeTripId`, then route to the right screen | 1 read + 1 per change |
| App | Role switch / rename | `updateDoc(...)` | 1 write |
| `requestRide` | function | read rider doc (check no `activeTripId`), set `activeTripId` and `stripeCustomerId` in the trip transaction | 1 read, 1 write |
| `updateTripStatus` (accept) | function | read driver doc (role `driver`, no active trip), set `activeTripId` | 1 read, 1 write |
| `completeTrip`, cancels, `cancelStaleRequests` | function | clear `activeTripId` on rider and driver | 2 writes |

---

## Indexes

None. Single-document gets need no index, and Firestore's automatic single-field indexes cover any ad hoc console query.

```json
{ "indexes": [], "fieldOverrides": [] }
```

---

## Cost per Trip

About **2 reads and 4 writes** (set and clear `activeTripId` for rider and driver), plus the app's listener read on start. Negligible next to driver location.

---

## Related Notes

- [[Users_Model]]
- [[Users_Security_Rules]]
- [[Trips_Queries_And_Indexes]]
- [[Database_Overview|Data Model]]
