---
title: "Config and Secrets"
updated: 2026-12-08
status: draft
tags: [tech-stack, security, config]
---

# Config and Secrets

The one rule: **anything that ships in the app is public.** An APK can be unzipped and its JavaScript bundle read. So the only question for each value is "is it safe for anyone to see?"

---

## Where every value lives

| Value | Secret? | Lives in | Read by |
|-------|---------|----------|---------|
| Firebase web config (`apiKey`, `projectId`, …) | **No.** It identifies the project; security rules protect the data | `.env` as `EXPO_PUBLIC_FIREBASE_*` | app |
| Cloud Functions region (`us-central1`, decided 2026-12-08) | No | `.env` as `EXPO_PUBLIC_FUNCTIONS_REGION` | app (`getFunctions(app, region)`) |
| Stripe publishable key `pk_test_...` | No | `.env` as `EXPO_PUBLIC_STRIPE_PUBLISHABLE_KEY` | app |
| Google Maps SDK for Android key | Ships in the app, so **restricted** instead | EAS environment variable → `app.config.ts` | native map SDK |
| Google Routes API key | **Yes** | Secret Manager (`defineSecret`); `functions/.secret.local` for the emulator | Cloud Functions |
| Stripe secret key `sk_test_...` | **Yes** | Secret Manager; `.secret.local` locally | Cloud Functions |
| Stripe webhook secret `whsec_...` | **Yes** | Secret Manager; `.secret.local` locally | Cloud Functions |
| EAS / Play upload keystore | **Yes** | EAS credentials service | EAS Build |

---

## How Expo env vars work

- Expo loads `.env` files automatically. Only variables prefixed **`EXPO_PUBLIC_`** are inlined into the JS bundle at build time. That prefix is a label meaning "this becomes public", not a protection.
- `src/config/` reads them once and exports a typed object, so a missing value fails loudly at startup instead of later as a `undefined` URL.
- `.env.example` (committed) lists every variable name with no values. `.env`, `.env.*.local` and `functions/.secret.local` are **gitignored**.

---

## Talking points

- Why the Firebase `apiKey` isn't a secret, and what actually protects the data (rules + auth). Next layer: **Firebase App Check** (Play Integrity on Android) proves requests come from my real app. Off for the demo, on before the Play Store release (decided 2026-12-08).
- Public-but-restricted keys (Maps) vs true server secrets (Routes, Stripe).
- `EXPO_PUBLIC_` means "will be public", not "safe".

---

## Related Notes

- [Tech Stack](README.md)
- [Backend](Backend.md)
- [External_Services](External_Services.md)
- [Build_And_Release](Build_And_Release.md)
