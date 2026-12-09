---
title: "Phase 1: Auth and Roles"
updated: 2026-12-09
status: draft
tags: [tickets, phase-1, auth, users]
---

# Phase 1: Auth and Roles

**Goal: open the app, get signed in without a form, pick rider or driver, and land on that role's home screen.** This is the first real collection and the first security rules.

*(planned)* · Tier: **Core** · Needs: [Phase_00_Repo_Setup](../Phase_00_Repo_Setup/Phase_00_Repo_Setup.md) · Next: [Phase_02_Map_And_Location](../Phase_02_Map_And_Location/Phase_02_Map_And_Location.md)

---

## Scope

**In:** anonymous Auth, `users/{uid}`, Role Select, route groups, `users` rules and their tests.

**Out:** `activeTripId` routing with a real trip (Phase 4), Stripe customer (Phase 6).

---

## Checklist

### Sign-in
- [ ] `initializeAuth` with AsyncStorage persistence in `src/services/firebase.ts`.
- [ ] `signInAnonymously` at app start. *Done when the same uid survives an app restart.*
- [ ] `useSession` hook exposes the uid, the user doc and a loading state.

### Role Select
- [ ] `app/index.tsx` creates `users/{uid}` with `role`, `displayName` (for example `Rider 4F2A`), `activeTripId: null`, `stripeCustomerId: null` and server timestamps.
- [ ] Changing role updates only `role`, `displayName` and `updatedAt`.

### Navigation
- [ ] `app/_layout.tsx` listens to `users/{uid}` and routes by `role`.
- [ ] `app/(rider)/` and `app/(driver)/` groups, each with a placeholder home screen.
- [ ] Loading and error states on the root layout.

### Rules
- [ ] `users` rules: read your own doc; create with only the allowed keys; update only `role`, `displayName`, `updatedAt`; no role change while `activeTripId` is set; no delete.
- [ ] `@firebase/rules-unit-testing` set up against the Firestore emulator.
- [ ] The 11 `users` rule tests from the rules note. *Done when `firebase emulators:exec "npm test"` is green.*

---

## Definition of Done

- Two phones each sign in, pick different roles and see different home screens.
- The `users` docs appear in the emulator UI with the right fields.
- Rules tests pass.

---

## Docs To Follow

- [Users_Model](../../Database/Users/Users_Model.md) · [Users_Security_Rules](../../Database/Users/Users_Security_Rules.md) · [Users_Queries_And_Indexes](../../Database/Users/Users_Queries_And_Indexes.md)
- [Client_Direct_Firestore](../../API_Endpoints/Client_Direct_Firestore.md)
- [03-Component-App](../../Architecture/03-Component-App.md)

---

## Talking Points

- Anonymous sign-in keeps the demo to one tap and still gives every request a real uid.
- The client can create its own user doc but can never write `activeTripId` or `stripeCustomerId`. The rules list the allowed keys.
- Rules are tested in the emulator, like code.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_00_Repo_Setup](../Phase_00_Repo_Setup/Phase_00_Repo_Setup.md)
- [Phase_02_Map_And_Location](../Phase_02_Map_And_Location/Phase_02_Map_And_Location.md)
