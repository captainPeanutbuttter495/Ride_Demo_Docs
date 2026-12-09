# C4 Model - Level 3a: Component Diagram (Mobile App)

> **Target architecture: not built yet (2026-12-08).**

Inside the Expo app. The rule that keeps it explainable: **screens compose, features own UI, services own I/O, `lib/` owns logic.** Layout and library choices are in [Frontend](../Tech_Stack/Frontend.md).

## Diagram

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
flowchart TD
    user["<b>Rider / Driver</b>"]

    subgraph appb ["Mobile app (Expo_GPS)"]
        subgraph routes_b ["app/ (Expo Router: thin screens)"]
            r_root["<b>_layout + Role Select</b><br/>sign in, pick role,<br/>route by users.activeTripId<br/>(at app start only)"]
            r_perm["<b>Location Permission</b><br/>explain, handle denied"]
            r_rider["<b>(rider)/</b><br/>Rider Home · Rider Trip"]
            r_driver["<b>(driver)/</b><br/>Driver Home · Driver Trip"]
            r_done["<b>Trip Complete</b><br/>both roles"]
        end

        subgraph feat_b ["src/features/"]
            f_map["<b>map</b><br/>MapView, markers, polyline"]
            f_rider["<b>rider</b><br/>destination pick, preview, request"]
            f_driver["<b>driver</b><br/>online toggle, request card, actions"]
            f_trip["<b>trip</b><br/>status banner, ETA countdown, cancel"]
            f_pay["<b>payments</b><br/>PaymentSheet, fare summary"]
        end

        subgraph hooks_b ["src/hooks/"]
            h["<b>useCurrentLocation · useTrip<br/>useDriverLocation · useSession</b>"]
        end

        subgraph svc_b ["src/services/"]
            s_fb["<b>firebase.ts</b><br/>Auth (AsyncStorage) + Firestore"]
            s_api["<b>api.ts</b><br/>typed callables"]
            s_err["<b>apiErrors.ts</b><br/>error envelope → UI message"]
            s_loc["<b>locationStream.ts</b><br/>watch GPS, throttled writes,<br/>ETA refresh trigger"]
        end

        lib["<b>src/lib/ (pure TS)</b><br/>tripStateMachine · throttle · fare<br/>no React / Expo imports"]
        cfg["<b>src/config/</b><br/>EXPO_PUBLIC_* only"]
        bg["<b>Background location task</b><br/><i>(later phase)</i><br/>expo-task-manager"]
    end

    fs[("<b>Firestore</b>")]
    fn["<b>Cloud Functions</b>"]
    stripe["<b>Stripe</b>"]
    gmaps["<b>Maps SDK</b>"]

    user --> r_root
    r_root --> r_perm
    r_root --> r_rider
    r_root --> r_driver
    r_rider --> r_done
    r_driver --> r_done
    r_rider --> f_rider
    r_rider --> f_trip
    r_driver --> f_driver
    r_driver --> f_trip
    r_done --> f_pay
    f_rider --> f_map
    f_driver --> f_map
    f_trip --> f_map
    f_rider --> f_pay
    feat_b --> h
    h --> s_fb
    feat_b --> s_api
    f_driver --> s_loc
    s_loc --> lib
    f_trip --> lib
    f_rider --> lib
    svc_b --> cfg
    s_fb -->|"listeners, own docs"| fs
    s_api -->|"callables"| fn
    s_api --> s_err
    s_loc -->|"driverLocations/{uid}"| fs
    s_loc -->|"refreshTripEta"| s_api
    f_pay -->|"PaymentSheet"| stripe
    f_map -->|"tiles"| gmaps
    bg -.-> s_loc

    style user fill:#08427B,color:#fff,stroke:#073B6F
    style r_root fill:#438DD5,color:#fff,stroke:#3579B8
    style r_perm fill:#438DD5,color:#fff,stroke:#3579B8
    style r_rider fill:#438DD5,color:#fff,stroke:#3579B8
    style r_driver fill:#438DD5,color:#fff,stroke:#3579B8
    style r_done fill:#438DD5,color:#fff,stroke:#3579B8
    style f_map fill:#438DD5,color:#fff,stroke:#3579B8
    style f_rider fill:#438DD5,color:#fff,stroke:#3579B8
    style f_driver fill:#438DD5,color:#fff,stroke:#3579B8
    style f_trip fill:#438DD5,color:#fff,stroke:#3579B8
    style f_pay fill:#438DD5,color:#fff,stroke:#3579B8
    style h fill:#438DD5,color:#fff,stroke:#3579B8
    style s_fb fill:#438DD5,color:#fff,stroke:#3579B8
    style s_api fill:#438DD5,color:#fff,stroke:#3579B8
    style s_err fill:#438DD5,color:#fff,stroke:#3579B8
    style s_loc fill:#438DD5,color:#fff,stroke:#3579B8
    style lib fill:#438DD5,color:#fff,stroke:#3579B8
    style cfg fill:#438DD5,color:#fff,stroke:#3579B8
    style bg fill:#999,color:#fff,stroke:#888,stroke-dasharray: 5 5
    style fs fill:#999,color:#fff,stroke:#888
    style fn fill:#999,color:#fff,stroke:#888
    style stripe fill:#999,color:#fff,stroke:#888
    style gmaps fill:#999,color:#fff,stroke:#888
    style appb fill:#E8E8E8,color:#333,stroke:#BBB
    style routes_b fill:#E8E8E8,stroke:#ccc
    style feat_b fill:#E8E8E8,stroke:#ccc
    style hooks_b fill:#E8E8E8,stroke:#ccc
    style svc_b fill:#E8E8E8,stroke:#ccc
