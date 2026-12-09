# C4 Model - RideDemo Architecture

> **Target architecture: not built yet (2026-12-08).** Everything here is the planned design. Later phases are drawn gray and dashed; see the conventions below.

## What is the C4 Model?

The C4 model (Context, Containers, Components, Code) is a set of hierarchical architecture diagrams created by Simon Brown. It gives four zoom levels for describing a software system, plus a dynamic view for runtime flows.

## Diagram Index

| Level | Diagram | File | Description |
|-------|---------|------|-------------|
| **1** | [System Context](01-SystemContext.md) | `01-SystemContext.md` | RideDemo, the rider and driver, Google Maps Platform, Stripe, Google Play |
| **2** | [Container](02-Container.md) | `02-Container.md` | Expo app, Cloud Functions, Firestore, Firebase Auth, Secret Manager |
| **3a** | [Component (App)](03-Component-App.md) | `03-Component-App.md` | Routes, feature modules, hooks, services, pure logic |
| **3b** | [Component (Functions)](04-Component-Functions.md) | `04-Component-Functions.md` | Callables, webhook, shared server modules |
| **4** | [Code](05-Code.md) | `05-Code.md` | Data summary, throttle rule, fare formula, transition check |
| **Dyn** | [Dynamic](06-Dynamic-Diagrams.md) | `06-Dynamic-Diagrams.md` | Runtime flows of one trip |

No Level 0 (System Landscape): RideDemo has no wider ecosystem.

## C4 Abstraction Levels

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
graph TD
    L1["<b>Level 1: System Context</b><br/>Who uses RideDemo and what does it depend on?<br/><i>Rider, driver, Google Maps Platform, Stripe</i>"]
    L2["<b>Level 2: Container</b><br/>What are the deployable pieces?<br/><i>Expo app, Cloud Functions, Firestore, Auth</i>"]
    L3["<b>Level 3: Component</b><br/>What's inside each container?<br/><i>App: screens, features, hooks, services</i><br/><i>Functions: callables, webhook, shared logic</i>"]
    L4["<b>Level 4: Code</b><br/>What does the code look like?<br/><i>Collections, throttle, fare, transitions</i>"]
    LDyn["<b>Dynamic</b><br/>How do pieces interact at runtime?<br/><i>Request, accept, live ETA, complete, cancel</i>"]

    L1 --> L2 --> L3 --> L4
    L3 --> LDyn

    style L1 fill:#438DD5,color:#fff,stroke:#2E6DB4
    style L2 fill:#438DD5,color:#fff,stroke:#2E6DB4
    style L3 fill:#438DD5,color:#fff,stroke:#2E6DB4
    style L4 fill:#438DD5,color:#fff,stroke:#2E6DB4
    style LDyn fill:#85BBF0,color:#000,stroke:#5D9FD6
```

### Legend

- **Blue** = the four C4 zoom levels
- **Light blue** = the supplementary dynamic view

## Diagram Conventions

Every diagram starts with this init line:

```
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
```

| Element                 | Hex                              | Usage                                                                                                     |
| ----------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Users / Actors          | `#08427B`                        | Rider, driver                                                                                             |
| Main System             | `#1168BD`                        | RideDemo as a whole                                                                                       |
| Containers / Components | `#438DD5`                        | What I build                                                                                              |
| External Systems        | `#999`                           | Google, Stripe, Firebase-managed services                                                                 |
| Later phase             | `#999` + `stroke-dasharray: 5 5` | Not in the core build: EAS/Play release, background location, simulated driver. Also dashed arrows `-.->` |
| Boundaries              | `#E8E8E8`                        | Subgraph background                                                                                       |

**How "planned" is shown.** Nothing is built yet, so drawing everything dashed would hide the meaning of the colors. Instead, every note carries the *not built yet* banner, the core design uses normal colors, and only later-phase pieces are gray and dashed. As pieces get built, the banner is updated note by note.

Diagram types:

- `flowchart TD` for context, container, and component diagrams
- `sequenceDiagram` with `rect rgb(...)` blocks for dynamic flows
- `erDiagram` for the entity summary (the field-level schema lives in [Data Model](../Database/Database_Overview.md))
- The trip state machine is drawn once, in [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md), and linked from here

## Key Architecture Decisions Visible in Diagrams

| Decision | Visible In | Diagram |
|----------|-----------|---------|
| The app never holds a secret; Routes API and Stripe secret calls go through Cloud Functions | Context (L1), Container (L2) | App → Functions → Google / Stripe |
| Only Cloud Functions change a trip's status; rules deny client writes to `trips` | Container (L2), Component – Functions (L3b) | `updateTripStatus`, `completeTrip` via Admin SDK |
| Live updates use Firestore realtime listeners, not polling or a WebSocket server | Container (L2), Dynamic | App ⇄ Firestore `onSnapshot` |
| A driver writes only its own `driverLocations` doc, throttled on time **and** distance | Code (L4), Dynamic | Throttle rule ((5 s and 20 m) or a 30 s heartbeat) |
| ETA recalculation is throttled too, because every Routes API call is billed. Only the assigned driver's app refreshes it, about every 30 s **and** 200 m (`refreshTripEta` writes `trips.etaSeconds`); `getRoute` is preview-only | Component – Functions (L3b), Dynamic | Location stream → `refreshTripEta` → rider listener |
| Card is authorized at request (`capture_method: manual`) and captured on completion | Dynamic | Request and complete sequences |
| Drivers only see a trip once the card hold is confirmed: the webhook (`amount_capturable_updated`) moves payment to `requires_capture` | Dynamic | Request ride sequence |
| A request no driver accepts is cancelled by the server (`cancelledBy: 'system'`), and the card hold is released | Container (L2), Component – Functions (L3b) | Cloud Scheduler → `cancelStaleRequests` (every minute) |
| Stripe webhooks are signature-verified and deduplicated by Stripe event ID (a retry of the same event is skipped) | Component – Functions (L3b) | `stripeWebhook` → `stripeEvents` |
| Two real users for the demo (a friend rides and watches my live location and ETA). The simulated driver is a later-phase callable the rider starts, not a separate actor (#8) | Context (L1), Component – Functions (L3b) | Two actors at L1; dashed `simulateDriver` at L3b |
| EAS builds, background location and the Play Store release come after the Expo Go phases | Context (L1), Container (L2) | Dashed gray nodes |

## Related Notes

- [Architecture](README.md)
- [01-SystemContext](01-SystemContext.md)
- [Tech Stack](../Tech_Stack/README.md)
- [Data Model](../Database/Database_Overview.md)
- [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md)
- [API Endpoints](../API_Endpoints/README.md)
