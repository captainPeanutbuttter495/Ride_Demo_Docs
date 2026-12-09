---
title: "Tickets: Phased Build Plan"
updated: 2026-12-09
status: draft
tags: [tickets, plan, phases]
---

# Tickets: Phased Build Plan

**The design in this vault is a production-shaped app. The build window is not.** This folder splits the build into phases that each end in something that runs, so the work can stop at any phase boundary and still be shown.

*(planned)* No app code exists yet (2026-12-09). The code repo will be `Expo_GPS`.

---

## The Honest Framing

- Build window: 2026-12-09 to 2026-12-16. Interview: 2026-12-17.
- **Phases 0 to 5 are the commitment.** They end at the **demo milestone**: a full ride on two phones with live map, route, fare and ETA.
- **Phases 6 to 9 are a plus.** Each one adds a real talking point, in order of value.
- **Phase 10 is the finish line** for the real Play Store app, and is not expected inside the window.
- Anything not built is still designed. The docs for it are the talking point.

---

## Main Features

| Feature | What it is | Source docs | Phase |
|---|---|---|---|
| Project foundation | Expo app, Firebase emulators, Functions, lint, tests | [Tooling](../Tech_Stack/Tooling.md) · [Config_And_Secrets](../Tech_Stack/Config_And_Secrets.md) · [Testing](../Tech_Stack/Testing.md) | [0](Phase_00_Repo_Setup/Phase_00_Repo_Setup.md) |
| Auth and roles | Anonymous sign-in, `users` doc, rider or driver | [Users_Model](../Database/Users/Users_Model.md) · [Users_Security_Rules](../Database/Users/Users_Security_Rules.md) | [1](Phase_01_Auth_And_Roles/Phase_01_Auth_And_Roles.md) |
| Map and location | Permission screen, map, own position | [Frontend](../Tech_Stack/Frontend.md) · [03-Component-App](../Architecture/03-Component-App.md) | [2](Phase_02_Map_And_Location/Phase_02_Map_And_Location.md) |
| Route and fare preview | `getRoute`, polyline, upfront fare | [Get_Route](../API_Endpoints/Callable/Get_Route.md) · [05-Code](../Architecture/05-Code.md) | [3](Phase_03_Route_Preview/Phase_03_Route_Preview.md) |
| Trip lifecycle | Request, accept, arrived, start, complete, cancel | [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md) · [Request_Ride](../API_Endpoints/Callable/Request_Ride.md) · [Update_Trip_Status](../API_Endpoints/Callable/Update_Trip_Status.md) · [Complete_Trip](../API_Endpoints/Callable/Complete_Trip.md) | [4](Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md) |
| Live tracking and ETA | Driver marker on the rider's map, ETA refresh | [Driver_Locations_Model](../Database/Driver_Locations/Driver_Locations_Model.md) · [Refresh_Trip_Eta](../API_Endpoints/Callable/Refresh_Trip_Eta.md) | [5](Phase_05_Live_Tracking_And_ETA/Phase_05_Live_Tracking_And_ETA.md) |
| Payments | PaymentSheet, manual capture, webhook | [Stripe_Webhook](../API_Endpoints/HTTPS/Stripe_Webhook.md) · [Stripe_Events_Model](../Database/Stripe_Events/Stripe_Events_Model.md) | [6](Phase_06_Payments/Phase_06_Payments.md) |
| Hardening | Stale requests, retries, races, full rules tests | [Cancel_Stale_Requests](../API_Endpoints/Scheduled/Cancel_Stale_Requests.md) · [Error_Envelope](../API_Endpoints/Error_Envelope.md) | [7](Phase_07_Hardening/Phase_07_Hardening.md) |
| Simulated driver | One-phone demo mode | [Simulate_Driver](../API_Endpoints/Callable/Simulate_Driver.md) | [8](Phase_08_Simulated_Driver/Phase_08_Simulated_Driver.md) |
| Background location | Development build, background task | [Build_And_Release](../Tech_Stack/Build_And_Release.md) | [9](Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md) |
| Deploy and release | Cloud deploy, AAB, Play internal track | [Build_And_Release](../Tech_Stack/Build_And_Release.md) · [Backend](../Tech_Stack/Backend.md) | [10](Phase_10_Deploy_And_Release/Phase_10_Deploy_And_Release.md) |

---

## Phases

