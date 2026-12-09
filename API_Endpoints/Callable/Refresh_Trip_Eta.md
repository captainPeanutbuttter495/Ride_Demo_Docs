---
title: "refreshTripEta"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, routes-api, eta]
---

# refreshTripEta

> **Decision #7, confirmed 2026-12-08:** `refreshTripEta` writes `trips.etaSeconds` ([[Backend]], [[Database_Overview|Data Model]]). `getRoute` stays a read-only preview.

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

## Request / Response

```ts
export interface RefreshTripEtaInput { tripId: string }

export interface RefreshTripEtaOutput {
  etaSeconds: number;
  etaUpdatedAt: string;   // ISO time
}
```

The app sends **no coordinates**. The origin is `driverLocations/{driverId}.location`, which the driver already writes. Two sources of position could disagree, and a client-sent origin could be faked.

---

## Throttle

| Layer | Rule |
|-------|------|
| Client (driver app) | Call at most every **30 s and** after ≥ **200 m** moved since the last call |
| Server | Reject if `now - trips.etaUpdatedAt < 20 s` → `resource-exhausted / eta_throttled` with `retryAfterSeconds` |

The server check uses the existing `etaUpdatedAt`, so no new field is needed. 20 s leaves slack under the 30 s client rule. At those rates a 20-minute ride costs at most ~40 Routes calls and ETA writes, matching the per-trip cost in [[Database_Overview|Data Model]].

---

## Behavior

1. `requireAuth`, validate.
2. Read the trip (`trip_not_found`). The caller must be `driverId` (`not_trip_participant`).
3. `status` must be `accepted` or `in_progress`; anything else → `illegal_transition` with `from: status`. `arrived` is rejected because the ETA there is 0, set by [[Update_Trip_Status]].
4. Throttle check on `etaUpdatedAt`.
5. Read `driverLocations/{driverId}.location`; destination = `pickup` (accepted) or `dropoff` (in_progress).
6. Routes API with field mask `routes.duration` only (cheapest). Failure → `routes_unavailable`, nothing written.
7. Write `etaSeconds`, `etaUpdatedAt`, `updatedAt`. **No transaction needed**: one doc, last write wins. Re-check that the status hasn't changed with a precondition update (`lastUpdateTime`), so a late ETA can't land after `completed`.

The ETA computation (steps 5–6) is the shared helper `computeEta(trip, driverLocation)`. [[Update_Trip_Status]] also calls it on accept and on start, so the first ETA appears right away.

---

## Outcomes

`200 { etaSeconds, etaUpdatedAt }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `not-found/trip_not_found` · `permission-denied/not_trip_participant` · `failed-precondition/illegal_transition` · `resource-exhausted/eta_throttled` · `unavailable/routes_unavailable`. See [[Error_Envelope]].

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

## Related Notes

- [[API_Endpoints/README|API Endpoints]]
- [[Get_Route]]
- [[Update_Trip_Status]]
- [[Driver_Locations_Model]]
- [[Trips_Model]]
- [[Backend]]
- [[Error_Envelope]]
