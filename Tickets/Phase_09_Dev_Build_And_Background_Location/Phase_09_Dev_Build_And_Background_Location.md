---
title: "Phase 9: Dev Build and Background Location"
updated: 2026-12-09
status: draft
tags: [tickets, phase-9, eas, android, background-location]
---

# Phase 9: Dev Build and Background Location

**Goal: the app runs as its own Android build, and the driver keeps streaming location with the screen off.** This is the move from Expo Go to a real installable app.

*(planned)* · Tier: **Plus** · Needs: [Phase_05_Live_Tracking_And_ETA](../Phase_05_Live_Tracking_And_ETA/Phase_05_Live_Tracking_And_ETA.md) · Next: [Phase_10_Deploy_And_Release](../Phase_10_Deploy_And_Release/Phase_10_Deploy_And_Release.md)

---

## Scope

**In:** EAS profiles, a development build, the app's own Maps key, the background location task and its required UI.

**Out:** production build and store submission (Phase 10).

---

## Checklist

### Development build
- [ ] Expo account and `eas login`; `eas build:configure`.
- [ ] `eas.json` with `development`, `preview` and `production` profiles.
- [ ] `app.config.ts` with the Android package name.
- [ ] Maps SDK key created and restricted to the package and SHA-1, stored as an EAS environment variable, read in `app.config.ts`.
- [ ] `eas build --profile development` and the APK installed on the phone.
- [ ] Map, Firestore and (if built) PaymentSheet checked in the development build.

### Background location
- [ ] Background permission added to the app config, with the foreground service type.
- [ ] Prominent disclosure screen shown before the background permission prompt.
- [ ] `expo-task-manager` task that writes location with the same throttle as the foreground stream.
- [ ] Foreground service notification while the driver is online.
- [ ] Task starts when the driver goes online and stops when they go offline or the trip ends.
- [ ] Manual test: lock the driver's phone during a trip and watch the rider's map keep updating.

---

## Definition of Done

- The app is installed from an APK and no longer needs Expo Go.
- With the driver's screen off, the rider still sees the car move.
- Going offline stops the notification and the writes.

---

## Docs To Follow

- [Build_And_Release](../../Tech_Stack/Build_And_Release.md) · [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md)
- [Frontend](../../Tech_Stack/Frontend.md) · [External_Services](../../Tech_Stack/External_Services.md)
- [03-Component-App](../../Architecture/03-Component-App.md) (background location task)

---

## Talking Points

- The first phases ran in Expo Go on purpose, for speed. The development build came only when a native feature needed it.
- The Maps key ships in the app, so it is restricted to the package and signing certificate. It is public by design.
- Background location needs a disclosure screen and a visible notification. Both are Play policy, and both are honest to the user.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_08_Simulated_Driver](../Phase_08_Simulated_Driver/Phase_08_Simulated_Driver.md)
- [Phase_10_Deploy_And_Release](../Phase_10_Deploy_And_Release/Phase_10_Deploy_And_Release.md)
