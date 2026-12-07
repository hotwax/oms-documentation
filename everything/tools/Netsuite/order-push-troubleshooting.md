---
description: Diagnose missing NetSuite sales orders, order-push rule filters, Data Manager logs, and sales-channel/department/customer/facility mappings.
---

# Diagnose NetSuite Order Push And Mappings

Use this guide when a sales order is missing from NetSuite or fails during order push due to rule filters or customer/channel/department/facility mappings (Company App v2.8.0 / NetSuite connector v3.3.6 & v3.6.3).

## 1. Company Order Sync Monitor (`Company > NetSuite > Order sync monitoring`)

- **Store resolution:** Picks the first cached Product Store with a non-empty external ID (subsidiary mapping).
- **Orders pending sync:** Counts sales orders in that store lacking an effective `NETSUITE_ORDER_ID` identification (does not filter by approved status).
- **Fetch limits:** Caches up to 50 active groups, 200 rules, and 25 recent runs per page; inspect underlying [Service Jobs](../maarg/service-jobs.md) for older runs or larger configs.
- **Filter warning (`Not applied by the order push`):** `run#NetSuiteOrderFeedRule` evaluates `ENTCT_FILTER` and `ENTCT_SORT_BY` conditions. `ENTCT_ATP_FILTER` and `ENTCT_ATP_SORT_BY` are ignored by the order-push rule service and flagged in Company.
- **UI caution:** **Run now** schedules the job immediately, rule toggles save immediately, and in Company v2.8.0 the sales-channel code updates optimistically in the UI even if the save fails—reopen the page to verify persistence.

## 2. Trace Rule Execution to Data Manager

1. Find the group's **Job** in the monitor and inspect its parameters for `dataManagerConfigId` (required by `run#NetSuiteDMOrderFeed` → `run#NetSuiteOrderFeedRule`).
2. Note that Maarg Util (v4.3.3) creates an **import-type** Data Manager log in `Pending` status for the generated order-ID CSV even though it drives an outbound push—search **MDM > Imports > Find Import** by `Log Id` or `Config Id` (job/store link columns can be blank). See [Data Manager Imports](../maarg/data-manager-imports.md).
3. Inspect the log's processed/failed counts, record-level errors, and any [System Messages](../maarg/system-messages.md) produced by the configured downstream service.

## 3. Verify Mappings (Entity Keys)

Use **Company > NetSuite > Sales Channel**, **Departments**, **Facility > External mappings**, or [Entity Inspection](../maarg/entity-inspection.md):

| Field | OMS Source / Entity | Notes |
| --- | --- | --- |
| Sales channel | `OrderHeader.salesChannelEnumId` → `ORDER_SALES_CHANNEL` (`enumCode`) | Company displays the first matching Shopify shop beside a channel; verify the exact shop mapping. |
| Facility / Location | `Facility.externalId` | Distinct from internal `facilityId` and Shopify location ID. Check order-origin vs. ship-group facility. |
| Department | `FacilityIdentification` (`ORDR_ORGN_DPT`) or `FacilityDefaultDepartmentView` (`DEFAULT_DEPARTMENT`) | Connector v3.3.6 defines `DEFAULT_DEPARTMENT` party relationship; verify which one your processor reads. |
| Subsidiary | `ProductStore.externalId` | Used for store/subsidiary mapping. |
| Custom fields | Script ID + value type (`List/Record` sends ID reference) | Blank values or missing mappings omit the field rather than failing. |

## 4. Customer Identity & Wait States (`NetSuite connector v3.6.3` Batch Route)

- **Customer batch eligibility (`NetSuiteCustomerDueView`):** Joins `SHOPIFY_CUST_ID`; OMS parties without `SHOPIFY_CUST_ID` are excluded from the customer batch.
- **Order waiting on customer (`customerServiceName`):** Party-based lookup checks the effective bill-to role's party for `NETSUITE_CUSTOMER_ID` (wait state if absent). Note the lookup **does not filter out disabled parties** or search other duplicate parties with the same Shopify ID.
- **Facility B2C fallback:** If configured, checks the selling facility's `DEFAULT_B2C_CUSTOMER` relationship (`Party.externalId`); errors immediately if missing.
- **Order vs. party identity:** Customer resolution stores `NETSUITE_CUSTOMER_ID` as an `OrderIdentification` on the order (separate from `PartyIdentification`). Syncing or updating a customer later does **not** overwrite an existing `OrderIdentification` on older orders.

## 5. Check For An Unmapped Item Before Looking For A Batch

On the NetSuite connector v3.6.3 batch path, the order push checks every line of the selected order for an active `NETSUITE_PRODUCT_ID`. One unmapped line holds the whole order before batch creation, even if that line is canceled. The next scheduled run checks it again. A held order does not get a batch detail row; a missing row alone does not say why the order is absent.

1. In **Company > NetSuite > Order sync monitoring**, verify the order's store and rule. In [Service Jobs](../maarg/service-jobs.md), use the order ID to find the wait message: `Order <id> has an item whose product has no NetSuite product id.` The run's **Waiting** total is not specific to one SKU.
2. In [Entity Inspection](../maarg/entity-inspection.md), check `GoodIdentification` for the product ID on each order line. Confirm an in-date `NETSUITE_PRODUCT_ID` on the **variant**, not just the parent. The value is the NetSuite item's internal ID, not the SKU or Shopify variant ID. A missing mapping does not show whether the item exists in NetSuite. For a bundle, have the catalog owner confirm the intended item or kit before mapping it.
3. After the approved mapping is in place, follow one order through [System Messages](../maarg/system-messages.md) and the NetSuite result. Match the source order and the intended item and quantity. If the order already exists in NetSuite, reconcile its ID instead of resending it. Check the normal scheduled run before considering any manual replay.
