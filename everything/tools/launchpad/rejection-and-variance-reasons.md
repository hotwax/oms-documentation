---
description: >-
  Configure Company rejection reasons, manual inventory variance reasons
  (IID_REASON), and NetSuite variance sync (IA_VAR_NETSUITE).
---

# Manage Rejection Reasons And Variance Sync

Use this guide when a rejection or variance reason is missing from an app, triggers the wrong inventory effect, or fails to sync to NetSuite.

## Reason Families

| Purpose | Where It Lives | Notes |
| --- | --- | --- |
| Order fulfillment / BOPIS rejection | Company App **Rejection Reasons** (`/rejection-reasons`) | Uses a rejection variance type; associated via `FF_REJ_RSN_GRP` or `BOPIS_REJ_RSN_GRP`. |
| Manual stock variance (e.g., Cycle Count **Variance** tab) | OMS `IID_REASON` enums | Separate from rejection reasons (e.g., manual damage vs. rejection damage are distinct enums). |
| NetSuite variance export eligibility | Company App **NetSuite > Inventory variances** | Controls membership in `IA_VAR_NETSUITE`. |
| NetSuite variance transfer location | **Transfer inventory** on that NetSuite page | Sets a NetSuite facility/location ID keyed by reason ID (not an account/reason selector). |

*(The legacy [OFBiz Webtools variance-reason import](../ofbiz/inventory/README.md) does not apply to Maarg/Moqui.)*

## Rejection Reasons in Company App (`/rejection-reasons`)

Under **Settings** in the Company App navigation menu, open **Rejection Reasons** (a sibling of **Settings**, not inside it). All three tabs (**Fulfillment**, **BOPIS**, **Order Manager**) share the same underlying reason list:

- **App visibility:** **Fulfillment** toggles membership in `FF_REJ_RSN_GRP`; **BOPIS** toggles `BOPIS_REJ_RSN_GRP` (`thruDate` is set when disabled). **Order Manager** has no enable/disable toggle in Company v2.8.0.
- **Variance types (OMS rejection service):**
  - `REPORT_NO_VAR`: skips recording an inventory variance after order reservation/reallocation.
  - `REPORT_VAR`: records variance for the item's rejected quantity (or component-adjusted quantity for kits).
  - `REPORT_ALL_VAR`: records variance from `lastInventoryCount` when positive.
  - Recorded variances apply a negative ATP delta; QOH reduction depends on the service's `updateQOH` input (defaults to `false`).
- **List & date limits:** Company fetches up to **100 reasons**, **20 types**, and **200 memberships per group** without pagination. If a fetch fails, the screen can display **No rejection reasons found** or show toggles off—verify via REST before recreating. Also, the toggle UI treats missing `thruDate` as enabled without evaluating future `fromDate` intervals.

### Creating, Editing, and Deleting Reasons

- **Create (`+`):** IDs must be ≤ 20 characters and unique across all backend enums. Newly created reasons are **not** automatically enabled for Fulfillment or BOPIS—toggle group memberships separately.
- **Edit:** `… > Edit name and description` edits text (`Save`), while selecting a **Variance type** chip saves immediately.
- **Reorder:** Dragging rows prompts a **Save** toast; saves individual reason-enum sequences (group membership sequences are separate).
- **Delete (`… > Remove reason`):** Calls `DELETE` on the shared master enumeration (not an archive). Disable the Fulfillment/BOPIS toggle instead unless retiring an unused enum.

## NetSuite Variance Sync & Transfer Mapping

In Company App, open **NetSuite > Products and Inventory > Inventory variances** (requires a configured NetSuite Product Store):

- This screen loads `IID_REASON` enums from Company's reference cache (check **Settings > Data Fetch Status** if stale).
- Checking a reason immediately updates `IA_VAR_NETSUITE` group membership; clearing it expires the membership. (Note: the NetSuite adjustment variance feed also includes eligible rejection-type rows separately.)
- **Transfer inventory** maps a NetSuite facility ID (`Transfer location`) to the reason ID. **Caution:** clicking the `×` close icon on a saved mapping chip deletes the mapping immediately.

## Manual Variances from Cycle Count App (**Variance** Tab)

When an operator logs a variance under Cycle Count's **Variance > Log Variance** (Scan or Hand Count mode):

- **Add** sends positive units and **Remove** sends negative units (delta, not target balance).
- **Creates a Physical Inventory record, not a count session:** It will not appear in **Counts** or **Closed** counts. For nonzero QOH/ATP changes, OMS creates `InventoryItemVariance` and `InventoryItemDetail`.
- **`VAR_EQUAL_QOH_ATP`:** Sets QOH target to `existing ATP + signed quantity`, so QOH can change differently from ATP (even on `0` input if QOH ≠ ATP). If both computed diffs are `0`, no variance/detail row is written.
- **NetSuite export:** The NetSuite inventory-adjustment variance feed emits **Adjust Qty By** from the variance's **ATP** field for eligible rejection types and `IA_VAR_NETSUITE` manual reasons.

## Backend Inspection

Inspect raw enums and memberships via [REST API Explorer](../maarg/rest-api-explorer.md) (`GET /admin/enums`, `GET /admin/enumTypes`, `GET /admin/enumGroups/{enumerationGroupId}/members`) or [Entity Inspection](../maarg/entity-inspection.md).
