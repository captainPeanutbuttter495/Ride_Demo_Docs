---
title: "Database"
updated: 2026-12-08
status: draft
tags: [tech-stack, database, firestore]
---

# Database

**Cloud Firestore**, a NoSQL document database with realtime listeners. The full data model (fields, indexes, security rules, state machine) lives in [Data Model](../Database/Database_Overview.md); this note covers **why Firestore** and how it behaves.

---

## Why Firestore

| Need | How Firestore covers it |
|------|-------------------------|
| Rider sees the trip status change instantly | `onSnapshot` listeners push changes to the app, with no polling and no WebSocket server to run |
| Rider sees the driver marker move | The driver writes `driverLocations/{driverId}` and the rider listens to that one document |
| Flaky mobile networks | Offline cache; writes queue and sync when the connection returns |
| Per-user access control without a custom API | Security rules check `request.auth.uid` against document fields |
| No server to run | Fully managed, in the same project as Auth and Functions |

### Alternatives considered

| Option | Why not (for this project) |
|--------|----------------------------|
| **Firebase Realtime Database** | Billed by bandwidth and storage, not per operation, so it is cheaper for very frequent location pings. Its rules and queries are weaker. A good talking point for scaling `driverLocations` later. |
| **PostgreSQL (Supabase, Cloud SQL)** + PostGIS | Real geo queries and relational integrity, but realtime needs extra setup and I'd run or pay for a server. A real rideshare backend likely ends up here or similar. |

---

## Collections (outline)

| Collection | One document per | Written by | Read by |
|------------|------------------|------------|---------|
| `users` | signed-in user (anonymous uid) | the user (role, name) | the user |
| `trips` | ride request | Cloud Functions only (status, fare, payment, ETA, `requestExpiresAt` = created + 2 min) | the trip's rider and driver; drivers see a `searching` trip only once `payment.status` is `requires_capture` (card authorized) |
| `trips/{id}/statusHistory` | status change (audit trail) | Cloud Functions only | the trip's rider and driver |
| `driverLocations` | online driver | that driver only (position); Cloud Functions only (`activeTripId`) | only the rider on that driver's active trip (`activeTripId`) |
| `stripeEvents` | Stripe webhook event (`evt_...` id) | `stripeWebhook` only; test-mode events only, expired by a TTL policy | nobody from the app |

**Two layers of throttling on location writes:** the app writes when **(at least 5 s *and* at least 20 m) *or* at least 30 s** have passed since the last write, and the security rules reject a write less than 4 s after the previous one. The 30 s **heartbeat** (decided 2026-12-08) keeps a parked driver inside the 60 s freshness rule below. The rules are a backstop in case a buggy or modified client floods writes.

**Stale drivers (decided 2026-12-08):** a driver whose `driverLocations.updatedAt` is older than **60 s** counts as offline. This is a read-side rule: readers ignore stale documents, and no cleanup function deletes them. That saves a scheduled function and its writes; the cost is stale documents left in the collection, which is fine at demo scale.

Details: [Data Model](../Database/Database_Overview.md) and [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md).

---

## Cost model (why throttling matters)

Firestore bills **per document read, write and delete**, plus storage.

- A driver writing location **every second** for a 20-minute trip = **1,200 writes**, and every rider listening gets a **read** for each one.
- Throttled to **(5 s *and* 20 m) *or* a 30 s heartbeat** = at most about **240 writes** while moving; when stopped, it drops to the heartbeat's **2 writes per minute**. A driver parked for the whole 20 minutes writes about 40 times.
- An online driver waiting for requests (parked) costs about **120 writes per hour** from heartbeats alone. That is the price of knowing who is really online.
- The same logic applies to ETA: every recalculation is a paid Routes API call. Recalculate on a timer *and* only when the driver has moved meaningfully.

The throttle is a pure function in `lib/` and is unit tested (see [Testing](Testing.md)).

---

## Geo queries *(later phase, out of scope for the demo)*

Firestore has no native "drivers within 3 km" query. The usual fix is **geohashes** (`geofire-common`): store a geohash string, then query a few prefix ranges. **Decided 2026-12-08: out of scope for the demo.** The demo has one driver (my phone, with a friend's phone as the rider; later a simulated driver), so a `searching` trip is shown to every online driver once its card is authorized (`payment.status: 'requires_capture'`). There is no geohash field in the model or the rules for now; it is a documented next step for the Play Store app.

---

## Talking points

- Realtime listeners vs polling: both battery and cost.
- Why the client can't write `trips.status`: rules deny it, so only the function (Admin SDK) can.
- Time *and* distance throttling, with the numbers above.

---

## Related Notes

- [Tech Stack](README.md)
- [Backend](Backend.md)
- [Testing](Testing.md)
- [Data Model](../Database/Database_Overview.md)
