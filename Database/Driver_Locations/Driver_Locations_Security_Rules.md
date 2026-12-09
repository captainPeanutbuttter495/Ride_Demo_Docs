---
title: "Driver Locations Security Rules"
updated: 2026-12-08
status: draft
tags: [database, firestore, driver-locations, security-rules]
---

# Driver Locations Security Rules

Planned `firestore.rules` for `driverLocations/{driverUid}`. Location is personal data, and a friend will be a real second user watching it, so these rules are real access control: **only the driver writes, and only the rider on that driver's current trip reads.**

*(planned)*

---

## Rules

```js
match /driverLocations/{driverUid} {
  function isOwner() { return signedIn() && request.auth.uid == driverUid; }

  function isActiveRider() {
    return signedIn()
      && resource.data.activeTripId != null
      && get(/databases/$(database)/documents/trips/$(resource.data.activeTripId))
           .data.riderId == request.auth.uid;
  }

  function validPosition(d) {
    return d.location is latlng
      && (d.heading == null || (d.heading is number && d.heading >= 0 && d.heading <= 360))
      && (d.speedMps == null || d.speedMps is number)
      && (d.accuracyM == null || d.accuracyM is number)
      && d.online is bool
      && d.updatedAt == request.time;
  }

  allow get: if isOwner() || isActiveRider();
  allow list: if false;

  allow create: if isOwner()
    && request.resource.data.keys().hasOnly(
         ['online', 'location', 'heading', 'speedMps', 'accuracyM',
          'activeTripId', 'isSimulated', 'updatedAt'])
    && request.resource.data.activeTripId == null
    && request.resource.data.isSimulated == false
    && validPosition(request.resource.data);

  allow update: if isOwner()
    && request.resource.data.diff(resource.data).affectedKeys()
         .hasOnly(['online', 'location', 'heading', 'speedMps', 'accuracyM', 'updatedAt'])
    && validPosition(request.resource.data)
    // throttle backstop: at most one position write per 4 s
    && (!('location' in request.resource.data.diff(resource.data).affectedKeys())
        || request.time > resource.data.updatedAt + duration.value(4, 's'))
    // can't go offline during a trip
    && (request.resource.data.online == true || resource.data.activeTripId == null);

  allow delete: if false;
}
```

---

## Line by Line

| Rule | Why |
|------|-----|
| `isOwner()` | Doc ID = uid, so ownership is one comparison, no lookup. |
| `isActiveRider()` | Reads the trip named by `activeTripId` and checks the caller is its rider. One extra read per check. |
| `allow list: if false` | No "list all drivers" query. Decided 2026-12-08: only the rider on the driver's active trip may read a location. Nearby-car search (geohash) is *(later phase)*, so `geohash` is also left out of the allowed keys until then. |
| `keys().hasOnly`, `affectedKeys().hasOnly` | The driver can't touch `activeTripId` (which would grant someone read access) or `isSimulated`. |
| `location is latlng` | Must be a real GeoPoint. |
| `updatedAt == request.time` | Forces `serverTimestamp()`, which also makes the throttle check trustworthy. |
| `request.time > updatedAt + 4 s` | Backstop for the 5 s client throttle (1 s of slack for network jitter). A modified client still can't write every 100 ms. Only applies when `location` changes, so the online toggle is never blocked. |
| `online == true \|\| activeTripId == null` | Going offline mid-trip would hide the car from the rider. |

### When the trip ends

`completeTrip` / cancels clear `activeTripId`. From then on `isActiveRider()` is false, and the rider's listener on this doc is expected to fail with `permission-denied`. The rider app should **detach the listener when the trip reaches `completed` or `cancelled`**, before the permission goes away, and treat a late `permission-denied` here as "trip over", not as an error screen.

---

## Rule Tests (Firestore emulator)

| # | Case | Expected |
|---|------|----------|
| 1 | Driver creates own doc, `activeTripId: null`, `isSimulated: false` | allowed |
| 2 | Driver creates another driver's doc | denied |
| 3 | Driver creates with `isSimulated: true` | denied |
| 4 | Driver updates `location` 5 s after the last write | allowed |
| 5 | Driver updates `location` 1 s after the last write | denied |
| 6 | Driver toggles `online` 1 s after the last write | allowed |
| 7 | Driver sets own `activeTripId` | denied |
| 8 | Driver goes offline with `activeTripId` set | denied |
| 9 | Rider of the active trip reads the doc | allowed |
| 10 | A different rider reads it | denied |
| 11 | Rider reads it after `activeTripId` is cleared | denied |
| 12 | Anyone lists the collection | denied |
| 13 | Client-supplied `updatedAt` (not server time) | denied |

---

## Related Notes

- [Driver_Locations_Model](Driver_Locations_Model.md)
- [Driver_Locations_Queries_And_Indexes](Driver_Locations_Queries_And_Indexes.md)
- [Trips_Security_Rules](../Trips/Trips_Security_Rules.md)
- [Users_Security_Rules](../Users/Users_Security_Rules.md)
- [Data Model](../Database_Overview.md)
