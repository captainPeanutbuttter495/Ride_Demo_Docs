---
title: "Phase 2: Map and Location"
updated: 2026-12-09
status: draft
tags: [tickets, phase-2, map, location]
---

# Phase 2: Map and Location

**Goal: both home screens show a map centred on the user's position, and a denied permission is handled properly.** Nothing here needs the backend.

*(planned)* · Tier: **Core** · Needs: [Phase_01_Auth_And_Roles](../Phase_01_Auth_And_Roles/Phase_01_Auth_And_Roles.md) · Next: [Phase_03_Route_Preview](../Phase_03_Route_Preview/Phase_03_Route_Preview.md)

---

## Scope

**In:** foreground permission, `useCurrentLocation`, the `map` feature.

**Out:** writing location to Firestore (Phase 4), background location (Phase 9), routes (Phase 3).

---

## Checklist

### Permission
- [ ] `app/permission.tsx` explains why location is needed before the system prompt.
- [ ] Foreground permission requested with `expo-location`.
- [ ] Denied state with an explanation and a button that opens Settings.
- [ ] Root layout sends the user here when permission is missing.

### Location
- [ ] `useCurrentLocation` returns position, accuracy, loading and error.
- [ ] Fixes worse than about 50 m accuracy are ignored.

### Map
- [ ] `react-native-maps` installed with `npx expo install`.
- [ ] `src/features/map`: `MapView` with `PROVIDER_GOOGLE`, a user marker and a recenter button.
- [ ] Map used on Rider Home and Driver Home.
- [ ] Loading and error states while waiting for the first fix.

### Tests
- [ ] React Native Testing Library test: the denied state shows the explanation and the Settings button.
- [ ] Manual check on the phone: walk a short distance and watch the marker follow.

---

## Definition of Done

- On a real phone the map opens on the current position and recenter works.
- Denying permission leads to the explanation screen, and allowing it in Settings recovers.
- The screen test passes.

---

## Docs To Follow

- [Frontend](../../Tech_Stack/Frontend.md) · [External_Services](../../Tech_Stack/External_Services.md)
- [03-Component-App](../../Architecture/03-Component-App.md)
- [Testing](../../Tech_Stack/Testing.md)

---

## Talking Points

- Expo Go supplies its own Maps key, so no key setup is needed until the development build.
- Every screen has loading, error and permission-denied states from the start.
- The explanation screen before the system prompt is also what Google Play expects.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_01_Auth_And_Roles](../Phase_01_Auth_And_Roles/Phase_01_Auth_And_Roles.md)
- [Phase_03_Route_Preview](../Phase_03_Route_Preview/Phase_03_Route_Preview.md)
