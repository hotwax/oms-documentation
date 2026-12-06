---
description: >-
  Configure product display vs. barcode scan identifiers in the Fulfillment App
  and diagnose display or scan mismatches.
---

# Diagnose Product Identifiers And Scanning

Use this guide when products show the wrong identifier, a barcode scan fails to match, or identifier settings appear to change for other users. In the Fulfillment App (v4.3.0), displayed labels and barcode scan matching use separate **product store** settings.

## Settings in Fulfillment App

Open **Settings** from the menu and confirm the selected **Product Store** and **Facility** under **OMS**:

| Setting | Product Store Setting | What It Controls |
| --- | --- | --- |
| **Product Identifier > Primary** | `PRDT_IDEN_PREF` | Main displayed label (built-in fields like Product ID, Internal Name, Title, or OMS `GoodIdentification` types). |
| **Product Identifier > Secondary** | `PRDT_IDEN_PREF` | Secondary displayed label (or **None**). |
| **Force scan > Barcode Identifier** | `BARCODE_IDEN_PREF` | Identifier type matched by **Scan order items** (OMS `GoodIdentification` types only). |
| **Force scan > Require scan** | `FULFILL_FORCE_SCAN` | Enforces scanning before packing. |

{% hint style="warning" %}
These settings are shared across the entire **product store** (not per user), and changing any dropdown or toggle **saves immediately** without a Save button. Confirm **Product Store setting updated successfully.** (or reopen **Settings** after **Failed to update Product Store setting.**).
{% endhint %}

## Display Mismatches

- Check **PRDT_IDEN_PREF** for that specific product store (different stores can display different identifiers) and verify the variant has a value populated for that `GoodIdentification` type.
- **Fallback behavior differs by screen:** The **Preview Product Identifier** card falls back to `productId` when Primary is missing, whereas **Scan order items** falls back to the item's product name for its display label.

## Barcode Scan Mismatches (`Scan order items`)

When a barcode does not scan as expected in **Scan order items**:

1. **Check the fallback chain:** The dialog looks up the product's `BARCODE_IDEN_PREF` value; if missing, it falls back to **`internalName`**—not the Primary or Secondary display identifier.
2. **Exact string match:** Comparisons do **not** trim whitespace, strip leading zeros, or normalize case. Verify the scanner's raw output (prefix/suffix/leading zeros) matches the OMS `GoodIdentification` value character for character.
3. **Rejected lines are excluded:** Items with a rejection reason are omitted from the scannable list.
4. **Error messages:**
   - `Product is already scanned:` — that order-item row is already checked. (Note: **Scan order items** tracks checked order-item rows, not individual units on a multi-quantity line.)
   - `Scanned item is not present within the shipment:` — no unrejected item on this shipment matches that barcode value.
5. **Packing action:** Once scan checks pass, the dialog's bottom button proceeds directly into packing confirmation rather than just saving partial scan progress.
