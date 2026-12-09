---
title: "Users Security Rules"
updated: 2026-12-08
status: draft
tags: [database, firestore, users, security-rules]
---

# Users Security Rules

Planned `firestore.rules` for `users/{uid}`. A user can only see and edit their own document, and only the fields the client owns. Cloud Functions use the Admin SDK, which **bypasses rules**, so server-owned fields are protected simply by never letting the client write them.

*(planned)*

---

## Rules

```js
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function signedIn() { return request.auth != null; }
    function isSelf(uid) { return signedIn() && request.auth.uid == uid; }

    match /users/{uid} {
      allow read: if isSelf(uid);

      allow create: if isSelf(uid)
        && request.resource.data.keys().hasOnly(
             ['role', 'displayName', 'activeTripId', 'stripeCustomerId', 'createdAt', 'updatedAt'])
        && request.resource.data.role in ['rider', 'driver']
        && request.resource.data.displayName is string
        && request.resource.data.displayName.size() <= 40
        && request.resource.data.activeTripId == null
        && request.resource.data.stripeCustomerId == null
        && request.resource.data.createdAt == request.time
        && request.resource.data.updatedAt == request.time;

      allow update: if isSelf(uid)
        && request.resource.data.diff(resource.data).affectedKeys()
             .hasOnly(['role', 'displayName', 'updatedAt'])
        && request.resource.data.role in ['rider', 'driver']
        && request.resource.data.displayName is string
        && request.resource.data.displayName.size() <= 40
        && request.resource.data.updatedAt == request.time
        && (request.resource.data.role == resource.data.role
            || resource.data.activeTripId == null);

      allow delete: if false;
    }
  }
}
```

---

## Line by Line

| Rule | Why |
|------|-----|
| `allow read: if isSelf(uid)` | Users never read each other's docs. Names reach the other party through the trip. |
| `keys().hasOnly([...])` on create | Blocks extra fields (e.g. `isAdmin: true`). |
| `activeTripId == null`, `stripeCustomerId == null` on create | The client may create the fields but only empty; only functions fill them. |
| `createdAt == request.time` | Forces `serverTimestamp()`. A phone can't backdate its account. |
| `diff(...).affectedKeys().hasOnly(['role','displayName','updatedAt'])` | On update, the client may change only these three. Any attempt to touch `activeTripId` or `stripeCustomerId` is denied. |
| `role` unchanged **or** `activeTripId == null` | No switching rider to driver in the middle of a trip. |
| `allow delete: if false` | Account deletion would go through a function that also cleans up the user's trips and location. The Play Store requires an in-app deletion path for apps that create accounts. What a deletion removes, and whether anonymous-only accounts count, is a **Known gap, to settle before a Play Store submission** (not built for the demo; see [Data Model](../Database_Overview.md)). |

---

## Rule Tests (Firestore emulator, `@firebase/rules-unit-testing`)

| # | Case | Expected |
|---|------|----------|
| 1 | Signed-in user creates own doc with role `rider`, nulls, server timestamps | allowed |
| 2 | Unauthenticated create | denied |
| 3 | User A reads user B's doc | denied |
| 4 | Create with `activeTripId: 'abc'` | denied |
| 5 | Create with an extra field `isAdmin` | denied |
| 6 | Create with role `admin` | denied |
| 7 | Update own `displayName` | allowed |
| 8 | Update own `activeTripId` | denied |
| 9 | Switch role while `activeTripId` is set | denied |
| 10 | Switch role while idle | allowed |
| 11 | Delete own doc | denied |

---

## Related Notes

- [Users_Model](Users_Model.md)
- [Users_Queries_And_Indexes](Users_Queries_And_Indexes.md)
- [Trips_Security_Rules](../Trips/Trips_Security_Rules.md)
- [Data Model](../Database_Overview.md)
- [Testing](../../Tech_Stack/Testing.md)
