---
title: "Tooling"
updated: 2026-12-08
status: draft
tags: [tech-stack, tooling]
---

# Tooling

Developer tools around the stack. Versions are from 2026-12-08.

---

## CLIs

| Tool | Version | Used for |
|------|---------|----------|
| Node.js | 24.15 (local) | Runs everything. Cloud Functions runtime version is set in `functions/package.json` `engines`; check which Node versions 2nd gen supports at setup |
| `npx create-expo-app` | latest | Scaffold the app with the default (Expo Router + TS) template |
| `npx expo` | SDK 58 | `start`, `install` (SDK-matched versions), `lint`, `prebuild` |
| `eas-cli` | 28.x | Builds, submit, credentials, EAS env vars |
| `firebase-tools` | 15.x | `init`, `emulators:start`, `deploy`, `functions:secrets:set` |
| Stripe CLI | latest | `stripe listen` to forward webhooks to the emulator; `stripe trigger` test events |
| Git | — | Small, clear commits per ticket |

---

## Code quality

| Tool | Setup | Status |
|------|-------|--------|
| TypeScript `strict` | `tsconfig.json` from the Expo template + `"strict": true` | confirmed |
| `tsc --noEmit` | type check without building | confirmed |
| ESLint via `npx expo lint` | Expo's flat config | confirmed |
| Prettier | default config, plus `eslint-config-prettier` so the two don't fight | confirmed (decided 2026-12-08) |

**Shared code copy (decided 2026-12-08):** a prebuild script in `functions/` (run before `build`, `serve` and `deploy`) copies the app's `src/lib/` into `functions/src/shared/`. The copy is generated, so it is never edited by hand. Whether it is gitignored is decided when the project is scaffolded. No npm workspace.

**Installing packages:** always `npx expo install <pkg>` for anything with native code, so the version matches SDK 58. Plain `npm install` only for pure JS dev tools.

---

## Related Notes

- [Tech Stack](README.md)
- [Testing](Testing.md)
- [Build_And_Release](Build_And_Release.md)
