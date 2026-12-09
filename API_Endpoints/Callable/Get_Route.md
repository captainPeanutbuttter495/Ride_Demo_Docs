---
title: "getRoute"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, callable, routes-api]
---

# getRoute

A read-only preview: the route, duration, distance and fare estimate between two points. The rider calls it after tapping a destination, before a trip exists. It **writes nothing**.

*(planned)*

---

## Summary

| | |
|---|---|
| Type | Callable (`onCall`) |
| Called by | Rider (destination preview). Driver: optional, for a preview of the route to pickup. |
| Secrets | `ROUTES_API_KEY` |
| Writes | None |
| External | Google Routes API `computeRoutes` |

---

## Caller and Auth Check

- Signed in (any role). No trip check, because there is no trip yet.
- Abuse limit: none for the demo. Each call costs a Routes API request; App Check is the release-time guard (decided 2026-12-08: off for the demo, on before the Play Store release).

---

## Request / Response

```ts
export interface GetRouteInput {
  origin: { lat: number; lng: number };
  destination: { lat: number; lng: number };
}

export interface GetRouteOutput {
  route: RouteSummary;          // { polyline, distanceMeters, durationSeconds }
  fare: { estimateCents: number; currency: 'usd' };
}
```

## Validation

- `lat` ∈ [-90, 90], `lng` ∈ [-180, 180], all finite numbers.
- Origin ≠ destination (more than ~20 m apart), otherwise `invalid-argument / validation_error`.

---

## Behavior

1. `POST https://routes.googleapis.com/directions/v2:computeRoutes` with `travelMode: DRIVE` and field mask `routes.duration,routes.distanceMeters,routes.polyline.encodedPolyline` ([External_Services](../../Tech_Stack/External_Services.md)).
2. No route returned, or the request fails → `routes_unavailable`.
3. `fare.estimateCents = computeFare(distanceMeters, durationSeconds)`: the shared pure function, the same one `requestRide` uses. Formula (decided 2026-12-08, [05-Code](../../Architecture/05-Code.md)): `max(600, 250 + 120 × km + 30 × min)`, in integer USD cents.

The polyline is Google's encoded polyline. The app decodes it to draw the route.

---

## Outcomes

`200 { route, fare }` · `unauthenticated/not_signed_in` · `invalid-argument/validation_error` · `unavailable/routes_unavailable`. See [Error_Envelope](../Error_Envelope.md).

---

## Sequence

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
sequenceDiagram
    participant App as Rider app
    participant Fn as getRoute
    participant G as Routes API
    App->>Fn: { origin, destination }
    Fn->>Fn: requireAuth, validate
    Fn->>G: computeRoutes (field mask)
    G-->>Fn: duration, distanceMeters, encodedPolyline
    Fn->>Fn: computeFare()
    Fn-->>App: { route, fare.estimateCents }
```

### Legend

| Element | Meaning |
|---------|---------|
| Solid arrow | Request |
| Dashed arrow | Response |
| Self-arrow | Work inside the function |

---

## Example

```json
// request
{ "origin": { "lat": 34.2410, "lng": -118.5290 }, "destination": { "lat": 34.2165, "lng": -118.5540 } }
// response
{ "route": { "polyline": "a~l~Fjk~uOwHJy@P...", "distanceMeters": 4820, "durationSeconds": 660 },
  "fare": { "estimateCents": 1158, "currency": "usd" } }
```

---

## Talking Points

- **Why no side effects?** It's called on every destination tap. If it also wrote the ETA (the rejected option A of decision #7), a preview call would need a trip and a permission check. Keeping it pure means it can be retried and cached freely.
- The estimate shown here is not trusted later: `requestRide` recomputes the route and fare on the server.

---

## Related Notes

- [API Endpoints](../README.md)
- [Request_Ride](Request_Ride.md)
- [Refresh_Trip_Eta](Refresh_Trip_Eta.md)
- [External_Services](../../Tech_Stack/External_Services.md)
- [Error_Envelope](../Error_Envelope.md)
