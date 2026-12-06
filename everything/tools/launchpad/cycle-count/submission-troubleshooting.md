---
description: >-
  Diagnose missing or stale quantities between Cycle Count sessions, Track
  progress, and head-office review in the Cycle Count App.
---

# Troubleshoot Cycle Count Submission And Progress

Use this guide when a session appears submitted in the Cycle Count App, but **Track progress** shows stale quantities, unexpected uncounted products, or won't let you submit the count for review.

{% hint style="warning" %}
Do not run **Clear local inventory data**, clear browser storage, or sign out on the counting device before reconciling the counts in OMS—**Clear local inventory data** deletes unsynced count records and scans on that device. Also avoid tapping a session row to inspect it: opening a counting session starts background sync and acquires an active-session lock.
{% endhint %}

## Why Submitted Sessions Show Stale Progress

- **Session status updates independently of item sync:** In Cycle Count App v5.2.1 ([`SessionCountDetail.vue`](https://github.com/hotwax/inventory-count/blob/031fe43c6427005babad591379c6147aa303c7d6/src/views/SessionCountDetail.vue)), requesting final item synchronization and marking a session **Submitted** are separate calls. Seeing **Session submitted successfully** does not wait for all background item sync calls to finish.
- **Re-entering Track progress can append stale rows:** In v5.2.1 ([`CountProgressReview.vue`](https://github.com/hotwax/inventory-count/blob/031fe43c6427005babad591379c6147aa303c7d6/src/views/CountProgressReview.vue)), navigating out of and back into **Track progress** fetches data on entry and can append items to existing arrays or leave partial data if a read fails.

## Inspect Progress Without Locking a Session

1. Open **Counts** for the facility using an account with `COMMON_ADMIN`, `INV_COUNT_ADMIN`, or `INVCOUNT_APP_VIEW` (`Assigned` and `Pending review` require `COMMON_ADMIN` or `INV_COUNT_ADMIN`).
2. Select **Review progress** on an **In progress** count (or **Preview count** on a **Created** count; preview requires `PREVIEW_COUNT_ITEM`, `COMMON_ADMIN`, or `INV_COUNT_ADMIN`). Do not select **Start counting** or click an individual row in **Sessions**.
3. Wait for item loaders to finish; if **Something Went Wrong** appears, do not treat empty tabs as zero counts.
4. Expand each counted product to inspect its contributing sessions and last-updated timestamps, and compare them against the device's recorded quantities.

## How Track Progress Fields Are Calculated

| Tab / Field | Actual Behavior (v5.2.1) |
| --- | --- |
| **Sessions** | Shows each contributing session's status. Server totals include all active non-voided sessions (not only `Submitted` ones) and exclude `Voided` sessions. |
| **Products counted** | Number of rows in **Counted** (excludes **Undirected** rows in a directed count)—not total units counted. |
| **System quantity / Variance** | Visible only with `COMMON_ADMIN`, `INV_COUNT_ADMIN`, or `INV_CNT_VIEW_QOH`. Zero values can render as `-` because of the display fallback. |
| **Counted vs. Uncounted (directed)** | Server **Track progress** puts `0`-quantity items under **Counted**, whereas the local session can show `0` under **Uncounted**. |
| **Uncounted (hard count)** | Facility products returned by inventory lookup that are not in the counted set. |
| **Undirected** | Products scanned outside a directed count's requested list. |

## Why "Submit for Review" Is Blocked or Actions Behave Unexpectedly

- **Submission checks (`COMMON_ADMIN`, `INV_COUNT_ADMIN`, or `INV_COUNT_SUBMIT`):** Requires the count to be **In progress**, all item loaders finished, no remaining requested items, and no sessions left in `Created` or `In Progress` (`Voided` sessions pass readiness).
- **Destructive review actions:** **Mark selected as Out of Stock** writes `0` quantities for selected uncounted items—only use it after confirming items are physically absent and item sync is complete. **Discard**, **Skip**, and session **Re-open** mutate count state.
- **Head-office review vs. Close:** In **Pending review**, **Accept** applies the proposed variance to inventory immediately when the request succeeds; closing the count does not act as an extra approval gate for items already accepted.
- **Run Diagnostics:** Checks local storage, identifiers, worker setup, and backend config—it does **not** verify whether a session's scanned quantities reached OMS.

## Next Steps

- **OMS session items match device counts, but UI differs:** Wait for loaders or inspect the count, sessions, and items via [Entity Inspection](../../maarg/entity-inspection.md) instead of re-entering Track progress repeatedly.
- **Device scans never reached OMS:** Keep the original counting device intact and inspect [Cycle Count Import](import-troubleshooting.md) / [System Messages](../../maarg/system-messages.md) or escalate with count ID, session ID, product IDs, and device quantities.
- **Already submitted or closed with wrong quantities:** Reconcile exported results using [Cycle Count Export Troubleshooting](export-troubleshooting.md).
