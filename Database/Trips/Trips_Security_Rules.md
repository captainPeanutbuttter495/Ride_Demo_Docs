---
title: "Trips Security Rules"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, security-rules]
---

# Trips Security Rules

Planned `firestore.rules` for `trips/{tripId}`. **Clients can read, never write.** Every write goes through a Cloud Function (Admin SDK, which bypasses rules). The read rules matter for real: a friend will use the app as a second user, so one rider must never see another rider's trip.

*(planned)*

---

## Rules

```js
match /trips/{tripId} {
  function isRider()  { return request.auth.uid == resource.data.riderId; }
  function isDriver() { return request.auth.uid == resource.data.driverId; }
  function hasDriverRole() {
    return get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'driver';
  }

  allow get, list: if signedIn()
    && (isRider()
        || isDriver()
        || (resource.data.status == 'searching'
            && resource.data.payment.status == 'requires_capture'
            && hasDriverRole()));

  allow create, update, delete: if false;   // Cloud Functions only
}
```

(`signedIn()` is the shared helper defined in [Users_Security_Rules](../Users/Users_Security_Rules.md).)

---

## Line by Line

| Rule | Why |
|------|-----|
| `isRider()` | The rider sees their own trip, at every status, including history. |
| `isDriver()` | The assigned driver sees the trip from `accepted` on. |
| `status == 'searching' && payment.status == 'requires_capture' && hasDriverRole()` | Drivers need to see open requests to accept one, but only once the card hold is authorized. Once accepted, the trip disappears for other drivers. |
| `get(... users/uid)` | Reads the caller's user doc to check the role. It **costs one read per evaluation**, cached within the same request. |
| `allow create, update, delete: if false` | Status, fare and payment must not be client-writable. Functions bypass this. |

### Rules are not filters

For a **list** query, Firestore checks that the *query itself* can only return allowed docs; it does not filter results. So:

- The driver's request list must query `where('status', '==', 'searching')` **and** `where('payment.status', '==', 'requires_capture')`. A query missing either filter is rejected, even if every matching doc happens to qualify.
- The rider's history must query `where('riderId', '==', uid)`, and the driver's `where('driverId', '==', uid)`.

See [Trips_Queries_And_Indexes](Trips_Queries_And_Indexes.md).

### What a `searching` trip reveals to drivers

Any driver can read an open request: pickup and dropoff addresses, the rider's display name, the fare estimate. That is how real rideshare apps work, but it is a privacy point to state on the Play Store **Data safety** form. One fix is to expose only an approximate pickup until a driver accepts, by moving open requests to a separate, reduced `openRequests` collection. This is a **Known gap, to settle before a Play Store submission** (not built for the demo; see [Data Model](../Database_Overview.md)).

---

## Rule Tests (Firestore emulator)

| # | Case | Expected |
|---|------|----------|
| 1 | Rider reads own trip (any status) | allowed |
| 2 | Another rider reads it | denied |
| 3 | Driver (role `driver`) reads a `searching` trip with payment `requires_capture` | allowed |
| 4 | Rider-role user reads a `searching` trip they didn't create | denied |
| 5 | Driver reads an `accepted` trip assigned to someone else | denied |
| 6 | Assigned driver reads it after accept | allowed |
| 7 | Driver lists `where status == 'searching'` and `payment.status == 'requires_capture'` | allowed |
| 7b | Driver lists `where status == 'searching'` only | denied |
| 7c | Driver reads a `searching` trip whose payment is `requires_payment_method` | denied |
| 8 | Driver lists all trips with no filter | denied |
| 9 | Rider lists `where riderId == ownUid` | allowed |
| 10 | Rider updates `status` on own trip | denied |
| 11 | Rider creates a trip directly | denied |
| 12 | Unauthenticated read | denied |

---

## Related Notes

- [Trips_Model](Trips_Model.md)
- [Trips_State_Machine](Trips_State_Machine.md)
- [Trips_Queries_And_Indexes](Trips_Queries_And_Indexes.md)
- [Status_History_Security_Rules](Status_History/Status_History_Security_Rules.md)
- [Driver_Locations_Security_Rules](../Driver_Locations/Driver_Locations_Security_Rules.md)
- [Data Model](../Database_Overview.md)