```

### Legend

- **Dark blue** = users
- **Blue** = app components I build
- **Gray** = other containers or external systems (see [02-Container](02-Container.md))
- **Gray, dashed** = later phase (background location needs a dev/EAS build; the demo is foreground only)
- **Nested boxes** = folders in `Expo_GPS`

## Components

| Component | Folder | Responsibility | Depends on |
|-----------|--------|----------------|------------|
| Root layout + Role Select | `app/_layout.tsx`, `app/index.tsx` | Anonymous sign-in, create the user doc, pick a role. Routes by `users.activeTripId` **at app start only**: when the server later clears the pointer, it must not pull the user off the trip screen | `useSession`, `firebase.ts` |
| Location Permission | `app/permission.tsx` | Explain why, request foreground permission, show the denied state with a Settings link | `expo-location` |
| Rider screens | `app/(rider)/` | Home (pick destination, preview, request), Trip (banner, driver marker, ETA, cancel) | `rider`, `trip`, `map`, `payments` |
| Driver screens | `app/(driver)/` | Home (online toggle, request card), Trip (route, Arrived / Start / Complete) | `driver`, `trip`, `map` |
| Trip Complete | `app/trip-complete.tsx` | Fare summary and payment status for both roles. Reads the trip by the ID the trip screen passed in, not via `activeTripId` (which is already cleared) | `payments`, `useTrip` |
| `features/map` | `src/features/map` | `MapView`, user / driver markers, route polyline, recenter | `react-native-maps` |
| `features/rider` | `src/features/rider` | Pickup and destination pick, with addresses from `expo-location` reverse geocoding on the device (falls back to the coordinates as text; no Geocoding API), `getRoute` preview, `requestRide` (one `requestId` per tap, reused on retry). If the rider closes PaymentSheet without paying, cancels with `payment_cancelled` | `api.ts`, `payments` |
| `features/driver` | `src/features/driver` | Online toggle, incoming requests list, accept, trip actions | `api.ts`, `locationStream.ts` |
| `features/trip` | `src/features/trip` | Holds the trip ID itself and listens to `trips/{tripId}` directly, so the final `completed` / `cancelled` state still shows after `activeTripId` clears (no `lastTripId` field). Status banner per status, ETA countdown from `etaSeconds`, cancel | `useTrip`, `lib/tripStateMachine` |
| `features/payments` | `src/features/payments` | PaymentSheet with the client secret, fare summary | Stripe RN SDK |
| Hooks | `src/hooks` | Wrap listeners and device APIs: `useTrip`, `useDriverLocation`, `useCurrentLocation`, `useSession` | `firebase.ts`, `expo-location` |
| `firebase.ts` | `src/services` | Initialise Auth (with AsyncStorage persistence) and Firestore once | Firebase JS SDK |
| `api.ts` | `src/services` | One typed wrapper per callable | `httpsCallable`, `apiErrors.ts` |
| `apiErrors.ts` | `src/services` | Maps the [Error_Envelope](../API_Endpoints/Error_Envelope.md) codes to messages the screens show | — |
| `locationStream.ts` | `src/services` | `watchPositionAsync`, throttled position writes plus a 30 s heartbeat while online, triggers `refreshTripEta` on its own throttle | `lib/throttle` |
| `lib/` | `src/lib` | Pure logic: state machine, throttle, fare. Unit tested with Jest | nothing |
| `config/` | `src/config` | Typed access to `EXPO_PUBLIC_*` values (Firebase config, Stripe publishable key, `EXPO_PUBLIC_FUNCTIONS_REGION`) | — |

Every screen handles **loading, error and permission-denied** states.

## Related Notes

- [02-Container](02-Container.md) (zoom out)
- [05-Code](05-Code.md) (zoom in on `lib/`)
- [Frontend](../Tech_Stack/Frontend.md)
- [Client_Direct_Firestore](../API_Endpoints/Client_Direct_Firestore.md)
- [Testing](../Tech_Stack/Testing.md)
