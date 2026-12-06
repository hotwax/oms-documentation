---
description: >-
  Fix wrong quantities, voided sessions, and cancelled counts in Cycle Count App,
  and choose safely between adding a session vs. creating a new recount.
---

# Diagnose Cycle Count Corrections And Recounts

Use this guide when a cycle count has a wrong quantity, a session needs to be excluded, an assigned count was closed unexpectedly, or you need a recount.

## Check Existing Records Before Changing Anything

Inspect the count, sessions, and decisions first using the REST endpoints (see [REST API Explorer](../../maarg/rest-api-explorer.md)):

| Endpoint | What It Shows |
| --- | --- |
| `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}` | Count facility, type, and lifecycle status |
| `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}/sessions` | Every session ID and status (including `SESSION_VOIDED`) |
| `GET inventory-cycle-count/cycleCounts/sessions/{inventoryCountImportId}/items` | Saved item rows (`importItemSeqId`, `quantity`, `systemQuantityOnHand`) |
| `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}/reviews` | Aggregated review quantities across non-voided sessions |
| `GET inventory-cycle-count/varianceDecisions` | Saved `APPLIED` / `SKIPPED` decisions (`workEffortId` + `facilityId` + `productId`) |

If a `varianceDecisions` record is already `APPLIED`, inventory movements have already posted—closing or rejecting other items will not reverse them.

## Review Actions (`Pending review`)

In **Pending review** (`COMMON_ADMIN` or `INV_COUNT_ADMIN`), expand a product and open the session row's menu (`Edit Count` and `Remove from count` are only shown before a decision is recorded):

- **Edit Count:** In Cycle Count App v5.2.1, saving writes the new total into the **first returned item row** for that product and session—it does **not** redistribute across multiple rows. If the session has multiple item rows for the same SKU (e.g., `3` and `2`), editing the total to `4` can leave `4` and `2` (`6` total). Check `/items` before editing if multiple rows exist, and reload after saving.
- **Remove from count:** Although the confirmation dialog reads `Remove session from count`, it only deletes the fetched counted-item rows for that **selected product in that selected session** (not the whole session or other sessions). Note it deletes only the fetched page of rows rather than paginating.

## Store Session Actions (`v5.4.1` Scan Removal & Hand Count)

- **Removed scans stay in Counted with 0 Units (v5.4.1):** Removing a scan adds a negative scan event rather than deleting the product or clearing its counted marker, so a directed item can remain under **Counted** with `0 Units` instead of returning to **Uncounted**:
  - `Only this scan`: adds a negative event for that scan's quantity.
  - `All scans of this SKU`: negates already-aggregated positive events matching that scanned value in the current session's device list (does not affect other devices or sessions).
- **Correcting via Hand count (active directed session, v5.4.1):** Open **Add hand-counted items** → **Hand count** (switch to **Counted** or **Assigned**), enter the desired **session total** (not a +/- delta), and save once. Wait for **Saved on this device. Waiting to sync.** to finish syncing before submitting.
- **Discard vs. Re-open session:** **Discard** marks the session `SESSION_VOIDED` (excluded from review totals, though item rows remain in DB) and triggers final sync without waiting for server confirmation. **Re-open session** returns a submitted session to counting and acquires a lock, but does **not** reverse already-applied review decisions or inventory movements.

## Assigned `Close` vs. Pending Review `Close count`

- **Assigned detail → `Close`:** Cancels the run—fetches session headers, marks them `SESSION_VOIDED`, and sets the count status to `CYCLE_CNT_CNCL` in separate requests (if one fails, statuses can diverge).
- **Pending review → `Close count`:** Completes the review lifecycle (and can accept/reject outstanding items first).

## Additional Session vs. Separate Recount

- **Add a session (`New session`) in an existing In Progress run:** Creates a new `Created` session under the **same `workEffortId`**. For directed counts with existing sessions, it copies requested products from the **oldest** session (even if voided) without copying counted quantities. Because non-voided sessions are summed together, counting the same stock again in a new session **adds** to earlier sessions rather than replacing them.
- **Create a separate recount (`Create count`):** Creates a new `workEffortId` (uploads a generated CSV asynchronously; reuse of a `Created` count name appends items rather than replacing). In the app, `Select all` fetches the full matching set and `Show selected only` lets you verify selections before submitting.
