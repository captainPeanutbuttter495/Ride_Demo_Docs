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
- The tech stack has been chosen and documented. See [[Tech_Stack/README|Tech Stack]].
- The backend is **Firebase Cloud Functions (2nd gen, TypeScript)** (confirmed 2026-12-08).
- Trip statuses confirmed: `searching`, `accepted`, `arrived`, `in_progress`, `completed`, `cancelled` (a request no driver accepts is cancelled by the system).
- Documented: tech stack, architecture (C4), data model, API endpoints. All 11 stack decisions were made on 2026-12-08 (see [[Tech_Stack/README|Tech Stack]]).

---

## Documentation

### Tech Stack

- [[Tech_Stack/README|Tech Stack overview]]: the whole stack on one page, plus the 11 decisions
- [[Frontend]]: Expo, Expo Router, maps, location, state
- [[Backend]]: Cloud Functions, endpoints, secrets
- [[Database]]: Firestore, security rules, cost model
- [[External_Services]]: Google Maps SDK, Google Routes API, Stripe
- [[Testing]]: Jest, Testing Library, Firebase emulators
- [[Build_And_Release]]: Expo Go vs dev builds, EAS, Google Play
- [[Config_And_Secrets]]: what is public, what is secret, where each value lives
- [[Tooling]]: CLIs, linting, formatting, versions

### Architecture

- [[Architecture/README|Architecture index]]: how the folder is organized
- [[00-C4-Overview|C4 Overview]]: the C4 levels and the key decisions they show
- [[01-SystemContext]]: RideDemo, the rider and driver, and the external systems
- [[02-Container]]: the app, Cloud Functions, Firestore, Auth and the external services
- [[03-Component-App]]: inside the app: routes, features, hooks, services, pure logic
- [[04-Component-Functions]]: inside Cloud Functions: each function and its dependencies
- [[05-Code]]: entity summary and the pure logic modules (state machine, throttle, fare)
- [[06-Dynamic-Diagrams]]: runtime flows: request a ride, driver accepts, live location and ETA, complete and capture, cancel

### Data Model

- [[Database_Overview|Data Model overview]]: the full ER diagram, collections and write matrix (`Database/`, one subfolder per collection)
- [[Trips_State_Machine]]: trip statuses and allowed transitions

### API Endpoints

- [[API_Endpoints/README|API Endpoints]]: contract for every Cloud Function
- [[Error_Envelope]]: the error shape every function returns
- [[Client_Direct_Firestore]]: what the app reads and writes in Firestore directly, without a function

### Coming next

- `Tickets/`, `Decisions/`, `Daily_Log/`, glossary, interview talking points

---

## Conventions

- File names use `PascalCase_Underscores`. Notes link with `[[wiki-links]]` and end with `## Related Notes`.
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
