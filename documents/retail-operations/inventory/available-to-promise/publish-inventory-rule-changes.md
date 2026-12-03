---
description: Apply product changes to sourcing rules on demand and verify the resulting sellable inventory in Shopify.
---

# Publish inventory rule changes to Shopify

Run sourcing rules on demand when a product change needs to affect sellable inventory before the next scheduled rule run. For example, if a shipping rule releases store stock a set number of days after launch, import the revised launch date, then run that rule group to recalculate which stores can ship the product.

Use this workflow when HotWax Commerce publishes the affected inventory channel to Shopify. Identify the Shopify connection, its HotWax product store, the affected products and variants, and the Shopify location mapped to the channel.

## 1. Update the product

Choose the system where you maintain the attribute used by the rule.

### Update in Shopify and sync to HotWax

1. In Shopify admin, open the product or variant and save the tag or metafield that the sourcing rule uses. For a lifecycle date, confirm that the Shopify metafield is mapped to the intended calendar field for this connection.
2. In the **Company** app, open `Shopify`, select the connection, and open `Product sync`.
3. Start an update sync using either option:
   * **Sync the regular update window.** Open `Product sync jobs` > `Queue update requests`, then select `Run now`.
   * **Sync selected products.** Under `Custom request`, select `Sync specific products`. Find and select the affected products, then select `Sync selected products`.
4. Follow `Track sync progress` through the HotWax import. Check the affected product or variant in the **Products** app before running the rule. For a launch date, check the `Launch` field in `Product calendar` for the correct product store. A populated variant metafield takes precedence over the product's mapped date.

<figure><img src="../../.gitbook/assets/shopify-product-sync-product-picker.jpg" alt="Company Product sync product picker with search, product checkboxes, and the Sync selected products button"><figcaption><p>Choose the Shopify products to import on demand.</p></figcaption></figure>

If a sync is waiting or has failed, use [Manage Shopify product sync](../../../system-admin/administration/company/manage-shopify-product-sync.md) to check the send, import, and error details.

### Update directly in the Products app

For attributes you maintain in HotWax, find the product in `Product workbench`, open `Product details`, and update the field the rule uses. Select `Edit parent` for shared attributes such as the parent product's tags or `Edit variant` for variant-specific data.

For store-specific dates, open `Product calendar` instead. Confirm the product store, select the affected rows, and save the relevant date. Check each variant evaluated by the rule. A later Shopify sync can replace values supplied by a Shopify mapping. See [Manage products](../../products/product-management.md#2-inspect-and-edit-product-details) and [Manage the product calendar](../../products/product-calendar.md).

## 2. Check real-time inventory publishing

### Turn on the rule import's data feed in Job Manager

1. In the **Job Manager** app, open `MDM` > `Manual uploads`.
2. Search for `IMP_ATP_PROD_FAC` (Import ATP Product Facility). Select `Start Import` on its card to open the configuration.
3. In the `Configuration` card, check that `Data feed` is `Enabled`. If it is off, select `Edit`, set `Data feed` to `Enabled`, and select `Save`. The enabled feed allows the rule import to send inventory change events.

### Check channel publishing in Company

1. In **Company**, open `Shopify` > your connection > `Inventory sync` > `Event Feeds`.
2. Verify that `Push realtime events to` the selected shop is enabled and that `Channel events` shows `Real-time push`. Under `Event sources`, confirm that the `Channel` toggle is on for `Shopify Product Facility Audit Event`.
3. In `Channels & Jobs`, confirm the channel points to the intended Shopify location and its publisher is active.

The `Channel events` setting applies to every Shopify connection on the same HotWax instance. If you enable it, wait for your administrator to confirm the required restart before running the rules. See [Manage real-time controls](../../../system-admin/administration/company/manage-shopify-inventory-sync.md#manage-real-time-controls).

## 3. Run the sourcing rules

1. Open the **Order Routing Rules** app and select the same product store.
2. Under `Sourcing` > `Inventory updates`, find the relevant rule group in `Update schedules`, then select `Manage`. You can also use the [Schedule card on the sourcing rule page](schedule-atp-rules.md#run-rules-now). For a launch-date shipping embargo, use the shipping group that controls the affected facilities.
3. Select `Run now` and confirm. This reevaluates the rule group for its product store, even when you imported just one product.
4. Check `Recent runs` for the execution result. If the run generated a file, open `ATP file history` and verify that the corresponding import is `Finished` with zero failed records. A successful run can produce no file if there is no change to apply.

## 4. Verify the inventory in Shopify

1. In **Company** > `Shopify` > your connection > `Inventory sync`, open `Channel inventory history`. Filter by the mapped Shopify location and check the event for the affected variant. `Sent` indicates successful delivery. `No change` means the calculation produced no adjustment.
2. In Shopify admin, open each affected variant and compare its **Available** quantity at the mapped location with the expected sellable inventory. The channel quantity depends on its eligible facilities, reservations, and safety stock.

<figure><img src="../../.gitbook/assets/company-inventory-monitor-main.jpg" alt="Company Inventory sync monitor showing channel events waiting to batch and jobs that send channel batches"><figcaption><p>Check the channel queue and its publishing jobs while a change is waiting.</p></figcaption></figure>

`Run now` starts the rule evaluation without waiting for its regular schedule. The import and Shopify delivery still take processing time. If the inventory is stale, use the [inventory sync monitor](../../../system-admin/administration/company/manage-shopify-inventory-sync.md#investigate-a-stale-target) to find the stage that needs attention.
