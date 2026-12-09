---
title: "Driver Locations Queries and Indexes"
updated: 2026-12-08
status: draft
tags: [database, firestore, driver-locations, indexes]
---

# Driver Locations Queries and Indexes

`driverLocations` is accessed **by document ID only** for now: the rider knows the driver's uid from `trips.driverId`. The geohash query (nearby cars) is *(later phase)*: it's out of scope for the demo and only documented so it's ready if that phase happens.

*(planned)*

---

## Queries

| # | Who | Screen / function | Query | Index |
|---|-----|-------------------|-------|-------|
| 1 | Driver | Driver Home / Driver Trip | `setDoc` / `updateDoc(doc(db, 'driverLocations', uid), ...)`, throttled | none |
| 2 | Rider | Rider Trip: live car marker | `onSnapshot(doc(db, 'driverLocations', trip.driverId))` from `accepted` until `completed` / `cancelled` | none |
| 3 | Functions | `updateTripStatus` (accept, cancel after accept), `completeTrip` | `update({ activeTripId })` | none |
| 4 | Functions | `refreshTripEta` | `get()` the driver's location to compute the ETA from | none |
| 5 | *(later phase)* Rider Home | nearby cars | `geofire-common` `geohashQueryBounds(center, radius)` → several `where('geohash', '>=', start)`, `where('geohash', '<=', end)` with `where('online', '==', true)` | composite (below) |

---

## Indexes

No composite index is needed for the demo. The `(online, geohash)` index below is *(later phase)*, for query 5. The `location` override can be used now.

```json
{
  "indexes": [
    {
      "collectionGroup": "driverLocations",
      "queryScope": "COLLECTION",
      "fields": [
        { "fieldPath": "online", "order": "ASCENDING" },
        { "fieldPath": "geohash", "order": "ASCENDING" }
      ]
    }
  ],
  "fieldOverrides": [
    {
      "collectionGroup": "driverLocations",
      "fieldPath": "location",
      "indexes": []
    }
  ]
}
```

The `location` override turns off indexing on a GeoPoint that is never filtered on; every indexed field adds write cost on a doc written every 5 s. Query 5 would also need rules allowing `list` for riders, and `geohash` added back to the allowed keys. On 2026-12-08 the user decided that only the active-trip rider may read a location, so this would have to be revisited first (see [Data Model](../Database_Overview.md)).

---

## Reads and Writes per Trip (20 minutes)

| Operation | Unthrottled (1 s) | Throttled ((5 s and 20 m) or 30 s heartbeat) |
|-----------|-------------------|---------------------------|
| Driver writes | 1,200 | ~240 or fewer (never below 40: the 30 s heartbeat) |
| Rider listener reads | 1,200 | ~240 or fewer (never below 40) |
| Idle online driver, no trip | — | about 2 writes a minute (heartbeat), ~120 an hour; no listener reads |
| Rules `get()` on the trip (read check) | Firestore bills a read for each document a rule `get()`s. Each rule evaluation can add one, so throttling cuts these too. Measure the real number before relying on it. | |

Location is **over 80% of a trip's Firestore writes**. That is why it's throttled on the client, backstopped in rules, and kept in its own small doc.

---

## Related Notes

- [Driver_Locations_Model](Driver_Locations_Model.md)
- [Driver_Locations_Security_Rules](Driver_Locations_Security_Rules.md)
- [Trips_Queries_And_Indexes](../Trips/Trips_Queries_And_Indexes.md)
- [Data Model](../Database_Overview.md)
- [Database](../../Tech_Stack/Database.md)
