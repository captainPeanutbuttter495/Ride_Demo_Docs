---
title: "Phase 3: Route Preview"
updated: 2026-12-09
status: draft
tags: [tickets, phase-3, routes, fare, callable]
---

# Phase 3: Route Preview

**Goal: the rider taps a destination and sees the route drawn on the map with a distance, a time and a fare.** This phase also builds the shared logic and the callable scaffolding that every later endpoint reuses.

*(planned)* · Tier: **Core** · Needs: [Phase_02_Map_And_Location](../Phase_02_Map_And_Location/Phase_02_Map_And_Location.md) · Next: [Phase_04_Trip_Lifecycle](../Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md)

---

## Scope

**In:** `src/lib`, error envelope, auth and validation helpers, `getRoute`, the rider preview UI.

**Out:** creating a trip (Phase 4). `getRoute` writes nothing.

---

## Checklist

### Shared logic (`src/lib`, pure TypeScript)
- [ ] `tripStateMachine`: `TRIP_STATUSES`, `canTransition`, `nextActions`, with Jest tests.
- [ ] `throttle`: `shouldSendLocation`, `shouldRefreshEta`, `distanceMeters`, with the test cases from [Testing](../../Tech_Stack/Testing.md).
- [ ] `fare`: `computeFare` and `formatCents`, with tests for the minimum and rounding.
- [ ] `apiTypes` and the zod schemas for request shapes.
- [ ] The prebuild copy puts all of it in `functions/src/shared/`. *Done when a function imports `computeFare`.*

### Callable scaffolding
- [ ] `functions/src/lib/errors.ts` with `fail(code, reason, message, extras?)` and the `ApiErrorReason` list.
- [ ] `requireAuth(request)` and a zod `parse` helper that returns a `fields` map on failure.
- [ ] `src/services/api.ts`: one typed wrapper per callable.
- [ ] `src/services/apiErrors.ts`: envelope reason to UI message.

### `getRoute`
- [ ] Routes API enabled; `ROUTES_API_KEY` in `functions/.secret.local` and declared with `defineSecret`.
- [ ] `routesClient` wrapping `computeRoutes` with the field mask.
- [ ] `getRoute` callable: auth, validation (ranges, more than about 20 m apart), route, fare.
- [ ] Routes failures wrapped as `routes_unavailable`.
- [ ] Functions test with the Routes client mocked.

### Rider preview
- [ ] Rider Home: tap or long-press to set the destination; pickup is the current position.
- [ ] On-device reverse geocoding for both addresses, falling back to `"lat, lng"` text.
- [ ] Polyline decoded and drawn; map fits the route.
- [ ] Fare, distance and time shown, with loading and error states.

---

## Definition of Done

- On the phone, tapping a destination draws the route and shows a fare that matches `computeFare`.
- An unauthenticated or invalid call returns the documented envelope.
- All `src/lib` tests and the `getRoute` test pass.

---

## Docs To Follow

- [Get_Route](../../API_Endpoints/Callable/Get_Route.md) · [API_Conventions](../../API_Endpoints/API_Conventions.md) · [Error_Envelope](../../API_Endpoints/Error_Envelope.md)
- [05-Code](../../Architecture/05-Code.md) (module signatures, fare formula, throttle rules)
- [04-Component-Functions](../../Architecture/04-Component-Functions.md) · [Trips_State_Machine](../../Database/Trips/Trips_State_Machine.md)
- [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md)

---

## Talking Points

- The Routes key is billable, so it lives only on the server. The app never calls Routes.
- The fare is one pure function shared by app and server, so the preview and the charge can't disagree.
- One check order for every endpoint: auth, validation, existence, who, state, payment, then external calls.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_02_Map_And_Location](../Phase_02_Map_And_Location/Phase_02_Map_And_Location.md)
- [Phase_04_Trip_Lifecycle](../Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md)
