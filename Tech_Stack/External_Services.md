---
title: "External Services"
updated: 2026-12-08
status: draft
tags: [tech-stack, google-maps, routes-api, stripe]
---

# External Services

The third-party APIs RideDemo depends on, and **which key each one uses and where that key lives**.

---

Google APIs used: the **Maps SDK for Android** and the **Routes API**. The **Geocoding API is not used**: address text comes from `expo-location` reverse geocoding on the device (decided 2026-12-08), so there is no extra key or cost.

## Google Maps SDK for Android (map tiles)

- Used by `react-native-maps` with `provider={PROVIDER_GOOGLE}` on Android.
- **In Expo Go** the map works with Expo Go's own key, so no setup is needed.
- **In a dev or EAS build** I need my own **Maps SDK for Android** key in the app config (`android.config.googleMaps.apiKey`).
- This key **does ship inside the app**, which is unavoidable because the native SDK needs it. It is made safe by **restricting it** in Google Cloud to my package name + SHA-1 signing fingerprint, and to the Maps SDK for Android API only.

## Google Routes API (routing + ETA)

- Endpoint: `POST https://routes.googleapis.com/directions/v2:computeRoutes`.
- Requires a **field mask** (`X-Goog-FieldMask`), e.g. `routes.duration,routes.distanceMeters,routes.polyline.encodedPolyline`. Asking only for the needed fields is required by the API, and also keeps the response small and the SKU cheaper.
- `routingPreference: TRAFFIC_AWARE` gives a traffic-based ETA (it costs more than `TRAFFIC_UNAWARE`).
- Called **only from Cloud Functions**. The key is a server key in Secret Manager, restricted to the Routes API. It never appears in the app.
- Response `duration` is a string like `"845s"`; the polyline is an encoded polyline the app decodes into coordinates.

## Stripe (test mode)

| Piece | Where | Key |
|-------|-------|-----|
| PaymentSheet UI | app (`@stripe/stripe-react-native`) | **publishable key** `pk_test_...`, public by design |
| Create / capture / cancel PaymentIntent | Cloud Functions (`stripe` Node SDK) | **secret key** `sk_test_...`, in Secret Manager |
| Webhook signature check | Cloud Functions | **webhook signing secret** `whsec_...`, in Secret Manager |

Flow: request ride → function creates the trip (`payment.status: 'requires_payment_method'`, hidden from drivers) and a PaymentIntent with `capture_method: manual`, and returns its `client_secret` → app shows PaymentSheet and confirms (the card is **authorized**, not charged) → Stripe sends **`payment_intent.amount_capturable_updated`** → `stripeWebhook` sets `payment.status: 'requires_capture'`, and only now do drivers see the trip → trip completes → function **captures** the upfront fare → Stripe sends **`payment_intent.succeeded`** → the webhook records the payment as paid (the function already recorded it after the capture succeeded; the webhook is the backup).

- **Rider closes PaymentSheet without paying (decided 2026-12-08):** the app cancels the request with the normal rider cancel (`cancelReason: 'payment_cancelled'`).
- **Cancel:** a cancelled trip cancels the PaymentIntent instead, which releases the hold. The function records `canceled` after Stripe confirms the release; `payment_intent.canceled` is the backup.
- **Declined card while searching (decided 2026-12-08):** the trip is cancelled on the first decline. On `payment_intent.payment_failed` for a `searching` trip, `stripeWebhook` cancels the trip (`cancelledBy: 'system'`, `cancelReason: 'payment_not_authorized'`) and cancels the PaymentIntent.
- **Idempotency:** the Stripe customer is created with the key `'customer-' + uid`, and each webhook event is processed once (`stripeEvents`).

Test cards (e.g. `4242 4242 4242 4242`) and the **Stripe CLI** (`stripe listen --forward-to ...`) let webhooks reach the local emulator.

**Play Store note:** for the real app, a ride is a **physical service**, so Stripe is allowed. Google Play Billing is only required for digital goods.

---

## Talking points

- Three Google keys are easy to confuse: the Expo Go key (not mine), the Maps SDK key (ships in the app, restricted) and the Routes key (server only).
- Authorize at request, capture at completion: the standard rideshare pattern.
- Why verify webhook signatures: anyone can POST to a public URL; the signature proves the event came from Stripe.

---

## Related Notes

- [Tech Stack](README.md)
- [Backend](Backend.md)
- [Config_And_Secrets](Config_And_Secrets.md)
- [Build_And_Release](Build_And_Release.md)
