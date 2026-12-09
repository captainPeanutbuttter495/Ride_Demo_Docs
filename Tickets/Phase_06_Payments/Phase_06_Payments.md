---
title: "Phase 6: Payments"
updated: 2026-12-09
status: draft
tags: [tickets, phase-6, stripe, payments, webhook]
---

# Phase 6: Payments

**Goal: the rider's card is authorized when they request and captured when the trip completes, all in Stripe test mode.** This phase replaces the payments stub with the designed flow.

*(planned)* · Tier: **Plus** (first one to build) · Needs: [Phase_04_Trip_Lifecycle](../Phase_04_Trip_Lifecycle/Phase_04_Trip_Lifecycle.md) · Next: [Phase_07_Hardening](../Phase_07_Hardening/Phase_07_Hardening.md)

---

## Scope

**In:** Stripe customer and PaymentIntent, PaymentSheet, `stripeWebhook`, capture, cancel, `stripeEvents`, removing the stub.

**Out:** live mode, refunds, saved-card management, the declined-card system cancel (Phase 7).

> **Check first:** confirm `@stripe/stripe-react-native` runs in the current Expo Go. If it does not, the development build from [Phase_09_Dev_Build_And_Background_Location](../Phase_09_Dev_Build_And_Background_Location/Phase_09_Dev_Build_And_Background_Location.md) has to come before this phase.

---

## Checklist

### Setup
- [ ] Stripe test account; `sk_test_...` and `whsec_...` in `functions/.secret.local`; publishable key in `.env`.
- [ ] `stripe listen --forward-to <emulator URL>/stripeWebhook` working.

### Server
- [ ] `stripeClient`: create, capture and cancel with idempotency keys (`customer-{uid}`, `request-{tripId}`, `capture-{tripId}`, `cancel-{tripId}`).
- [ ] `requestRide`: Stripe customer on first ride, manual-capture PaymentIntent with `tripId` and `riderId` metadata, trip created as `requires_payment_method`, client secret returned.
- [ ] `stripeWebhook`: POST only, raw-body signature check, live-mode events rejected.
- [ ] Webhook transaction: `stripeEvents/{evt_id}` dedupe, never-backwards payment status, `amount_capturable_updated` sets `requires_capture`.
- [ ] Backup writes for `payment_intent.succeeded` and `payment_intent.canceled`.
- [ ] `completeTrip`: capture after the status commit; `succeeded` on success, `failed` and `payment_failed` on failure.
- [ ] Cancel paths call Stripe cancel after commit and write `canceled` only on success.
- [ ] Stripe errors wrapped as `payment_failed`.

### App
- [ ] `StripeProvider` and `src/features/payments` with PaymentSheet and a fare summary.
- [ ] Request flow: `requestRide`, then PaymentSheet with the client secret, then the searching state.
- [ ] Closing PaymentSheet without paying cancels the trip with `payment_cancelled`.
- [ ] Trip Complete shows the charged amount and payment status.

### Data
- [ ] `stripeEvents` rules (deny all) and `expireAt` set to 30 days.
- [ ] **Remove `PAYMENTS_STUB`** and every branch that reads it.

### Tests
- [ ] Functions tests with Stripe mocked: bad signature rejected, duplicate event ignored, status never moves backwards.
- [ ] Manual run with test card `4242 4242 4242 4242`: authorize, complete, see the capture in the Stripe dashboard.
- [ ] Manual run: cancel after authorize and see the PaymentIntent canceled.

---

## Definition of Done

- A driver sees a request only after the card is authorized.
- Completing the trip captures the fare; cancelling releases it.
- Replaying a webhook event changes nothing.
- The stub is gone from the code.

---

## Docs To Follow

- [Stripe_Webhook](../../API_Endpoints/HTTPS/Stripe_Webhook.md) · [Request_Ride](../../API_Endpoints/Callable/Request_Ride.md) · [Complete_Trip](../../API_Endpoints/Callable/Complete_Trip.md) · [Update_Trip_Status](../../API_Endpoints/Callable/Update_Trip_Status.md)
- [Stripe_Events_Model](../../Database/Stripe_Events/Stripe_Events_Model.md) · [Stripe_Events_Security_Rules](../../Database/Stripe_Events/Stripe_Events_Security_Rules.md) · [Stripe_Events_Queries_And_Indexes](../../Database/Stripe_Events/Stripe_Events_Queries_And_Indexes.md)
- [06-Dynamic-Diagrams](../../Architecture/06-Dynamic-Diagrams.md) (flows 1 and 4)
- [External_Services](../../Tech_Stack/External_Services.md) · [Config_And_Secrets](../../Tech_Stack/Config_And_Secrets.md)

---

## Talking Points

- Authorize first, capture at completion: the rider is never charged for a ride that did not happen.
- Only the webhook makes a trip visible to drivers, so an unpaid request can't be accepted.
- Every Stripe call has an idempotency key, and every webhook event ID is stored, so retries are safe on both sides.
- Payment status only moves forward, so a late or out-of-order webhook can't undo a newer state.

---

## Related Notes

- [Tickets](../README.md)
- [Phase_05_Live_Tracking_And_ETA](../Phase_05_Live_Tracking_And_ETA/Phase_05_Live_Tracking_And_ETA.md)
- [Phase_07_Hardening](../Phase_07_Hardening/Phase_07_Hardening.md)
