---
title: "Users Model"
updated: 2026-12-08
status: draft
tags: [database, firestore, users]
---

# Users Model

One document per signed-in person. Sign-in is **Firebase anonymous auth** (no email or password), so the document ID is the anonymous `uid`. The doc holds the role picked on the Role Select screen and two server-owned pointers.

*(planned)*

---

## Path and Document ID

| | |
|---|---|
| Path | `users/{uid}` |
| Doc ID | `request.auth.uid` (anonymous Auth uid) |
| Created | On the Role Select screen, right after `signInAnonymously()` |
| Lifetime | Lives as long as the anonymous account. Uninstalling the app loses the uid, so a reinstall creates a new user. |

---

## Fields

| Field | Type | Required | Written by | Notes |
|-------|------|----------|------------|-------|
| `role` | `'rider' \| 'driver'` | yes | client | Set on Role Select. May be changed later (one phone can demo both roles), but not while `activeTripId` is set. |
| `displayName` | string | yes | client | Generated, e.g. `"Rider 4F2A"` (last 4 chars of uid). Shown on the other party's screen. Max 40 chars. |
| `activeTripId` | string \| null | yes | functions only | The trip in progress, or `null`. Set by `requestRide` (rider) and `updateTripStatus` on accept (driver); cleared by `completeTrip`, cancels, `cancelStaleRequests` and `stripeWebhook` (declined card while `searching`). |
| `stripeCustomerId` | string \| null | yes | functions only | Stripe `cus_...` created on the first `requestRide`. Not secret, but only the server uses it. |
| `createdAt` | timestamp | yes | client | `serverTimestamp()` |
| `updatedAt` | timestamp | yes | client / functions | `serverTimestamp()` on every write |

TypeScript (shared by `src/` and `functions/`):

```ts
export type Role = 'rider' | 'driver';

export interface UserDoc {
  role: Role;
  displayName: string;
  activeTripId: string | null;
  stripeCustomerId: string | null;
  createdAt: Timestamp;
  updatedAt: Timestamp;
}
```

---

## Example Document

`users/k3Jd8sQ2xYb9LmN4F2A`

```json
{
  "role": "rider",
  "displayName": "Rider 4F2A",
  "activeTripId": "Tq7vB2nXc9",
  "stripeCustomerId": "cus_R1a2B3c4D5",
  "createdAt": "2026-12-10T18:02:11Z",
  "updatedAt": "2026-12-10T18:05:40Z"
}
```

---

## Relationships

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    USERS ||--o{ TRIPS : "requests (riderId)"
    USERS |o--o{ TRIPS : "drives (driverId)"
    USERS ||--o| DRIVER_LOCATIONS : "publishes (doc id = uid)"
    USERS |o--o| TRIPS : "activeTripId"

    USERS {
        string uid PK "anonymous Auth uid"
        string role "rider | driver"
        string displayName "generated"
        string activeTripId FK "ref trips, functions only"
        string stripeCustomerId "functions only"
        timestamp createdAt "server timestamp"
        timestamp updatedAt "server timestamp"
    }
```

### Legend

| Notation | Meaning |
|----------|---------|
| `PK` | Document ID |
| `FK` | Stored reference (a doc ID in a string). Not enforced by Firestore. |
| `\|\|--o{` | A user has zero or many trips as rider |
| `\|o--o{` | A user has zero or many trips as driver; a trip has zero or one driver |
| `\|\|--o\|` | The app only creates a `driverLocations` doc for drivers (the rules check ownership, not role) |

All *(planned)*.

---

## Who Writes, Who Reads

| Actor | Read | Write |
|-------|------|-------|
| The user (own doc) | yes | create; update `role`, `displayName`, `updatedAt` only |
| Any other user | no | no |
| Cloud Functions (Admin SDK) | yes | any field |

The other party's display name reaches the rider or driver through the **trip**: `riderName` and `driverName` are copied onto it (see [Trips_Model](../Trips/Trips_Model.md)), not by reading someone else's user doc.

---

## Talking Points

- Anonymous auth still gives a real, stable uid, so rules like `request.auth.uid == uid` work exactly as with email sign-in. Upgrading later is `linkWithCredential()`, which keeps the uid.
- `activeTripId` lets the app restore the right screen after a restart with one doc read, instead of querying trips.
- The client can't set `activeTripId`; otherwise a user could point it at someone else's trip.

---

## Related Notes

- [Users_Security_Rules](Users_Security_Rules.md)
- [Users_Queries_And_Indexes](Users_Queries_And_Indexes.md)
- [Data Model](../Database_Overview.md)
- [Trips_Model](../Trips/Trips_Model.md)
- [Driver_Locations_Model](../Driver_Locations/Driver_Locations_Model.md)
