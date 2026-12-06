---
description: >-
  Reconcile Cycle Count session items, review decisions, and posted inventory
  movements via the Cycle Count and OMS REST APIs.
---

# Verify Cycle Count Results And Adjustments

Use this guide to trace three separate stages of a cycle count: what stores counted, what a reviewer decided (`APPLIED` vs. `SKIPPED`), and what inventory movement actually posted to OMS.

Check installed contracts in **Developer > REST APIs** (`inventory-cycle-count` and `oms`) via [REST API Explorer](../../maarg/rest-api-explorer.md).

## 1. Locate the Count (`workEffortId`)

- **By ID:** `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}` — confirm `facilityId`, `workEffortName`, `workEffortPurposeTypeId`, `statusId`, and start/completion dates.
- **By search:** `GET inventory-cycle-count/cycleCounts/workEfforts` filtered by `facilityId`, `keyword`, and status. Note that this endpoint defaults to Created and In Progress counts, so include later statuses when checking `Pending review` or `Closed` counts (`Closed` in the app also includes cancelled counts). Pagination uses zero-based `pageIndex` (`pageSize=20` by default) and returns `cycleCounts` + `cycleCountsCount`.

## 2. Read Saved Review Decisions

Read `GET inventory-cycle-count/varianceDecisions` filtered by `workEffortId` and `facilityId` (optionally add `productId`). The unique key is `workEffortId` + `facilityId` + `productId`.

| Field | Notes |
| --- | --- |
| `countedQuantity`, `systemQuantity`, `varianceQuantity` | Values saved at review time. **Gotcha:** In Cycle Count App v5.2.1, `systemQuantity` is populated from current `quantityOnHand` when the review is submitted, not necessarily the count-time snapshot (`systemQuantityOnHand`). Do not recompute `countedQuantity - systemQuantity` and assume it matches `varianceQuantity`. |
| `decisionOutcomeEnumId` | `APPLIED` (triggers inventory adjustment) or `SKIPPED` (no stock movement). |
| `decisionReasonEnumId`, `reasonDescription` | Recorded variance reason. |
| `decidedByUserLoginId`, `decidedDateTime` | Reviewer and decision timestamp (distinct from store counter and scan time). Note: this view exposes no `lastUpdatedStamp`. |
| `inventoryItemId`, `physicalInventoryId` | Bridge keys used to look up posted inventory movements when `APPLIED`. |

**SKU mapping:** `varianceDecisions` does not include a dedicated SKU field. Read `GET oms/products/{productId}/identifications` and filter by your configured identifier type and validity dates.

## 3. Reconcile Counted Items & Sessions

To inspect what contributed to the review numbers:

1. Read `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}/reviews` (and `/reviews/count`) for aggregated review rows across non-voided sessions (`quantity`, max captured `systemQuantityOnHand`, live `quantityOnHand`, `proposedVarianceQuantity`, and `extendedUnitCost` / `extendedPrice` based on proposed variance).
2. Read `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}/sessions` to get each `inventoryCountImportId` and status (the review aggregation excludes `SESSION_VOIDED`).
3. Read `GET inventory-cycle-count/cycleCounts/sessions/{inventoryCountImportId}/items` (and `/items/count`) for per-session item rows (`inventoryCountImportId` + `importItemSeqId`, `quantity`, `systemQuantityOnHand`, `countedByUserLoginId`, `createdDate`). Always filter by `facilityId` and deduplicate by `inventoryCountImportId` + `importItemSeqId`, because the endpoint joins inventory records and can repeat rows across facilities.

## 4. Reconcile Posted Inventory Movements

For `APPLIED` decisions with `inventoryItemId` and `physicalInventoryId`:

- Read `GET oms/inventoryItem/{inventoryItemId}/detail?physicalInventoryId={id}` (or `GET oms/products/{productId}/facilities/{facilityId}/inventoryDetail?physicalInventoryId={id}`).
- Deduplicate movement rows by `inventoryItemId` + `inventoryItemDetailSeqId`.
- Check `quantityOnHandDiff`, `availableToPromiseDiff`, `effectiveDate`, `createdStamp`, and joined decision context (`cycleCountDecisionWorkEffortId`, `cycleCountDecisionReasonEnumId`, `cycleCountDecisionOutcomeEnumId`, `cycleCountDecidedDateTime`).
- Optionally read `GET oms/inventoryItem/{inventoryItemId}/variances?physicalInventoryId={id}` for variance records (do not sum `variances` and `detail` rows together).

**Common discrepancies:**
- **`APPLIED` with `0` variance:** No nonzero movement row is created.
- **Physical-inventory header exists without detail rows:** A `physicalInventoryId` header can be created even if an item lookup fails and omits an item from adjustment; always verify `InventoryItemDetail` rows.
- **`SKIPPED` decision:** Recorded for audit without creating an inventory movement.
- **Pagination:** List endpoints return `X-Total-Count`, `X-Page-Index`, `X-Page-Size`, and `X-Page-Max-Index` headers (`pageIndex` starts at `0`).

For CSV downloads from the app UI, see [Cycle Count Export Troubleshooting](export-troubleshooting.md). For creating recounts, see [Cycle Count Import And Recount Troubleshooting](import-troubleshooting.md).
