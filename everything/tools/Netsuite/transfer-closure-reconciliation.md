---
description: Reconcile NetSuite transfer-line closure, OMS fulfillment closure, receipts, and outbound closure/discrepancy feeds.
---

# Reconcile Transfer Closure And Receipts

Use this guide when a transfer line is closed in NetSuite while OMS still shows open work, or when a partially shipped transfer line moves to `ITEM_CANCELLED` and later receipts are skipped (NetSuite connector 3.3.11 / OMS 3.3.8 / Poorti 3.3.9).

## 1. Identifier & Job Mapping

- **Warehouse transfer closure import (`NS_TO_WH_CANCEL_ITEM` / `import_NetSuiteWhTransferOrderCancellation`, seeded paused):** Resolves the order and line via `OrderHeader.externalId` and `OrderItem.externalId`.
- **Receipt import:** Resolves the order via `NETSUITE_ORDER_ID`.
- Check existing runs/records in [Service Jobs](../maarg/service-jobs.md), [Data Manager Imports](../maarg/data-manager-imports.md), [System Messages](../maarg/system-messages.md), and [Entity Inspection](../maarg/entity-inspection.md).

## 2. How NetSuite Line Closure Affects OMS (`NS_TO_WH_CANCEL_ITEM`)

1. Accepts rows where `closed` is `true` or omitted/null (skips rows where `closed` is present and not `true`).
2. Sums OMS `SHIPMENT_SHIPPED` quantities and calculates the unshipped remainder.
3. If the remainder is positive, records `cancelQuantity` (plus an item-change delta), releases reservations, and transitions the **item** to `ITEM_CANCELLED`. (Already-cancelled items return without recalculating `cancelQuantity`.)
4. **Why later receipts fail/skip silently:** Poorti rejects receiving against `ITEM_CANCELLED` or `ITEM_COMPLETED` items, and the NetSuite receipt-import wrapper skips those lines without raising an error—so a clean receipt-import run does not mean the line was received.

If a prior receive request timed out, check [Receiving Discrepancies](../launchpad/receiving/README.md#a-receive-action-failed-or-timed-out) before retrying.

## 3. OMS Fulfillment Closure vs. NetSuite Closure

Closing fulfillment in OMS calculates the unshipped remainder too, but picks the next item status from the transfer's configured status flow (`TO_Fulfill_And_Receive` vs. `TO_Fulfill_Only`) rather than unconditionally marking it `ITEM_CANCELLED`.

## 4. Outbound OMS → NetSuite Feeds

| Feed | Selection & Output Rules |
| --- | --- |
| Completed transfer item (`hcClosed`) | Requires `ORDER_COMPLETED` and excludes `TO_Fulfill_Only` (an individually completed line on an open order is excluded; specific-order filter still combines with completion-date filter). |
| Cancelled transfer item (`closed`) | Uses `TO_Fulfill_And_Receive` or `TO_Fulfill_Only` and cancellation history; requires a specific order or job cursor start date. |
| Saved receipt export | Requires linked shipment/item records, an outbound transfer shipment with external ID, and no prior receipt-export history (does not exclude receipts if the order/item later completed/cancelled). **Note:** export history is written during feed generation before the message queues. |
| Completed-order discrepancy | Requires `ORDER_COMPLETED`, `TO_Fulfill_And_Receive` or receive-only flow, `NETSUITE_ORDER_ID`, and no prior per-line reconciliation history (excludes cancelled orders; records line history even when no discrepancy row is sent). |
