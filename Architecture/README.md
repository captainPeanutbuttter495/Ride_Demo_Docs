# Architecture

Architecture documentation for RideDemo: C4 model diagrams covering the mobile app (`Expo_GPS`) and its Firebase backend (Cloud Functions, Firestore, Auth).

> **Target architecture: not built yet (2026-12-08).** These diagrams describe the design the app will be built to. Each one is updated as pieces get built.

---

## C4 Diagrams

The notes follow the [C4 model](https://c4model.com/) (Context, Containers, Components, Code) by Simon Brown.

| Level | File | Description |
|-------|------|-------------|
| — | [00-C4-Overview](00-C4-Overview.md) | Index: hierarchy, palette, key decisions |
| **1** | [01-SystemContext](01-SystemContext.md) | RideDemo, its two users, and the external systems it depends on |
| **2** | [02-Container](02-Container.md) | Mobile app, Cloud Functions, Firestore, Firebase Auth, Secret Manager |
| **3a** | [03-Component-App](03-Component-App.md) | Expo Router screens, feature modules, hooks, services, pure logic |
| **3b** | [04-Component-Functions](04-Component-Functions.md) | `getRoute`, `requestRide`, `refreshTripEta`, `updateTripStatus`, `completeTrip`, `stripeWebhook`, `cancelStaleRequests`, `simulateDriver` *(later phase)* |
| **4** | [05-Code](05-Code.md) | Entity-level data summary, throttle rule, fare formula, transition check |
| **Dyn** | [06-Dynamic-Diagrams](06-Dynamic-Diagrams.md) | Request, accept, live location + ETA, complete + capture, cancel |

There is no Level 0 (System Landscape): RideDemo is a single system with no wider ecosystem to show.

All diagrams use **Mermaid**, which renders natively in Obsidian.

---

## Related Notes

- [Tech Stack](../Tech_Stack/README.md)
- [Data Model](../Database/Database_Overview.md)
- [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md)
- [API Endpoints](../API_Endpoints/README.md)
