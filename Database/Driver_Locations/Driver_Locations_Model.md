---
title: "Driver Locations Model"
updated: 2026-12-08
status: draft
tags: [database, firestore, driver-locations, location]
---

# Driver Locations Model

One document per driver holding their **latest** GPS position. The driver app overwrites it (it never appends), throttled on time **and** distance. The rider on that driver's trip listens to it to move the car marker. This is the most-written data in the app, which is why it is kept out of `users` and `trips`.

*(planned)*

---

## Path and Document ID

| | |
|---|---|
| Path | `driverLocations/{driverUid}` |
| Doc ID | The driver's uid, so rules can compare it to `request.auth.uid` and nobody needs a query to find it |
| Created | The first time the driver goes online |
| Lifetime | Overwritten in place. Never a history of points (that would be a write *and* storage cost per ping). |

---

## Fields

| Field | Type | Required | Written by | Notes |
|-------|------|----------|------------|-------|
| `online` | boolean | yes | driver | Driver Home toggle. Can't go offline during a trip. Treated as offline if `updatedAt` is more than 60 s old. |
| `location` | GeoPoint | yes | driver | From `expo-location` |
| `heading` | number \| null | yes | driver | Degrees 0 to 360, rotates the car marker. `null` when unknown. |
| `speedMps` | number \| null | yes | driver | Metres per second, may be `null` |
| `accuracyM` | number \| null | yes | driver | GPS accuracy radius. Points worse than ~50 m are dropped before writing. The 30 s heartbeat is still sent when the latest fix was dropped: it rewrites the last good location with a fresh `updatedAt`, so a driver indoors doesn't go offline. |
| `geohash` | string | no | driver | *(later phase)*, for "drivers near me" with `geofire-common`. The app doesn't write it and the rules don't allow it yet; out of scope for the demo. |
| `activeTripId` | string \| null | yes | functions only | Set on accept, cleared on complete/cancel. **Decides who may read this doc.** |
| `isSimulated` | boolean | yes | functions only | `true` for the demo driver moved by `simulateDriver` *(later phase)* |
| `updatedAt` | timestamp | yes | driver | Server timestamp. Riders show "last updated Xs ago"; also the rules throttle backstop. |

```ts
export interface DriverLocationDoc {
  online: boolean;
  location: GeoPoint;
  heading: number | null;
  speedMps: number | null;
  accuracyM: number | null;
  // geohash?: string;   // later phase
  activeTripId: string | null;
  isSimulated: boolean;
  updatedAt: Timestamp;
}
```

---

## Example Document

`driverLocations/Zp0aW1eR5tY6uI7oP8C1`

```json
{
  "online": true,
  "location": { "latitude": 34.2302, "longitude": -118.5391 },
  "heading": 212,
  "speedMps": 11.4,
  "accuracyM": 6,
  "activeTripId": "Tq7vB2nXc9",
  "isSimulated": false,
  "updatedAt": "2026-12-10T18:14:07Z"
}
```

---

## Throttling (client side)

The driver app writes when **(at least 5 s *and* at least 20 m since the last write) *or* at least 30 s since the last write** (pure function `shouldSendLocation()` in `src/lib/throttle.ts`, unit tested). The 30 s part is a heartbeat, decided 2026-12-08:

| Condition | Value | Why |
|-----------|-------|-----|
| Time since last write | ≥ 5 s | Caps writes at 12/min even at highway speed |
| Distance since last write | ≥ 20 m | No movement writes while stopped at a light |
| Heartbeat: time since last write | ≥ 30 s, even without moving | Keeps a parked online driver inside the 60 s offline rule. About 2 writes a minute while idle. |

Result: about **240 writes per 20-minute trip instead of 1,200** (numbers from [Database](../../Tech_Stack/Database.md)). The heartbeat guarantees at least 40 writes per 20 minutes, which is already covered by the moving estimate. An idle online driver costs about 120 writes an hour. The security rules add a server-side backstop (≥ 4 s) in case a client ignores the throttle; see [Driver_Locations_Security_Rules](Driver_Locations_Security_Rules.md).

---

## Relationships

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    USERS ||--o| DRIVER_LOCATIONS : "publishes (doc id = uid)"
    DRIVER_LOCATIONS |o--o| TRIPS : "activeTripId"

    DRIVER_LOCATIONS {
        string driverUid PK "doc id = driver uid"
        boolean online "toggle"
        geopoint location "lat, lng"
        number heading "degrees"
        number speedMps "m/s"
        number accuracyM "metres"
        string geohash "later phase, not in rules yet"
        string activeTripId FK "ref trips, functions only"
        boolean isSimulated "functions only"
        timestamp updatedAt "server timestamp"
    }
```

### Legend

| Notation | Meaning |
|----------|---------|
| `\|\|--o\|` | A user has zero or one location doc. The app only creates it for drivers, and the server-side accept check requires role `driver`. The rules check ownership, not role: a role check would cost a `get()` on every 5 s write. |
| `\|o--o\|` | A driver is on zero or one trip at a time |
| `FK` | Stored reference, not enforced by Firestore |

All *(planned)*.

---

## Who Writes, Who Reads

| Actor | Read | Write |
|-------|------|-------|
| The driver (own doc) | yes | position fields, `online`, `updatedAt` |
| The rider on the driver's active trip | yes | no |
| Other riders, other drivers | no | no |
| Cloud Functions | yes | `activeTripId`, `isSimulated`, and the simulated driver's position *(later phase)* |

---

## Talking Points

- **Why not on the `users` doc?** Every location write would wake every listener of the user doc and push its other fields too. A separate doc isolates the high-frequency data.
- **Why not on the `trips` doc?** Same reason, plus the trip has two listeners and rare changes; mixing in a write every 5 s would multiply reads on data that hasn't changed.
- **Why overwrite instead of append?** The rider only needs the latest point. A full breadcrumb trail would be a write *and* storage per point. Keeping a trail (e.g. for disputes) is a **Known gap, to settle before a Play Store submission** (not built for the demo; see [Data Model](../Database_Overview.md)).
- **Stale drivers (decided 2026-12-08):** if the app is killed while online, `online` stays `true`. A driver whose `updatedAt` is more than **60 s** old is treated as offline. This is a read-side rule only, applied by the rider's screen and by the server-side accept check in `updateTripStatus`. There is no scheduled cleanup function.
- **Realtime Database alternative:** bills by bandwidth rather than per write, so it is cheaper for very frequent pings (see [Database](../../Tech_Stack/Database.md)).

---

## Related Notes

- [Driver_Locations_Security_Rules](Driver_Locations_Security_Rules.md)
- [Driver_Locations_Queries_And_Indexes](Driver_Locations_Queries_And_Indexes.md)
- [Trips_Model](../Trips/Trips_Model.md)
- [Users_Model](../Users/Users_Model.md)
- [Data Model](../Database_Overview.md)
- [Database](../../Tech_Stack/Database.md)
