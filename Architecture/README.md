# Architecture

Architecture documentation for RideDemo: C4 model diagrams covering the mobile app (`Expo_GPS`) and its Firebase backend (Cloud Functions, Firestore, Auth).

> **Target architecture: not built yet (2026-12-08).** These diagrams describe the design the app will be built to. Each one is updated as pieces get built.

---

## C4 Diagrams

The notes follow the [C4 model](https://c4model.com/) (Context, Containers, Components, Code) by Simon Brown.

| Level | File | Description |
|-------|------|-------------|
| — | [[00-C4-Overview]] | Index: hierarchy, palette, key decisions |
| **1** | [[01-SystemContext]] | RideDemo, its two users, and the external systems it depends on |
| **2** | `02-Container` *(next)* | Mobile app, Cloud Functions, Firestore, Firebase Auth, Secret Manager |
| **3a** | `03-Component-App` *(next)* | Expo Router screens, feature modules, hooks, services, pure logic |
| **3b** | `04-Component-Functions` *(next)* | `getRoute`, `requestRide`, `refreshTripEta`, `updateTripStatus`, `completeTrip`, `stripeWebhook`, `cancelStaleRequests` |
| **4** | `05-Code` *(next)* | Entity-level data summary, throttle rule, fare formula, transition check |
| **Dyn** | `06-Dynamic-Diagrams` *(next)* | Request, accept, live location + ETA, complete + capture, cancel |

There is no Level 0 (System Landscape): RideDemo is a single system with no wider ecosystem to show.

All diagrams use **Mermaid**, which renders natively in Obsidian.

---

## Related Notes

- [[Tech_Stack/README|Tech Stack]]
- [[Database_Overview|Data Model]]
- [[Trips_State_Machine]]
- [[API_Endpoints/README|API Endpoints]]
