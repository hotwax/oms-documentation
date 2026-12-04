---
description: Verify a Shopify order edit in HotWax Commerce and downstream fulfillment before releasing work.
---

# Verify Shopify Order Edits Before Fulfillment

Use this read-only check when a saved Shopify edit is missing from HotWax Commerce or a fulfillment system. A Shopify save confirms the storefront order changed; it does not confirm that any downstream system accepted the edit. Verify the type of edit and the affected line before asking anyone to repeat it.

{% hint style="warning" %}
If picking, packing, or shipping may have started, follow your store's escalation process with the warehouse owner before proceeding. Do not recreate the order, reimport it, adjust stock, or issue a refund merely to reconcile a display. Those actions can duplicate or reverse work that already happened.
{% endhint %}

## 1. Identify Exactly What Changed

In **Shopify admin > Orders**, open the order and check its current lines, fulfillment sections, and timeline. Record the edit type and approximate time with the time zone. For product edits, compare the affected line, SKU or variant, quantity before and after, and quantity still to fulfill. An order can contain more than one line for the same SKU, so use the source line reference when it is available.

| Shopify change | Verify independently |
| --- | --- |
| Add a product | The new line appears at the intended location with the expected quantity. |
| Increase or decrease an existing quantity | The same line has the new remaining quantity. A successful new-line addition does not verify this path. |
| Remove a line | The removed line is no longer actionable. An existing shipment or fulfillment is not undone by a line disappearing from the order view. |
| Change only the shipping address | Check the ship-to on the affected fulfillment or shipment, not just the order header. Handle an already generated label according to your warehouse procedure. |

Shopify documents product edits and their limits in [Editing orders](https://help.shopify.com/en/manual/fulfillment/managing-orders/editing-orders). The edit controls and eligible line quantities in Shopify do not define your warehouse's cutoff.

## 2. Follow the Affected Line to the Work List

1. In HotWax Commerce, open the linked order and match the exact line. Compare quantity still to fulfill, assigned location, and reservation or allocation if visible. For a split order, note which location and shipment should change and which should remain untouched.
2. Open the applicable fulfillment work list. Confirm that the item and quantity the associate would actually pick match the updated order. Check whether a pick, pack, label, or shipment already exists. If fulfillment happens in NetSuite or another warehouse system, verify the linked line and its current stage there too.
3. Classify the first mismatch: Shopify edit not saved; saved but not visible in HotWax Commerce; visible in HotWax Commerce but downstream is unchanged; or warehouse work already started. Record when you checked and use the integration's configured schedule, not a generic expected delay.
4. Send the internal support owner the order and line references, edit type, before/after quantities, locations, timestamps, and first mismatch. For an address-only issue, record whether the address matches in each system rather than copying the customer's full address into the request.

Treat a change as accepted for fulfillment only when the affected work list or warehouse owner confirms the new instruction and the original is not still actionable. For a status or billing mismatch that isn't caused by an edit, see [Fulfillment and Invoice Status Troubleshooting](fulfillment-status-troubleshooting.md).

## For Integration Owners

Identify the store's actual edit route and deployed version before diagnosing a missing change. In Shopify's [completed edit webhook](https://shopify.dev/docs/apps/build/orders-fulfillment/order-management-apps/edit-orders#step-4-subscribe-to-a-webhook), an increase to an existing line can appear in additions and a decrease in removals. These are line-level deltas, not the order's final values. Match the source line ID and confirm the current order and fulfillment quantities rather than counting entries in the webhook.

Check an address-only change separately from mixed edits. Shopify documents an address change flag in the completed edit payload from API version 2026-10. Confirm the exact editing action and notification or polling route used by the store; the presence of a field in Shopify's reference does not establish that a deployed integration handles it.

The connector's order query distinguishes ordered, current, and unfulfilled quantities. Querying those fields is not proof the deployed workflow applies edits. This guide is a source-reviewed diagnostic; it does not certify support for any edit type or a built-in lock at a particular warehouse stage.
