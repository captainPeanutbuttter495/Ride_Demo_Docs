---
title: "Phase 0: Repo Setup"
updated: 2026-12-09
status: draft
tags: [tickets, phase-0, setup, tooling]
---

# Phase 0: Repo Setup

**Goal: a new `Expo_GPS` repo where the app, running in Expo Go, shows a reply from a Cloud Function on the local emulator.** Every later phase builds on this wiring, so it is proven end to end here.

*(planned)* · Tier: **Core** · Needs: nothing · Next: [Phase_01_Auth_And_Roles](../Phase_01_Auth_And_Roles/Phase_01_Auth_And_Roles.md)

---

## Scope

**In:** repo, dev tools, Expo scaffold, Firebase project and emulators, Functions scaffold, config, lint, tests, hello world.

**Out:** any real screen, any collection, any external API key.

---

## Checklist

### Machine and accounts
- [ ] Node.js 24 installed; `firebase-tools`, `eas-cli` and the Stripe CLI installed. *Done when each prints a version.*
- [ ] Expo Go installed on the Android phone.
- [ ] Firebase project created with Firestore in `us-central1`. *The location can't be changed later.*
- [ ] Blaze plan on, with a $10 per month budget alert set.

### Repo
- [ ] `git init` in `Expo_GPS`, with a `.gitignore` covering `.env`, `.env.*.local` and `functions/.secret.local`.
- [ ] `npx create-expo-app` with the Expo Router + TypeScript template; `strict` on.
- [ ] Folders created: `app/`, `src/features`, `src/hooks`, `src/services`, `src/lib`, `src/config`.
- [ ] ESLint through `npx expo lint`, Prettier, and `eslint-config-prettier`. *Done when lint and `tsc --noEmit` pass.*
- [ ] Jest with `jest-expo`, plus one trivial test in `src/lib`. *Done when `npx jest` is green.*

### Firebase and Functions
- [ ] `firebase init` for Firestore, Functions and the emulators (Auth, Firestore, Functions).
- [ ] `functions/` in TypeScript, with the Node version set in `engines`.
- [ ] `firestore.rules` set to deny everything; empty `firestore.indexes.json`.
- [ ] Prebuild script that copies `src/lib/` to `functions/src/shared/`, run before `build`, `serve` and `deploy`. Decide whether the copy is gitignored.
- [ ] Jest set up in `functions/`. *Done when `cd functions && npm test` is green.*

### Config
- [ ] `.env.example` committed with names only: `EXPO_PUBLIC_FIREBASE_*`, `EXPO_PUBLIC_FUNCTIONS_REGION`.
- [ ] `src/config/` reads the values with types and fails loudly when one is missing.
- [ ] `src/services/firebase.ts` initializes the app once and connects to the emulators in dev. *The phone needs the laptop's LAN address, not `localhost`.*

### Hello world
- [ ] `hello` callable in `us-central1` that returns a message and the server time.
- [ ] The home screen calls `hello` and shows the reply, with loading and error states.
- [ ] Repo `README.md` and `CLAUDE.md` list the run, lint, test and emulator commands.

---

## Definition of Done

- The phone in Expo Go shows the `hello` reply from the Functions emulator.
- Lint, type check and both Jest runs pass.
- A fresh clone can run from the `README.md` alone.

---

## Docs To Follow

- [Tooling](../../Tech_Stack/Tooling.md) · [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md) · [Testing](../../Tech_Stack/Testing.md)
- [Frontend](../../Tech_Stack/Frontend.md) · [Backend](../../Tech_Stack/Backend.md)
- [API_Conventions](../../API_Endpoints/API_Conventions.md) (region, callable type)
- [05-Code](../../Architecture/05-Code.md) (the `src/lib` copy)

---

## Talking Points

- Why the Firebase JS SDK over React Native Firebase: it runs in Expo Go, so the first phases need no native build.
- Why a copy script and no npm workspace: one source of truth in `src/lib`, with no Metro or deploy resolution problems.
- Why the emulator first: the whole demo can run without deploying.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_01_Auth_And_Roles](../Phase_01_Auth_And_Roles/Phase_01_Auth_And_Roles.md)
