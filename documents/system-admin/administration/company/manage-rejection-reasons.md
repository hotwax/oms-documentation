---
description: Create and edit rejection reasons in Company, choose which apps show them, and control how each reason affects inventory.
---

# Manage rejection reasons

Use the **Company App** to choose which reasons staff can select when they can't fulfill an item. Each reason has a variance type that determines how much inventory the store reports as unavailable.

## Show or hide a reason

1. Open the **Company App** and check that you're signed in to the intended Order Management System (OMS) instance.
2. Open the side menu. Under `Settings`, select `Rejection Reasons`.
3. Select `Fulfillment` or `BOPIS` and find the reason by name or ID.
4. Turn the switch on to show the reason in that app or off to hide it. Repeat on the other tab if needed.

The `Order Manager` tab shows the full list without a visibility switch. A reason you hide in Fulfillment can still appear in Order Manager.

## Choose the inventory effect

Check the variance type beside each reason before changing it. The examples below assume that a store has five available units of a product and rejects two.

| Variance type | When to use it | Effect in this example |
| --- | --- | --- |
| `REPORT_ALL_VAR` | The store can't supply any units of this product, as with `Not in Stock`. | All five units become unavailable at this store. |
| `REPORT_VAR` | Only the rejected units are unavailable, as with two damaged items. | The store reports two units as unavailable. |
| `REPORT_NO_VAR` | The store can't fulfill the item for a reason unrelated to stock. | The rejection records no inventory deduction. |

To change the inventory effect, select the current variance type on the row and choose a new one. Company saves the change immediately. The new type applies wherever staff use that reason.

## Add or edit a reason

1. Select `+` to create a reason.
2. Enter a `Name` and a short `Description` that tells staff when to use it.
3. Check the suggested `ID` or enter a unique one of up to 20 characters.
4. Choose the `Variance type` and select the checkmark to save.
5. On the `Fulfillment` and `BOPIS` tabs, turn on the new reason where staff need it.

To edit an existing reason, open the three-dot menu on its row, select `Edit name and description`, make your changes, and select the save icon.

To change the order of the list, drag a row by its handle and select `Save` in the prompt.

To delete a shared reason, open its three-dot menu and select `Remove reason`, then `Confirm`. If you only want to hide it in one app, use that app's switch.

## Check whether other orders are affected

The reason `Cascade rejection by product (no variance)` records why an item was rejected. Selecting it alone does not trigger a cascade. In the **Fulfillment App**, open `Settings` for the relevant Product Store and check these controls.

* `Auto reject related items` determines whether the rejection also applies to eligible items with the same SKU on other orders at that facility.
* `Partial rejections` determines whether the other items allocated together in the same ship group can stay at the store.
* `Affect QOH` determines whether a stock adjustment also changes the quantity on hand.

See [Rejection in the Fulfillment App](https://docs.hotwax.co/documents/store-operations/orders/fulfillment/rejection#rejection-reasons) for examples of how these settings work together.

## Verify your changes

Reopen `Rejection Reasons` in Company and check the saved type, order, and visibility for each app. In the affected app, open the reason list and check that staff see the expected choices. Close the dialog without submitting a rejection.
