---
title: "Status History Model"
updated: 2026-12-08
status: draft
tags: [database, firestore, trips, status-history]
---

# Status History Model

An append-only **audit trail** of every status change on a trip, stored as a subcollection under the trip. It answers "who cancelled this, and when?" and is the first place to look when debugging a stuck trip.

*(planned)*

---

## Path and Document ID

| | |
|---|---|
| Path | `trips/{tripId}/statusHistory/{entryId}` |
| Doc ID | Auto ID |
| Written | In the **same transaction** as each status change on the parent trip |
| Lifetime | Never edited. Retention follows the parent trip: a **Known gap, to settle before a Play Store submission** (not built for the demo; see [Data Model](../../Database_Overview.md)). |

---

## Fields

| Field | Type | Required | Written by | Notes |
|-------|------|----------|------------|-------|
| `from` | `TripStatus` \| null | yes | functions | `null` for the creation entry |
| `to` | `TripStatus` | yes | functions | The new status |
| `byUid` | string | yes | functions | Caller's uid, or `'system'` for `cancelStaleRequests` and for `stripeWebhook` cancelling a declined card |
| `byRole` | `'rider' \| 'driver' \| 'system'` | yes | functions | |
| `reason` | string \| null | yes | functions | e.g. `no_driver`, `payment_not_authorized`, `rider_cancelled`, `payment_cancelled` |
| `at` | timestamp | yes | functions | Server timestamp |

```ts
export interface StatusHistoryDoc {
  from: TripStatus | null;
  to: TripStatus;
  byUid: string;            // uid or 'system'
  byRole: 'rider' | 'driver' | 'system';
  reason: string | null;
  at: Timestamp;
}
```

---

## Example: a request that timed out

`trips/Xk2.../statusHistory/*`

```json
[
  { "from": null,        "to": "searching", "byUid": "k3Jd8sQ2xYb9LmN4F2A", "byRole": "rider",  "reason": null,        "at": "2026-12-10T18:05:40Z" },
  { "from": "searching", "to": "cancelled", "byUid": "system",              "byRole": "system", "reason": "no_driver", "at": "2026-12-10T18:08:00Z" }
]
```

The cancel lands up to a minute after `requestExpiresAt` (18:07:40), because `cancelStaleRequests` runs every minute.

---

## Relationships

```mermaid
%%{init: {'theme': 'base', 'flowchart': {'useMaxWidth': true}, 'themeVariables': {'primaryColor': '#438DD5', 'primaryTextColor': '#fff', 'lineColor': '#666', 'fontSize': '14px'}}}%%
erDiagram
    TRIPS ||--|{ STATUS_HISTORY : "subcollection"
    USERS |o--o{ STATUS_HISTORY : "byUid (or system)"

    STATUS_HISTORY {
        string entryId PK "auto id"
        string from "previous status, null on create"
        string to "new status"
        string byUid FK "ref users, or system"
        string byRole "rider | driver | system"
        string reason "optional"
        timestamp at "server timestamp"
    }
```

### Legend

| Notation | Meaning |
|----------|---------|
| `\|\|--\|{` | Every trip has at least one entry (its creation) |
| `\|o--o{` | An entry has zero or one user (none when `byUid` is `system`) |
| `FK` | Stored reference, not enforced by Firestore |

All *(planned)*.

---

## Who Writes, Who Reads

| Actor | Read | Write |
|-------|------|-------|
| Trip's rider and assigned driver | yes | no |
| Everyone else | no | no |
| Cloud Functions | yes | create only (by convention) |

---

## Talking Points

- **Why a subcollection and not an array on the trip?** The array would grow the trip doc on every change, and every listener would re-download it. A subcollection is read only when someone asks for it.
- **Why in the same transaction?** If the status write succeeds and the history write fails (or the reverse), the audit trail lies. A transaction makes both happen or neither.
- It's a small version of **event sourcing**: the trip doc is the current state, the history is the log of events that produced it.

---

## Related Notes

- [Status_History_Security_Rules](Status_History_Security_Rules.md)
- [Status_History_Queries_And_Indexes](Status_History_Queries_And_Indexes.md)
- [Trips_Model](../Trips_Model.md)
- [Trips_State_Machine](../Trips_State_Machine.md)
- [Data Model](../../Database_Overview.md)
