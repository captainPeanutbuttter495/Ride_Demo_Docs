---
title: "API Endpoints"
updated: 2026-12-08
status: draft
tags: [api, cloud-functions, index]
---

# API Endpoints

The contract between the RideDemo app (`Expo_GPS/src`) and its backend (`Expo_GPS/functions`). There is one note per Cloud Function, plus the Firestore reads and writes the app makes directly. *Why* the backend is Cloud Functions is covered in [[Backend]]; the data each endpoint writes is defined in [[Database_Overview|Data Model]].

> **Status: *(planned)*.** No backend code exists yet (2026-12-08). These notes are the spec the functions will be built to.

---

## Endpoints

| Function | Type | Called by | Does | Note |
|----------|------|-----------|------|------|
| `getRoute` | callable | rider, driver | Read-only route preview + fare estimate. No writes. | [[Get_Route]] |
| `requestRide` | callable | rider | Creates the trip (`searching`) and a manual-capture PaymentIntent | [[Request_Ride]] |
| `updateTripStatus` | callable | driver; rider (cancel) | `accepted`, `arrived`, `in_progress`, `cancelled`, checked by the state machine | [[Update_Trip_Status]] |
| `completeTrip` | callable | assigned driver | `completed`, final fare, **captures** the payment | [[Complete_Trip]] |
| `refreshTripEta` | callable | assigned driver | Recomputes `trips.etaSeconds` (throttled) | [[Refresh_Trip_Eta]] (decision #7, confirmed) |
| `simulateDriver` | callable | rider (demo toggle) | Drives a fake driver along the route | [[Simulate_Driver]] (decision #8, **later phase**) |
| `stripeWebhook` | HTTPS | Stripe | Verifies the signature, records payment status idempotently (backup writer); cancels a `searching` trip on a declined card | [[Stripe_Webhook]] |
| `cancelStaleRequests` | scheduled, every minute | Cloud Scheduler | Cancels `searching` trips past `requestExpiresAt` (`no_driver`, or `payment_not_authorized` if the card was never confirmed) | [[Cancel_Stale_Requests]] |
| *(no function)* | Firestore SDK | app | User doc, driver location, realtime listeners | [[Client_Direct_Firestore]] |

Shared rules: [[API_Conventions]]. The one error shape: [[Error_Envelope]].

---

## Map

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart LR
    rider["<b>Rider</b>"]
    driver["<b>Driver</b>"]
    stripe["<b>Stripe</b>"]
    sched["<b>Cloud Scheduler</b>"]

    subgraph fns["Cloud Functions"]
        getRoute["getRoute"]
        requestRide["requestRide"]
        updateTripStatus["updateTripStatus"]
        completeTrip["completeTrip"]
        refreshTripEta["refreshTripEta"]
        simulateDriver["simulateDriver<br/>(later phase)"]
        stripeWebhook["stripeWebhook"]
        cancelStale["cancelStaleRequests"]
    end

    fs[("<b>Firestore</b>")]
    routes["<b>Google Routes API</b>"]
    stripeApi["<b>Stripe API</b>"]

    rider --> getRoute
    rider --> requestRide
    rider -->|cancel| updateTripStatus
    rider -.-> simulateDriver
    driver --> refreshTripEta
    driver --> getRoute
    driver --> updateTripStatus
    driver --> completeTrip
    stripe --> stripeWebhook
    sched --> cancelStale

    rider <-->|"listeners, own user doc"| fs
    driver <-->|"listeners, location writes"| fs
    fns -->|"Admin SDK"| fs
    getRoute --> routes
    requestRide --> routes
    refreshTripEta --> routes
    requestRide --> stripeApi
    completeTrip --> stripeApi

    style rider fill:#08427B,color:#fff,stroke:#073B6F
    style driver fill:#08427B,color:#fff,stroke:#073B6F
    style getRoute fill:#438DD5,color:#fff,stroke:#3579B8
    style requestRide fill:#438DD5,color:#fff,stroke:#3579B8
    style updateTripStatus fill:#438DD5,color:#fff,stroke:#3579B8
    style completeTrip fill:#438DD5,color:#fff,stroke:#3579B8
    style stripeWebhook fill:#438DD5,color:#fff,stroke:#3579B8
    style cancelStale fill:#438DD5,color:#fff,stroke:#3579B8
    style refreshTripEta fill:#438DD5,color:#fff,stroke:#3579B8
    style simulateDriver fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style stripe fill:#999,color:#fff,stroke:#888
    style sched fill:#999,color:#fff,stroke:#888
    style fs fill:#999,color:#fff,stroke:#888
    style routes fill:#999,color:#fff,stroke:#888
    style stripeApi fill:#999,color:#fff,stroke:#888
    style fns fill:#E8E8E8,stroke:#999
```

### Legend

| Element | Meaning |
|---------|---------|
| Dark blue | Users (rider, driver) |
| Blue | Functions I build |
| Gray | External or Firebase-managed systems |
| Gray dashed, dashed arrow | Later phase |
| Gray box | Cloud Functions boundary |

`updateTripStatus` (cancel), `cancelStaleRequests` and `stripeWebhook` (declined card on a `searching` trip) also call the Stripe API to cancel the PaymentIntent, and `updateTripStatus` (accept and start) calls the Routes API for the first ETA to pickup / dropoff; those arrows are left out for space. All *(planned)*.

---

## Folder Map

- [[API_Conventions]] · [[Error_Envelope]] · [[Client_Direct_Firestore]]
- `Callable/`: [[Get_Route]] · [[Request_Ride]] · [[Update_Trip_Status]] · [[Complete_Trip]] · [[Refresh_Trip_Eta]] · [[Simulate_Driver]] *(later phase)*
- `HTTPS/`: [[Stripe_Webhook]]
- `Scheduled/`: [[Cancel_Stale_Requests]]

Sections by endpoint type:

| Type | Sections |
|------|----------|
| Callable | Summary (writes, external calls) · Caller and Auth Check · Request / Response · Validation · Behavior · Outcomes · Sequence · Example · Talking Points |
| HTTPS (`stripeWebhook`) | Summary · Events Handled · Request / Response (status table instead of the envelope) · Behavior · Sequence · Example · Talking Points. There's no Firebase caller: the signature check replaces Caller and Auth Check. |
| Scheduled (`cancelStaleRequests`) | Summary · Behavior · Sequence · Example · Talking Points. There's no caller, input or response. |
| Later phase ([[Simulate_Driver]]) | A sketch: Summary · Request / Response · proposed Behavior · Open Questions · Outcomes · Sequence |

---

## Decisions (owned elsewhere, tracked here)

| # | Decision | Decision | Affects |
|---|----------|----------------|---------|
| 6 | Payment confirmation | **Decided 2026-12-08:** PaymentSheet via `@stripe/stripe-react-native`; `requestRide` returns `paymentIntentClientSecret` | [[Request_Ride]], [[Complete_Trip]] |
| 7 | Who writes `trips.etaSeconds` | **Decided 2026-12-08:** `refreshTripEta` | [[Refresh_Trip_Eta]], [[Get_Route]] |
| 8 | `simulateDriver` callable vs scheduled | **Decided 2026-12-08:** kept, rider-started callable; **later phase** (after the two-phone flow works) | [[Simulate_Driver]] |
| 9 | Validation library | **Decided 2026-12-08:** zod | [[API_Conventions]] |
| 10 | Functions region | **Decided 2026-12-08:** `us-central1` for Firestore and Functions, one config value | [[API_Conventions]] |
| — | Unpaid trips | **Decided 2026-12-08:** start at `requires_payment_method`; drivers see a trip only at `requires_capture` | [[Request_Ride]], [[Stripe_Webhook]], [[Update_Trip_Status]] |
| 11 | Final fare vs authorized amount | **Decided 2026-12-08:** upfront pricing, `finalCents = estimateCents` | [[Complete_Trip]] |

The decision numbers follow the list in [[Tech_Stack/README|Tech Stack]].

---

## Related Notes

- [[Backend]]
- [[Database_Overview|Data Model]]
- [[Trips_State_Machine]]
- [[Architecture/README|Architecture]] · [[04-Component-Functions]] · [[06-Dynamic-Diagrams]] · [[05-Code]]
- [[External_Services]]
