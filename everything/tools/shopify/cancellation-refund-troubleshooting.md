---
description: >-
  Diagnose Shopify cancellation, refund, restock, and ORDER_CANCELLED webhook
  discrepancies in HotWax Commerce.
---

# Cancellation And Refund Troubleshooting

Use this guide when an OMS cancellation appears in Shopify without a refund, a refund exists without the expected cancellation status, an inbound Shopify restock on a fulfilled line is missing in OMS, or an `ORDER_CANCELLED` webhook did not fire.

## 1. Check the Shop's Refund Setting (`SHPFY_PROC_REFUND`)

When `SHPFY_PROC_REFUND` is not set to `Y`, Shopify can still receive a refund object with line items and **no financial transactions**.

Inspect the entities in **Tools > Entity > Entities > Entity List** (see [Entity Inspection](../maarg/entity-inspection.md)):

| Entity | Filters | What to Check |
| --- | --- | --- |
| `co.hotwax.shopify.ShopifyShopSetting` | `shopId`, `settingTypeEnumId = SHPFY_PROC_REFUND` | `settingValue` (`Y` enables refund processing; absent/unset leaves it off; note v4.4.0+ migrated this from legacy shop columns). |
| `co.hotwax.shopify.ShopifyShopOrder` | `orderId`, `shopId` | Mapped `shopifyOrderId`. |
| `co.hotwax.integration.order.OrderCancelHistory` | `externalConfigId`, `orderId` | `orderItemSeqId` (`_NA_` for order-level), `orderItemChangeId`, `statusId`, `createdDate`. |
| `co.hotwax.integration.order.OrderCancelErrorHistory` | `externalConfigId`, `orderId` | Truncated error `comments` and timestamp. |

## 2. Outbound Cancellation Paths (OMS → Shopify)

- **Partial line cancellation:** The item-event receiver skips non-sales orders, already-cancelled orders, unmapped shops, Shopify-originated cancellations, and matching `OrderCancelHistory` rows. It requires mapped Shopify order and line IDs and derives the quantity from the **current OMS line** (not an event delta). Note: in Order Manager (`Items`), a feature safeguard can hide **Cancel N items** even when **Cancel order** is shown.
- **Full-order cancellation:** Uses `orderItemSeqId = _NA_` in `OrderCancelHistory`. It requests line-level refund/restock first, then order-level cancellation (applying the same refund policy to remaining captured amounts like shipping without requesting restock again). If no eligible lines remain or mappings are missing, the receiver can still write `SUCCESS` history without sending an outbound request.
- **Asynchronous processing:** Shopify processes order cancellations asynchronously—an accepted request or `SUCCESS` history does not confirm settlement until verified on the Shopify order's transactions.

## 3. Why Restock Was Skipped on Outbound Cancellation

Refunds and restocks are built independently. Outbound requests default to **no-restock** when:
- The facility belongs to the active restock-exclusion group.
- The line has an applicable preorder/backorder classification.
- The OMS facility has no Shopify location mapping (falls back to no-restock without failing the refund).

## 4. Inbound Shopify Refund on an Already-Fulfilled Line

In the reviewed Shopify connector inbound refund handlers (v4.3.27 / v4.6.7), if the Shopify order has a cancellation timestamp, the handler classifies it as `CANCEL` and only processes **unfulfilled** OMS lines. Already-fulfilled lines are **logged as skipped** rather than imported as a return. Verify variant inventory movements at the mapped facility rather than toggling `SHPFY_PROC_REFUND`.

## 5. Missing `ORDER_CANCELLED` Webhook After Import

If a Shopify cancellation updated OMS but downstream subscribers missed the webhook:

1. Check **Order Status History** in Order Manager: OMS emits `ORDER_CANCELLED` only when the **order header** moves to Cancelled (item-only cancellations do not emit this topic).
2. In [Data Manager Imports](../maarg/data-manager-imports.md), check whether the shop's import config had `enableDataFeed = Y` when the import ran—otherwise the order updates without triggering data-feed webhooks.
3. In [System Messages](../maarg/system-messages.md), search `WebhookNotification` for topic `ORDER_CANCELLED`, matching `eventSourceId` and subscriber. Note: in the reviewed Maarg Util sender (v4.3.6), any returned HTTP response (even non-2xx) can leave the message marked `Sent`, so inspect response logs if the subscriber didn't process it.

## Common Symptoms

| Symptom | Likely Cause |
| --- | --- |
| Cancelled in Shopify, no money refunded | `SHPFY_PROC_REFUND` is unset/not `Y`, or suggested-refund/payment step returned a Shopify user error (`OrderCancelErrorHistory`). |
| `SUCCESS` history, but Shopify not cancelled | Asynchronous Shopify job still running/failed, or full-order path skipped because no eligible lines/mappings existed. |
| Refund succeeded, stock not restocked | Facility in restock-exclusion group, preorder/backorder item, or missing Shopify location mapping. |
| Inbound Shopify restock missing in OMS | Fulfilled line hit `CANCEL` branch and was skipped instead of imported as a return. |
| No downstream `ORDER_CANCELLED` webhook | Item-only cancel (not header), `enableDataFeed != Y` on import, or non-2xx HTTP response still marked `Sent`. |
