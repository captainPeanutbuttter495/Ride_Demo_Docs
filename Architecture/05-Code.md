# C4 Model - Level 4: Code

> **Target architecture: not built yet (2026-12-08).**

The code-level pieces worth knowing line by line: how the collections relate, and the three pure-logic modules that both the app and the functions rely on. The field-level schema is in [Data Model](../Database/Database_Overview.md), and the trip state machine is drawn once in [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md). Neither is repeated here.

## Entity Summary

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    USERS ||--o{ TRIPS : "rides (riderId)"
    USERS |o--o{ TRIPS : "drives (driverId)"
    USERS ||--o| DRIVER_LOCATIONS : "publishes (doc id = uid)"
    TRIPS ||--|{ STATUS_HISTORY : "subcollection"
    TRIPS ||--o{ STRIPE_EVENTS : "payment events"
    DRIVER_LOCATIONS |o--o| TRIPS : "activeTripId"
```

### Legend

- `||--o{` one to zero-or-many · `|o--o{` zero-or-one to zero-or-many · `||--o|` one to zero-or-one · `||--|{` one to one-or-many
- Entity level only. Fields, writers and readers: [Data Model](../Database/Database_Overview.md)

## Pure Logic Modules

These live in `src/lib/` in the app; the functions use a generated copy in `functions/src/shared/` (see below). They have no React, Expo or Firebase imports, so plain Jest tests them ([Testing](../Tech_Stack/Testing.md)).

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
classDiagram
    class tripStateMachine {
        +TRIP_STATUSES string[]
        +canTransition(from, to) boolean
        +nextActions(status, role) Action[]
    }
    class throttle {
        +shouldSendLocation(last, next, nowMs) boolean
        +shouldRefreshEta(last, next, nowMs) boolean
        +distanceMeters(a, b) number
    }
    class fare {
        +computeFare(distanceMeters, durationSeconds) Cents
        +formatCents(cents, currency) string
    }
    class locationStream {
        <<service, app only>>
    }
    class completeTrip {
        <<function>>
    }
    class updateTripStatus {
        <<function>>
    }
    class requestRide_getRoute {
        <<functions>>
    }
    locationStream ..> throttle : uses
    updateTripStatus ..> tripStateMachine : uses
    completeTrip ..> tripStateMachine : uses
    requestRide_getRoute ..> fare : uses
```

### Legend

- Each box is a module (`classDiagram` is used for its shape, not for classes)
- `..>` = "imports"
- `<<function>>` = a Cloud Function from [04-Component-Functions](04-Component-Functions.md)

### `tripStateMachine`

- The statuses and every allowed transition (including who may trigger it) are defined in [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md).
- `canTransition(from, to)` is the server's state gate in `updateTripStatus` and `completeTrip`. *Who* may trigger a transition (role, being the trip's rider or driver) is checked separately in each function, before the state check. `nextActions` is how the app decides which buttons to show, so the UI and the server can never disagree.

### `throttle`

| Function | Rule | Why |
|----------|------|-----|
| `shouldSendLocation` | (at least **5 s** **and** at least **20 m** moved) **or** at least **30 s** since the last write | About 240 writes per 20-min trip instead of 1,200. A parked online driver sends one heartbeat every 30 s |
| `shouldRefreshEta` | at least **30 s** **and** at least **200 m** since the last refresh | Each refresh is a billed Routes API call. The server also enforces a 20 s minimum |
| `distanceMeters` | Haversine distance between two coordinates | Pure math, easy to test with known city pairs |

Using **and** for the movement rule is deliberate: time alone wastes writes while parked; distance alone floods writes at highway speed. The 30 s **heartbeat** is the one exception (decided 2026-12-08): without it, a parked driver's location would look stale. A driver whose location is older than **60 s** counts as offline and can't accept.

### `fare` (decided 2026-12-08)

```
estimateCents = max(MINIMUM, BASE + PER_KM × km + PER_MIN × minutes), rounded to whole cents
BASE = 250   PER_KM = 120   PER_MIN = 30   MINIMUM = 600   (all in cents, USD)
```

- Integer cents everywhere (no floating-point money). Matches Stripe's `amount`.
- **Upfront pricing** (#11): `finalCents = estimateCents`, so the capture never exceeds the authorized hold.
- Example: 8 km, 15 min → 250 + 960 + 450 = **1,660 cents ($16.60)**.

### Sharing logic between the app and the functions (decided 2026-12-08)

`functions/` is a separate Node package, so it can't import the app's files directly. The shared code is one folder of pure TypeScript, **copied** into the functions package by a small prebuild script. There is no npm workspace.

| | Path | Notes |
|---|------|-------|
| **Source (edit here)** | `src/lib/` (in the app) | The only copy anyone edits |
| **Copy (generated)** | `functions/src/shared/` | Written by the prebuild script before `tsc` runs in `functions/`; functions import from here |
| Not this | `functions/lib/` | That is the TypeScript **build output** of the functions package |

Why a copy step rather than a workspace: a workspace changes how Metro (the app bundler) and the Firebase deploy resolve packages, which is setup I'd have to debug and explain. A copy keeps both packages standard. The tradeoff is that someone could edit the copy by mistake, so the copied files are generated and never edited by hand.

## Related Notes

- [03-Component-App](03-Component-App.md) · [04-Component-Functions](04-Component-Functions.md) (zoom out)
- [Data Model](../Database/Database_Overview.md)
- [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md)
- [Testing](../Tech_Stack/Testing.md)
- [Get_Route](../API_Endpoints/Callable/Get_Route.md) (uses `computeFare`)
