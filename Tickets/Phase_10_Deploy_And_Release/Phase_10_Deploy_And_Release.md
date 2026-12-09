---
title: "Phase 10: Deploy and Release"
updated: 2026-12-09
status: draft
tags: [tickets, phase-10, deploy, eas, play-store]
---

# Phase 10: Deploy and Release

**Goal: the backend runs in the cloud and a signed build is on the Google Play internal testing track.** The first half (cloud deploy) can be pulled forward for the demo. The second half is the path to the real app and is not expected inside the build window.

*(planned)* · Tier: **Final** · Needs: [Phase_06_Payments](../Phase_06_Payments/Phase_06_Payments.md), [Phase_07_Hardening](../Phase_07_Hardening/Phase_07_Hardening.md), [Phase_09_Dev_Build_And_Background_Location](../Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md)

---

## Scope

**In:** cloud deploy, preview and production builds, Play submission, the pre-release gaps.

**Out:** Stripe live mode, production rollout beyond the testing tracks.

---

## Checklist

### Part A: backend in the cloud
- [ ] Budget alert confirmed on the Blaze plan.
- [ ] Secrets set with `firebase functions:secrets:set`: `ROUTES_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`.
- [ ] Confirm the payments stub is removed, or can't run outside the emulator.
- [ ] `firebase deploy` for rules, indexes and functions.
- [ ] Stripe webhook endpoint registered for the deployed `stripeWebhook` URL, with its own signing secret.
- [ ] TTL policy enabled on `stripeEvents.expireAt`.
- [ ] Cloud Scheduler job for `cancelStaleRequests` running.
- [ ] App config points at the cloud project when not in dev.
- [ ] Full ride run against the cloud backend on mobile data.

### Part B: installable build
- [ ] `eas build --profile preview` APK, installed on both phones.
- [ ] Full ride on the preview build against the cloud backend.

### Part C: Play Store
- [ ] Play developer account; app created in Play Console.
- [ ] `eas build --profile production` (AAB), signed with the EAS upload keystore.
- [ ] Maps key restriction updated with the Play app-signing SHA-1.
- [ ] Firebase App Check turned on and enforced for Functions and Firestore.
- [ ] Privacy policy URL.
- [ ] Data safety form.
- [ ] Background location declaration with the written reason and video.
- [ ] Target API level checked.
- [ ] `eas submit` to the internal testing track.
- [ ] Closed test with testers, as new personal accounts require.

### Part D: pre-release gaps
- [ ] In-app account deletion.
- [ ] Data retention rule for trips and locations.
- [ ] Reduced `openRequests` collection so drivers don't read full trip docs.
- [ ] Decision on a location trail.
- [ ] Abuse limit on `getRoute`.

---

## Definition of Done

- **Part A and B:** two phones on any network complete a ride on an installed build.
- **Part C:** the app is installable from the Play internal testing link.
- **Part D:** every gap is either built or has a dated decision note.

---

## Docs To Follow

- [Build_And_Release](../../Tech_Stack/Build_And_Release.md) · [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md) · [Backend](../../Tech_Stack/Backend.md)
- [Stripe_Webhook](../../API_Endpoints/HTTPS/Stripe_Webhook.md) · [Stripe_Events_Queries_And_Indexes](../../Database/Stripe_Events/Stripe_Events_Queries_And_Indexes.md)
- [Database_Overview](../../Database/Database_Overview.md) (known gaps before Play Store submission)
- [02-Container](../../Architecture/02-Container.md)

---

## Talking Points

- Three build profiles: development for native debugging, preview for testers, production for the store.
- Two signing keys: EAS holds the upload key, Play holds the real one. The Maps key has to be restricted to both.
- The gaps before a public release are written down with reasons, which is more honest than pretending the demo is production.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_09_Dev_Build_And_Background_Location](../Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md)