| # | Phase | Ends with | Needs | Tier | Status |
|---|---|---|---|---|---|
| 0 | [Repo setup](Phase_00_Repo_Setup/Phase_00_Repo_Setup.md) | App in Expo Go shows a reply from a `hello` callable on the emulator | nothing | Core | not started |
| 1 | [Auth and roles](Phase_01_Auth_And_Roles/Phase_01_Auth_And_Roles.md) | Sign in, pick a role, land on the rider or driver home | 0 | Core | not started |
| 2 | [Map and location](Phase_02_Map_And_Location/Phase_02_Map_And_Location.md) | Map follows your position; denied permission is handled | 1 | Core | not started |
| 3 | [Route preview](Phase_03_Route_Preview/Phase_03_Route_Preview.md) | Tap a destination, see the route and the fare | 2 | Core | not started |
| 4 | [Trip lifecycle](Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md) | Two phones take a ride from request to complete | 3 | Core | not started |
| 5 | [Live tracking and ETA](Phase_05_Live_Tracking_And_ETA/Phase_05_Live_Tracking_And_ETA.md) | Rider watches the car move and the ETA count down | 4 | Core | not started |
| | **Demo milestone** | **Full ride on two phones, no real payment** | | | |
| 6 | [Payments](Phase_06_Payments/Phase_06_Payments.md) | Card authorized at request, captured at completion | 4 | Plus | not started |
| 7 | [Hardening](Phase_07_Hardening/Phase_07_Hardening.md) | Edge cases from the docs are handled and tested | 6 | Plus | not started |
| 8 | [Simulated driver](Phase_08_Simulated_Driver/Phase_08_Simulated_Driver.md) | A ride runs on one phone | 4 | Plus | not started |
| 9 | [Dev build and background location](Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md) | Driver keeps streaming with the screen off | 5 | Plus | not started |
| 10 | [Deploy and release](Phase_10_Deploy_And_Release/Phase_10_Deploy_And_Release.md) | Backend in the cloud, AAB on the Play internal track | 6, 7, 9 | Final | not started |

Status values: `not started` · `in progress` · `done` · `cut`.

---

## Suggested Pacing

A target, not a promise. Phase 4 is the biggest phase and gets two days.

| Date | Target |
|---|---|
| 2026-12-09 | Phase 0 |
| 2026-12-10 | Phases 1 and 2 |
| 2026-12-11 | Phase 3 |
| 2026-12-12 to 12-13 | Phase 4 |
| 2026-12-14 | Phase 5 (**demo milestone**) |
| 2026-12-15 | Buffer, or start Phase 6 |
| 2026-12-16 | Demo rehearsal on two phones, talking points |

**If behind:** protect Phase 4. Phase 5 can shrink to "car marker only, ETA from accept". Phases 6 and later are cut first, last to first.

**If ahead:** Phase 6 is the most valuable plus, because manual capture and the webhook are the strongest backend talking points.

---

## The Temporary Payments Stub *(proposed)*

The design shows a ride to drivers only when `payment.status == 'requires_capture'`, and only the Stripe webhook writes that value. Phases 4 and 5 come before Stripe, so they use a stub.

- A Functions config value `PAYMENTS_STUB`, honoured **only when running in the emulator**.
- With the stub on:
  - `requestRide` makes no Stripe call, writes `payment.status: 'requires_capture'` and `paymentIntentId: null`, and returns `paymentIntentClientSecret: null`.
  - `completeTrip` skips the capture and writes `payment.status: 'succeeded'`.
  - A cancel skips the Stripe cancel and writes `payment.status: 'canceled'`.
- Rules, the driver query and index A stay exactly as designed, so nothing is rewritten later.
- [Phase 6](Phase_06_Payments/Phase_06_Payments.md) deletes the stub. It must never be deployed.

---

## What Can Move Earlier

- **Cloud deploy of the backend** (first half of Phase 10). The emulator demo needs both phones on the same Wi-Fi as the laptop. Deploying the functions and rules removes that limit. It needs the Blaze plan and, before Phase 6, a decision on the stub (it is emulator-only).
- **Simulated driver** (Phase 8) only needs Phase 4, and helps if a second phone is not available on the day.

---

## How To Use This Folder

- One folder per phase, one note per phase, with a checklist of sub-phases.
- Tick a sub-phase when its done condition is true on a real device or in a passing test.
- One small commit per sub-phase in `Expo_GPS`.
- When a phase is finished, set its status here and note any design change back in the owning doc.

---

## Related Notes

- [Tech Stack](../Tech_Stack/README.md)
- [Architecture](../Architecture/README.md)
- [API Endpoints](../API_Endpoints/README.md)
- [Data Model](../Database/Database_Overview.md)
- [Trips_State_Machine](../Database/Trips/Trips_State_Machine.md)
- [Build_And_Release](../Tech_Stack/Build_And_Release.md)
