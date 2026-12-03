---
description: Apply product changes to sourcing rules on demand and verify the resulting sellable inventory in Shopify.
---

# Publish inventory rule changes to Shopify

Run sourcing rules on demand when a product change needs to affect sellable inventory before the next scheduled rule run. For example, if a shipping rule releases store stock a set number of days after launch, import the revised launch date, then run that rule group to recalculate which stores can ship the product.

Use this workflow when HotWax Commerce publishes the affected inventory channel to Shopify. Identify the Shopify connection, its HotWax product store, the affected products and variants, and the Shopify location mapped to the channel.

## How the workflow runs

```mermaid
flowchart TD
    accTitle: How inventory rule changes reach Shopify
    accDescr: Product changes enter HotWax through a Shopify bulk import, a selected-product sync, or a direct edit in Products. The rule group generates a CSV when settings change. Data Manager applies the file, and the channel publisher sends inventory adjustments to Shopify when the available quantity changes.

    subgraph catalog["1. Bring the product change into HotWax"]
        shopify["Save the change in Shopify"]
        shopify -->|Regular update sync| request["HotWax queues and sends a bulk request"]
        request --> exportFile["Shopify prepares the product export file"]
        exportFile --> bulkImport["HotWax detects completion by webhook or polling and imports the file"]
        shopify -->|Sync selected products| selected["HotWax fetches the selected products and variants directly"]
        bulkImport --> saveCatalog["HotWax saves products, variants, and mapped calendar dates"]
        selected --> saveCatalog
        saveCatalog --> checkProduct["Confirm the new value in Products"]
        editProducts["Save the change directly in Products"] --> checkProduct
    end

    subgraph rules["2. Generate and import the rule file"]
        feeds["Check the Job Manager data feed and Company real-time push"]
        feeds --> evaluate["Run now evaluates the rule group for the selected product store"]
        evaluate -->|Settings changed| ruleFile["HotWax writes the changes to a CSV and queues it under IMP_ATP_PROD_FAC"]
        evaluate -->|No settings changed| noFile["No rule file to import"]
        ruleFile --> applyRules["Data Manager picks up the CSV and applies each row to the product and facility settings"]
    end

    subgraph publishing["3. Publish sellable inventory"]
        capture["The enabled feed captures changes from the import"]
        capture --> calculate["HotWax calculates the inventory change for the mapped Shopify location"]
        calculate -->|Quantity changed| publish["The channel publisher batches and sends adjustments to Shopify"]
        calculate -->|Quantity stays the same| noAdjustment["No Shopify adjustment is needed"]
        publish --> verify["Check the delivery in Company and the available quantity in Shopify"]
        noAdjustment --> verifyStock["Check the available quantity in Shopify"]
    end

    checkProduct --> feeds
    applyRules --> capture
```

## 1. Update the product

Choose the system where you maintain the attribute used by the rule.

### Update in Shopify and sync to HotWax

1. In Shopify admin, open `Products`, select the product or variant, and save the tag or metafield that the sourcing rule uses.
2. In the **Company** app, open `Shopify`, select the connection, and open `Product sync`. For a launch-date change, check that `Release date` under `Product calendar mappings` shows the Shopify metafield you updated.
3. Start an update sync using either option:
   * **Sync the regular update window.** Open `Product sync jobs` > `Queue update requests`, then select `Run now`.
   * **Sync selected products.** Under `Custom request`, select `Sync specific products`. Find and select the affected products, then select `Sync selected products`.
4. For the regular update sync, follow `Track sync progress` through `HotWax bulk import`. For selected products, check the `Selected product sync` card for how many products synced, failed, or were not found in Shopify. Confirm the affected product or variant in the **Products** app before running the rule. For a launch date, check the `Launch` field in `Product calendar` for the correct product store. A populated variant metafield takes precedence over the product's mapped date.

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
2. Confirm that `Push realtime events to` the selected shop is enabled and that `Channel events` shows `Real-time push`. To enable either setting, turn on its toggle and select `Enable real-time push` in the confirmation.
3. Under `Event sources`, confirm that the `Channel` toggle is on for `Shopify Product Facility Audit Event`.
4. In `Channels & Jobs`, confirm the channel points to the intended Shopify location and its publisher is active.

The `Channel events` setting applies to every Shopify connection on the same HotWax instance. If you enable it, wait for your administrator to confirm the required restart before running the rules. See [Manage real-time controls](../../../system-admin/administration/company/manage-shopify-inventory-sync.md#manage-real-time-controls).

## 3. Run the sourcing rules

1. In the **Order Routing Rules** app, open `Settings` and use `Select store` to choose the same product store.
2. Under `Sourcing` > `Inventory updates`, find the relevant rule group in `Update schedules`, then select `Manage`. If you use the sourcing rule page, open the menu on its `Schedule` card. For a launch-date shipping embargo, use the shipping group that controls the affected facilities.
3. Select `Run now` and confirm. This reevaluates the rule group for its product store, even when you imported just one product.
4. Check `Recent runs` for the execution result. If the run generated a file, open `ATP file history` and verify that the corresponding import is `Finished` with zero failed records. A successful run can produce no file if there is no change to apply.

## 4. Verify the inventory in Shopify

1. In **Company**, return to the shop's `Inventory sync` page and open `History & Batches`. Under `Channel event batches`, select `Event history` to open `Channel inventory history`.
2. Filter by `Shopify location` and search for the affected variant. `Sent` indicates successful delivery. `No change` means the calculation produced no adjustment.
3. In Shopify admin, open `Products` > `Inventory`, select the mapped location, and check each affected variant's `Available` quantity. The channel quantity depends on its eligible facilities, reservations, and safety stock.

<figure><img src="../../.gitbook/assets/company-channel-history-main.jpg" alt="Channel inventory history with a search field, Shopify location and delivery state filters, and waiting inventory events"><figcaption><p>Search for the affected SKU and review its delivery state at the mapped location.</p></figcaption></figure>

`Run now` starts the rule evaluation without waiting for its regular schedule. The import and Shopify delivery still take processing time. If the inventory is stale, use the [inventory sync monitor](../../../system-admin/administration/company/manage-shopify-inventory-sync.md#investigate-a-stale-target) to find the stage that needs attention.
