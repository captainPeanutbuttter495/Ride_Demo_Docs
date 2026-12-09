# RideDemo — Mini Rideshare App

Documentation vault for **RideDemo**: a mini rideshare app (rider and driver modes, live maps, routing with ETA, a Firestore trip lifecycle, Stripe test payments, and Android builds). I'm building it in 9 days (2026-12-08 to 2026-12-16) to prepare for a React Native / Expo developer interview at a rideshare startup on **2026-12-17**.

It is also a **rehearsal for a real app I plan to publish on the Google Play Store**, so release work (EAS production builds, signing, Play Console policies) is part of the plan, not an afterthought.

This vault lives **outside the code repo** (`C:\Users\mbg91918\RideDemo-Docs`) so it can document the whole system and be updated independently.

---

## Repositories

| Repo | Path | Stack | Phase |
|------|------|-------|-------|
| `Expo_GPS` (RideDemo) | `C:\Users\mbg91918\Expo_GPS` | Expo SDK 58, Expo Router, TypeScript, Firebase, Cloud Functions | Planning (no app code yet) |

---

## Current State (as of 2026-12-08)

- **Planning phase.** No app code has been written yet.
- The tech stack has been chosen and documented. See [Tech Stack](Tech_Stack/README.md).
- The backend is **Firebase Cloud Functions (2nd gen, TypeScript)** (confirmed 2026-12-08).
- Trip statuses confirmed: `searching`, `accepted`, `arrived`, `in_progress`, `completed`, `cancelled` (a request no driver accepts is cancelled by the system).
- Documented: tech stack, architecture (C4), data model, API endpoints. All 11 stack decisions were made on 2026-12-08 (see [Tech Stack](Tech_Stack/README.md)).

---

## Documentation

### Tech Stack

- [Tech Stack overview](Tech_Stack/README.md): the whole stack on one page, plus the 11 decisions
- [Frontend](Tech_Stack/Frontend.md): Expo, Expo Router, maps, location, state
- [Backend](Tech_Stack/Backend.md): Cloud Functions, endpoints, secrets
- [Database](Tech_Stack/Database.md): Firestore, security rules, cost model
- [External_Services](Tech_Stack/External_Services.md): Google Maps SDK, Google Routes API, Stripe
- [Testing](Tech_Stack/Testing.md): Jest, Testing Library, Firebase emulators
- [Build_And_Release](Tech_Stack/Build_And_Release.md): Expo Go vs dev builds, EAS, Google Play
- [Config_And_Secrets](Tech_Stack/Config_And_Secrets.md): what is public, what is secret, where each value lives
- [Tooling](Tech_Stack/Tooling.md): CLIs, linting, formatting, versions

### Architecture

- [Architecture index](Architecture/README.md): how the folder is organized
- [C4 Overview](Architecture/00-C4-Overview.md): the C4 levels and the key decisions they show
- [01-SystemContext](Architecture/01-SystemContext.md): RideDemo, the rider and driver, and the external systems
- [02-Container](Architecture/02-Container.md): the app, Cloud Functions, Firestore, Auth and the external services
- [03-Component-App](Architecture/03-Component-App.md): inside the app: routes, features, hooks, services, pure logic
- [04-Component-Functions](Architecture/04-Component-Functions.md): inside Cloud Functions: each function and its dependencies
- [05-Code](Architecture/05-Code.md): entity summary and the pure logic modules (state machine, throttle, fare)
- [06-Dynamic-Diagrams](Architecture/06-Dynamic-Diagrams.md): runtime flows: request a ride, driver accepts, live location and ETA, complete and capture, cancel

### Data Model

- [Data Model overview](Database/Database_Overview.md): the full ER diagram, collections and write matrix (`Database/`, one subfolder per collection)
- [Trips_State_Machine](Database/Trips/Trips_State_Machine.md): trip statuses and allowed transitions

### API Endpoints

- [API Endpoints](API_Endpoints/README.md): contract for every Cloud Function
- [Error_Envelope](API_Endpoints/Error_Envelope.md): the error shape every function returns
- [Client_Direct_Firestore](API_Endpoints/Client_Direct_Firestore.md): what the app reads and writes in Firestore directly, without a function

### Coming next

- `Tickets/`, `Decisions/`, `Daily_Log/`, glossary, interview talking points

---

## Conventions

- File names use `PascalCase_Underscores`. Notes link with relative Markdown links (`[Frontend](Tech_Stack/Frontend.md)`, not `[[wiki-links]]`) so they work on GitHub and in Obsidian, and end with `## Related Notes`.
- Diagrams are **Mermaid** using the C4 model, with the same init line and palette as my other vaults:

```
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
```

| Element | Hex | Usage |
|---------|-----|-------|
| Users / Actors | `#08427B` | Rider, driver |
| Main System | `#1168BD` | RideDemo as a whole |
| Containers / Components | `#438DD5` | What I build |
| External Systems | `#999` | Google, Stripe, Firebase-managed services |
| Planned / Undecided | `#999` + `stroke-dasharray: 5 5` | Not built yet or not decided. Also dashed arrows `-.->` |
| Boundaries | `#E8E8E8` | Subgraph background |

- Every diagram is followed by a `### Legend`.
- **Accuracy rule:** anything planned but not built is labeled *(planned)*. Anything not decided is labeled *(open decision)*.
- The decision log and daily log double as **interview talking points**: each decision note is a ready answer to "why did you do it this way?", and each daily log keeps the bugs and fixes I'd otherwise forget.
