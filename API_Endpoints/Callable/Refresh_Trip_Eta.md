---
title: "refreshTripEta"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, routes-api, eta]
---

# refreshTripEta

> **Decision #7, confirmed 2026-12-08:** `refreshTripEta` writes `trips.etaSeconds` ([Backend](../../Tech_Stack/Backend.md), [Data Model](../../Database/Database_Overview.md)). `getRoute` stays a read-only preview.

The assigned driver's app calls it on its ETA throttle. The function recomputes the ETA from the driver's last known location with the Routes API and writes `etaSeconds` on the trip. The rider sees the update through the trip listener.

*(planned)*

---

## Summary

| | |
|---|---|
| Type | Callable (`onCall`) |
| Called by | The trip's assigned driver (driver app ETA throttle) |
| Secrets | `ROUTES_API_KEY` |
| Writes | `trips/{tripId}.etaSeconds`, `etaUpdatedAt`, `updatedAt` |
| External | Routes API `computeRoutes` (duration only) |
| Allowed while | `accepted` (driver → pickup) or `in_progress` (driver → dropoff) |

---

## Caller and Auth Check

| Check | Failure |
|-------|---------|
| Signed in | `unauthenticated / not_signed_in` |
| Trip exists | `not-found / trip_not_found` |
| Caller is the trip's `driverId` (the rider can't trigger a Routes call) | `permission-denied / not_trip_participant` |

---

## Request / Response

```ts
export interface RefreshTripEtaInput { tripId: string }

export interface RefreshTripEtaOutput {
  etaSeconds: number;
  etaUpdatedAt: string;   // ISO time
}
```

The app sends **no coordinates**. The origin is `driverLocations/{driverId}.location`, which the driver already writes. Two sources of position could disagree, and a client-sent origin could be faked.

## Validation

- `tripId`: non-empty string, ≤ 128 chars. Any other field is stripped.

---

## Throttle

| Layer | Rule |
|-------|------|
| Client (driver app) | Call at most every **30 s and** after ≥ **200 m** moved since the last call. **Exception:** while `etaSeconds` is `null` on an `accepted` / `in_progress` trip (the Routes call failed on accept or start), call right away; the 20 s server minimum still applies (default set 2026-12-08). |
| Server | Reject if `now - trips.etaUpdatedAt < 20 s` → `resource-exhausted / eta_throttled` with `retryAfterSeconds` |

The server check uses the existing `etaUpdatedAt`, so no new field is needed. 20 s leaves slack under the 30 s client rule. At those rates a 20-minute ride costs at most ~40 Routes calls and ETA writes, matching the per-trip cost in [Data Model](../../Database/Database_Overview.md).

---

## Behavior

1. `requireAuth`, validate.
2. Read the trip (`trip_not_found`). The caller must be `driverId` (`not_trip_participant`).
3. `status` must be `accepted` or `in_progress`; anything else → `failed-precondition / eta_not_available` with `cause: 'trip_status'` and `status`. This is not a transition, so it doesn't use `illegal_transition`. `arrived` is rejected because the ETA there is 0, set by [Update_Trip_Status](Update_Trip_Status.md).
4. Throttle check on `etaUpdatedAt`.
5. Read `driverLocations/{driverId}.location`. If the doc or its location is missing → `eta_not_available` with `cause: 'driver_location_missing'`; if `updatedAt` is older than 60 s → `cause: 'driver_location_stale'`. Nothing is written in either case (default set 2026-12-08). Destination = `pickup` (accepted) or `dropoff` (in_progress).
6. Routes API with field mask `routes.duration` only (cheapest). Failure → `routes_unavailable`, nothing written.
7. Write `etaSeconds`, `etaUpdatedAt`, `updatedAt`. **No transaction needed**: one doc, last write wins. Re-check that the status hasn't changed with a precondition update (`lastUpdateTime`), so a late ETA can't land after `completed`.

The ETA computation (steps 5–6) is the shared helper `computeEta(trip, driverLocation)`. [Update_Trip_Status](Update_Trip_Status.md) also calls it on accept and on start, so the first ETA appears right away.

---

## Outcomes

`200 { etaSeconds, etaUpdatedAt }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `not-found/trip_not_found` · `permission-denied/not_trip_participant` · `failed-precondition/eta_not_available` · `resource-exhausted/eta_throttled` · `unavailable/routes_unavailable`. See [Error_Envelope](../Error_Envelope.md).

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant D as Driver app
    participant Fn as refreshTripEta
    participant DB as Firestore
    participant G as Routes API
    participant R as Rider app
    Note over D: every 30 s AND 200 m moved
    D->>Fn: { tripId }
    Fn->>DB: read trip + driverLocations/{driverId}
    Fn->>Fn: driver? accepted/in_progress? etaUpdatedAt ≥ 20 s ago?
    Fn->>G: computeRoutes (routes.duration)
    G-->>Fn: duration
    Fn->>DB: etaSeconds, etaUpdatedAt
    Fn-->>D: { etaSeconds }
    DB-)R: trip listener: new ETA, countdown restarts
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid / dashed arrow | Call / response |
| Open arrow | Realtime listener update |
| Note | Client-side throttle |

---

## Why Not the Alternatives

| Option | Why not |
|--------|---------|
| A. `getRoute` writes the ETA when given a `tripId` | Mixes a read-only preview with a permission-checked write |
| Firestore trigger on `driverLocations` writes | One Routes API call per location ping (~240 per trip) unless the throttle is rebuilt on the server |
| The app computes and writes the ETA | Needs the Routes key in the app, and the rules deny client writes to `trips` |

---

## Example

```json
// request (driver app, 30 s and 200 m after the last call)
{ "tripId": "Tq7vB2nXc9" }
// response
{ "etaSeconds": 420, "etaUpdatedAt": "2026-12-10T18:14:02Z" }
// called again 10 s later
{ "code": "resource-exhausted", "message": "ETA was refreshed recently.",
  "details": { "reason": "eta_throttled", "retryAfterSeconds": 10 } }
```

---

## Talking Points

- "Why a function and not a trigger on location writes?" A trigger would run a paid Routes call on every location ping. The client throttle plus a server minimum keeps it to about 40 calls a ride.
- "Why doesn't the app send its own position?" The server already has it in `driverLocations`, and a client-sent origin could be faked to show a misleading ETA.
- "Why only the driver?" Each call costs money. The rider watches the ETA through the trip listener instead.

---

## Related Notes

- [API Endpoints](../README.md)
- [Get_Route](Get_Route.md)
- [Update_Trip_Status](Update_Trip_Status.md)
- [Driver_Locations_Model](../../Database/Driver_Locations/Driver_Locations_Model.md)
- [Trips_Model](../../Database/Trips/Trips_Model.md)
- [Backend](../../Tech_Stack/Backend.md)
- [Error_Envelope](../Error_Envelope.md)
