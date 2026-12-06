---
description: Compare inventory across systems, verify reservations for mixed orders, and trace inventory and order-export delays without changing stock.
---

# Compare Inventory And Reservation Timing

Use this guide when ERP, OMS, and Shopify quantities differ, a positive stock count does not result in routing, or an order containing both in-stock and preorder items has not reached the ERP.

Start with one product, one location or inventory channel, and a timestamped order-line example. A stock discrepancy, a routing decision, and an order-export delay can have different causes.

For Shopify Committed, Reserved or Unavailable differences, start with [Investigate Shopify holds and quantity-state changes](#investigate-shopify-holds-and-quantity-state-changes), then follow the matched event and quantity path.

For repeated inventory-update emails or CSV errors, use [Triage Inventory Failure Reports Without Replaying Them](#triage-inventory-failure-reports-without-replaying-them) before interpreting counts or considering recovery.

{% hint style="info" %}
The checks below were reviewed on October 3–4, 2026 against these source snapshots:

- OMS: `5f37edddf065501ecc0f39f2a61a3186da6d22c6`
- Order Routing: `95ecd80a00929a543818114dad726a53cccd96a7`
- Shopify connector: `23e4db2adb896a51563882d890fae00c20173303`
- NetSuite connector: `8e5664a092eb2523ea9e6bc4caf62d92964de879`

The relevant OMS files also match **OMS 3.4.0**. The listed Order Routing, Shopify connector, and NetSuite connector revisions match releases **2.4.0**, **4.4.0**, and **3.4.0**, respectively. The NetSuite connector is optional in the Maarg 6.4.0 composition. These checks identify source baselines, not which components or integration paths are installed in your environment. The review did not execute jobs, test a live integration, or change inventory, reservations, or orders. Confirm the installed versions, configuration, and active publishing/export paths before applying an implementation-specific explanation. No fixed synchronization interval or immediate-export guarantee applies to every installation.
{% endhint %}

The Shopify hold-state procedure added on October 18, 2026 was separately checked against **Company App v2.8.0**, **Shopify connector v4.3.12**, and Shopify's linked public documentation. It does not replace the older source baselines for the other sections. The authorized demo reached sign-in only, so installed versions and live hold, delivery and recovery outcomes remain unverified.

## 1. Compare The Same Quantity

Record these details on both sides of the comparison:

| Detail | What To Confirm |
| --- | --- |
| Environment and store | Sandbox or production, product store, Shopify shop, and ERP account. |
| Owner/subsidiary | Recorded inventory owner, facility owner, and applicable ERP subsidiary mapping. Keep these separate from the Product Store, Shopify shop, and inventory channel. |
| Product | The exact variant and mapped identifiers. Distinguish a kit parent from its components. |
| Location | One physical facility, a mapped Shopify location, or an aggregate inventory channel. A channel total is not a single warehouse count. |
| Unit | Individual units, cases, or complete kits, including the component quantity required per kit. |
| Quantity field | Copy the displayed label and value: QOH/on hand, ATP/available, committed/reserved, or online ATP. Do not relabel one as another. |
| Time | Capture the observation time and time zone, relevant transaction time, and last successful import or publication time when available. |

**Quantity on hand (QOH)** represents recorded stock at a location. **Available to promise (ATP)** and **online ATP** answer availability questions after the applicable reservation and sourcing logic. Positive QOH alone does not prove that a new order can route or that the same quantity should be offered on Shopify.

In the reviewed OMS implementation, online ATP can depend on contributing facilities, facility safety stock, channel thresholds, brokering eligibility, queued demand, and configured preorder/backorder holds. Some inputs already include deductions. Do not subtract reservations or safety stock a second time from a quantity that is already net of them.

Keep unavailable data separate from zero. A blank quantity, loading failure, or missing search result is not a verified zero-stock balance.

### Reconcile A Comparison Workbook Before Calling It An Oversell

Use this read-only procedure when a workbook marks rows as mismatches or oversell risks. A formula's label is a screening result, not a confirmed order outcome. Keep the original exports unchanged and work in a separate comparison copy.

**Prerequisites:** the complete authorized source exports, their quantity definitions and filters, observation or extraction times with time zones, and read access to the affected product/location and order history. An email's sent time or a workbook's modified time is not automatically the time its balances were measured.

1. **Validate the join before the totals.** Match verified product/variant and location identities within the same store or integration scope. Preserve leading zeros and identifier text. Separate duplicate keys, missing mappings, excluded rows and blank quantities from numeric differences. Do not force unmatched rows to zero or silently drop them. A SKU-only join can combine different locations or produce multiple comparison rows for one target.
2. **Record what each column includes.** Identify physical QOH, available/ATP, committed demand, future purchase-order supply and any presell calculation separately. A column named “inventory” is not enough. Confirm whether future supply and reservations are included rather than adding or subtracting them again. Shopify Incoming is not Available or On hand until received; an OMS presell promise is a separate calculation, not evidence of a physical receipt. Follow [the presell checks below](#separate-future-supply-from-shopify-presell-availability) when future supply is involved.
3. **Bound the observation window.** Record each export's extraction start/end and any row-level as-of time available. A workbook assembled from several downloads is not necessarily a simultaneous snapshot. If those times are absent, mark the timing unresolved. Use the existing adjustment, order and publisher history to identify changes between the observations; do not pause sales or run a stock reset to obtain matching numbers.
4. **Reconcile one target's movements.** Compare the same quantity at both endpoints and list the intervening signed changes that affect that quantity. Distinguish a source business transaction from its later import, reservation and publication. Count a movement once, not again at each integration stage. If history is incomplete, do not back-calculate a supposedly exact historical balance from today's value.
5. **Separate findings from risk flags.** Report total rows, unique comparable targets, unresolved identities/times, and positive/negative differences separately. Do not net surpluses at one location against shortages at another to declare the workbook reconciled. A “risk” row does not establish an oversold order, lost units or the responsible integration. Confirm the actual order line, acceptance time, relevant supply/promise policy and fulfillment outcome before making that claim.
6. **Close only the explained scope.** State which targets and time windows were reconciled and which remain unknown. A current match does not prove that a historical mismatch never occurred. Send the responsible owner the smallest unresolved example and its missing evidence, rather than a bulk adjustment file.

**Synthetic timing example:** an export records 10 Available at 10:00; another records 8 Available at 10:05. A verified two-unit commitment affecting that same location and measure between those times can explain the observed difference. A report that orders were being entered is only a lead until the relevant transaction is correlated. Conversely, an Incoming quantity of 2 is not evidence that the earlier two-unit difference was replenished.

This worksheet procedure was reviewed on November 18, 2026 against the existing source-qualified paths in this guide and [Shopify's inventory-state definitions](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states). It does not specify a new export schema or assert that any customer discrepancy was reproduced. The authorized demo remained at sign-in; installed versions, workbook extraction consistency and order outcomes were not runtime-verified.

### Investigate Shopify Holds And Quantity-State Changes

Use this procedure when one screen shows stock while another shows none, Committed remains after an order change, or a report shows Reserved falling while Committed rises. First confirm the same variant, shop, location, units and observation window. Use authorized read access to Shopify inventory/history, the relevant order or transfer, and Company. Do not adjust stock, release a hold, change inventory tracking, or reroute an order while gathering evidence.

**Shopify states are separate quantities.** At one location, On hand equals Available plus Committed plus Unavailable; Incoming is outside that total. Committed includes unfulfilled orders, reserved draft orders and ready-to-ship transfers. Unavailable covers other set-aside stock, including app holds, damage and safety stock. A dash in Available can indicate that the variant is inactive at the location; it is not a zero balance. See [Shopify's inventory-state definitions](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states).

The Shopify API's `reserved` quantity is not a synonym for every OMS reservation. Shopify's [August 5, 2026 change notice](https://shopify.dev/changelog/posts/draft-order-and-transfer-shipment-inventory-is-moving-from-reserved-to-committed) describes moving active draft-order and open transfer/shipment holds from `reserved` to `committed`. Both names remain valid. That migration preserves `available` and `on_hand`, leaves earlier history unchanged, and can create a one-time correction entry. Do not infer a particular shop's migration time from the announcement date or interpret the state move as a receipt, sale, loss or OMS adjustment.

**Illustrative comparison:** Shopify has 12 On hand, 3 Committed and 1 Unavailable, leaving 8 Available. Comparing OMS ATP 8 with Shopify On hand 12 does not demonstrate a four-unit sync failure. This example does not establish that OMS knows about every Shopify hold; verify the underlying demand before accepting the match.

#### Build A Hold And Delivery Timeline

1. In Shopify, open **Products > the product > the variant**, when applicable. Record the exact location and displayed states. In **Inventory**, open **View adjustment history**. Record each relevant activity, creator/app, time, signed change and resulting total. A dash in a history column means that adjustment did not affect that state. The product/variant history covers the last 180 days; older evidence may require Shopify's Inventory adjustment changes report. Do not enable tracking or edit quantities to make history appear. See [Shopify adjustment history](https://help.shopify.com/en/manual/inventory-and-locations/adjusting-inventory/adjustment-history).
2. Identify the existing order, draft reservation, transfer or shipment that accounts for the hold. Compare its line quantity, location, status and release/fulfillment time with the OMS order import, reservation, cancellation or transfer evidence. A requested cancellation, a new location assignment, and a completed hold release are different milestones. Do not cancel or fulfill a record just to test whether Committed clears.
3. In **Company > Shopify > the connection > Inventory sync**, confirm the shop and Product Store. For Company v2.8.0, open a queue row such as **Events waiting to batch** or **Batches waiting to send** under the relevant **Channel inventory events** or **Physical inventory events** card. Clear the preselected **Delivery state** when investigating all outcomes, then narrow the product, **Shopify location**, **From** and **To** dates. Wait for requested older rows to load.
4. Open the relevant **Inventory event**. Compare **Source record/Came from**, signed change, Shopify inventory item/location, **Recorded**, **Reached Shopify**, **Decision comment** and **Batch**. Recorded is the ledger-entry time, while Reached Shopify reflects the successful message-processing timestamp; neither replaces the original business transaction's timestamp. Read the batch's contributing events, change entries and delivery errors. Inspect **Message payload** only if needed and keep it private. **Resend** is an operational action.
5. When available, select **Current Shopify inventory > Check now** in the event dialog. Company v2.8.0 reads **Available**, **On hand**, **Incoming** and **Committed**, with a **Checked at** time. It does not show Reserved or Unavailable. This is a new read, not a reconstruction of the event-time balance. Missing identifiers disable the check; a failed read, **Not available**, or a not-stocked result does not establish zero. Obtain other state details from authorized Shopify evidence when necessary.
6. Compare the hold's creation/release, OMS source change, event recording, batch result and Shopify adjustment in time order. Account for later sales, receipts and other apps' adjustments before comparing a historical delivery with the current snapshot. Keep a missing import, a waiting batch, an unsuccessful read and a later legitimate change as separate findings.

History is bounded. Older events may also fall outside the connector's retained history. Company initially reads the newest 500 events, and its search/filters operate on loaded rows. With connector v4.3.12, older loaded rows can remain last-read snapshots while the newest slice refreshes. A first page, unchanged old row, or failed refresh is not proof that no event occurred. If Waiting persists without an explanation, ask the integration owner to inspect the underlying event status and publisher result; the badge alone does not identify the blocker. For the separately verified newer source path, see [Read Publisher Outcomes Before Retrying](#read-publisher-outcomes-before-retrying).

#### Match The Publisher To The Quantity

The reviewed connector v4.3.12 has distinct outbound paths:

| Path | Evidence to compare |
| --- | --- |
| Channel inventory events | Channel ATP changes, target aggregate location and batch adjustments to Shopify **Available** |
| Physical-location inventory events | Facility ATP changes, mapped physical location and batch adjustments to Shopify **Available** |
| Physical on-hand reset | The separately configured physical QOH reconciliation and its `on_hand` result |
| OMS-derived kit reset | Separate channel or physical-location kit calculations and reset results; an ordinary component event does not prove the kit refreshed |

An incremental adjustment changes Shopify's existing balance; an absolute reset supplies a replacement quantity. Neither proves that every pending Shopify hold is already represented in OMS. Do not subtract the same demand twice or replace Available with QOH. For native-transfer ownership and source exclusions, continue with [Investigate Shopify Transfer Sync](../shopify/transfer-sync-troubleshooting.md#5-follow-inventory-events-to-the-correct-target); missing physical events do not automatically establish capture failure.

If a recorded absolute-set response reports a quantity-comparison conflict, preserve the attempted value, comparison value, actual response and time for the integration owner. Shopify's [quantity-set contract](https://shopify.dev/docs/api/admin-graphql/latest/mutations/inventorySetQuantities) distinguishes guarded comparison from bypassing it. Inspect the installed API version and actual request; do not assume every OMS reset enables that guard, or remove it merely to force acceptance.

A timeout or unclear delivery result requires destination and message reconciliation before another write. Close the case only when the same-location quantity difference, relevant hold and delivery outcome are explained. A state-only migration can be expected; an unexplained On hand or Available change needs its own transaction evidence. Do not reset, resend or alter holds solely to make two screens equal.

#### Read A Negative Physical On-Hand Reset In Two Stages

Use this check when OMS records negative QOH at a physical facility and the corresponding Shopify location shows zero or another balance after a reset. This is the physical `reset#InventoryQoh` route in **Shopify connector 4.6.7**, not a channel ATP reset, ordinary inventory event, or NetSuite variance calculation. The reviewed **4.6.6** implementation capped the outgoing on-hand set at zero; do not infer which behavior ran from the current connector version alone.

1. **Identify the exact reset attempt.** In [Service Jobs](../maarg/service-jobs.md) and [System Messages](../maarg/system-messages.md), read the existing run and associated message. Confirm the installed service at execution, recorded window, shop, physical facility, mapped Shopify inventory item and location, and the OMS QOH used for that attempt. Do not substitute today's balance, Shopify Available, or a channel total.
2. **Separate eligibility from delivery.** A missing location mapping or an unconfirmed native transfer can prevent the target from being sent in this route. Compare skipped and deferred evidence with the affected item/location rather than attributing every missing result to a Shopify rejection.
3. **Find both results for the same target.** The reviewed implementation first requests an absolute `on_hand` set to zero for a negative target. It then sends a signed `available` adjustment only for targets retained after a confirmed set, with the intended effect of moving On hand down by that amount. A rejected or unconfirmed set is not evidence that the adjustment ran for that target. Read the final set outcome for that target, including any per-entry rejection or follow-up set for retained targets, and the adjustment response separately. The second stage requires HTTP 200, a returned adjustment group and no user errors in this implementation; HTTP 200 by itself is not confirmation.
4. **Read back the actual balance and history.** In Shopify, open the mapped variant's inventory adjustment history for that location. Compare times, actor, quantity states and resulting On hand with the recorded stage results. A zero may reflect older connector behavior, an intermediate set, a failed or unknown adjustment, or later activity. Do not infer which from the value alone. A completed second stage is not proof that an intervening or later shipment, receipt, manual import, or transfer did not also change the balance.

**Synthetic example:** for recorded OMS QOH of -3, the reviewed 4.6.7 path intends Shopify On hand to end at -3 after the two requests. Seeing only the zero set does not confirm that result. The -3 adjustment is a delta, not an absolute amount; manually applying it again could reduce an already adjusted balance.

Send the owner the mapped target, reset window, each confirmed or unknown result, and the same-location history through the approved support channel. Do not run a reset, send the delta by itself, clear transfer holds, or repeat an unknown request to diagnose the discrepancy. The source describes two separate calls, not an atomic operation or a guarantee of safe manual replay.

Reviewed November 24, 2026 against the tagged reset implementation and [Shopify's quantity-state guidance](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states). Maarg v6.6.9 includes connector 4.6.7 in its default suite; this does not establish deployment. No live or demo reset, negative adjustment, or destination outcome was exercised.

### Shared Sellable Availability Across Businesses

When sibling businesses are expected to sell the same stock, distinguish recorded ownership, physical location, and sellable eligibility. Two channel views of one physical pool do not represent two receipts or twice the stock. Reconcile the underlying physical stock once, then compare each view separately; do not sum overlapping availability totals.

For each participating business, record the effective Product Store-to-facility association, contributing channel facilities, Shopify shop/location target, active publishing path, and routing eligibility. The reviewed connector permits a facility group to back channels on multiple shops, but each channel publication uses that shop's Product Store and facility-group context. This does not establish that a cross-subsidiary workflow is configured in your installation.

Verify how reservations and queued demand from every participating store reach each intended sellable view. In the reviewed OMS online-ATP path, queued demand is filtered by Product Store. A shared source or matching balances alone therefore does not prove that another store's pending demand has been deducted. Trace existing order, reservation, and publication evidence before concluding that the shared pool is protected or oversold.

Do not copy stock balances, add receipts or adjustments, change ownership, or enable another publisher merely to make a sibling business show availability. If ownership, sourcing eligibility, or shared-demand handling is unclear, record the requested behavior separately from confirmed configuration and escalate before changes.

## 2. Reconstruct The Difference Before Calling It A Sync Failure

1. Open the product's inventory view and filter to the relevant facility. Record QOH and ATP separately.
2. Review inventory history for the comparison window. Account for receipts, adjustments, reservations, cancellations, shipments, transfers, and test orders that occurred between snapshots.
3. Check the configured mapping and active publication path. A physical-location feed and an aggregate-channel feed can publish different measures to different targets.
4. Compare the ERP source transaction, the OMS import result, the OMS quantity used by the publisher, and the destination quantity. Identify the first stage where the expected value is missing or different.
5. If the issue concerns routing, inspect the routing run at the time of the decision. A later positive balance does not establish what inventory was eligible then.

For routing, also inspect the selected facility group, product/facility brokering eligibility, inventory safeguards, and whether the rule requires all grouped items to be available. Single-location requirements, partial-allocation settings, and shipment thresholds can prevent an allocation even when one line has stock. Use [Investigate order routing runs](../maarg/order-routing-runs.md) to correlate the actual rule and outcome.

Do not conclude that every routing failure is an inventory shortage. Record the rule's explanation alongside the contemporaneous quantity and configuration evidence; escalate conflicting evidence.

### Distinguish NetSuite Variance Records From Applied Stock Changes

A record named “inventory reset” can describe a comparison rather than a completed correction. Before attributing a Shopify increase to a reset, identify the exact service, direction and quantity basis. The following details are source-verified for **NetSuite connector v3.6.5** only; they do not describe every ERP inventory import.

**Prerequisites:** authorized read access to the original import/configuration, its retained row results, the mapped product and facility, and any resulting feed and destination history. Start in [Data Manager Imports](../maarg/data-manager-imports.md), open the known import, and correlate its configuration and original input. Have the integration owner confirm the configured service and transformed parameters if they are not visible. Do not run a service to find out what it does.

1. **Identify the comparison service.** `co.hotwax.netsuite.InventoryServices.process#ExternalInventoryReset` resolves the product and facility, obtains an inventory item, and records a nonzero difference in `NetsuiteInventoryReset`. Its QOH comparison is OMS QOH minus the supplied external quantity; its ATP comparison uses OMS ATP instead. It does not itself post that recorded difference as an inventory adjustment. However, its find-or-create lookup can create inventory records, so it is not a safe diagnostic read.
2. **Inspect the actual quantity basis.** The declared `resetBy` default is `QOH`. This implementation compares QOH only for the exact value `QOH`; the other branch compares ATP. Verify the actual run's value and the source column's meaning, not just today's configuration or a file called “inventory.” An unexpected value requires investigation, not a test upload or a basis change.
3. **Interpret identity failures and absent rows correctly.** When a NetSuite product ID is supplied, the service checks its effective product mappings, rejects no match or multiple distinct mapped products, and rejects a supplied internal product ID that disagrees with the mapping. A successfully resolved zero difference creates no variance record. Thus a missing variance row could reflect no difference, a rejected input or missing processing evidence; it does not by itself prove stock was corrected or that no input existed.
4. **Follow the separate outbound stage.** `generate#InventoryAdjustmentFeed` produces an adjustment feed for NetSuite from those variance records. It selects the resource associated with the most recently created variance row unless a specific resource is supplied. The comparison's `_importId` becomes `resetDateResourceId`; the CSV's **HC Inventory Adj Id** carries that resource reference. With a job name, it also checks the saved `lastProcessedResourceId`. A successful run therefore does not prove that every older resource was exported. Record the selected resource, run parameters, produced files and transfer result; ask the owner to reconcile a missing older batch without changing its cursor.
5. **Verify the destination before declaring recovery.** The generator has its own `resetBy` parameter and uses the corresponding recorded QOH or ATP difference as **Adjust Qty By**, defaulting a missing difference to zero. Verify that the producer and generator used the same intended basis; a zero feed quantity after a basis mismatch is not proof of reconciliation. File generation and SFTP delivery are not proof that NetSuite accepted or applied the adjustment. Match the downstream transaction, product, location, signed units and processing time, then separately trace any OMS or Shopify effect. Do not infer that an outbound NetSuite adjustment reset Shopify merely because the times are close.

**Synthetic sign example:** OMS QOH is 9 and the supplied external QOH is 6. The comparison records +3. That is a difference intended for the reviewed outbound adjustment path, not proof that OMS gained three units or Shopify received +3. If both QOH values are 6, this comparison creates no variance row.

Keep this workflow separate from a direct OMS absolute reset, an inbound signed inventory delta, and Cycle Count adjustment export. They have different input contracts and evidence. Do not feed comparison records back into an inbound delta route, replay a resource, edit exported markers, or reverse a suspected duplicate until the actual applied effects and approved recovery scope are established.

Reviewed November 19, 2026 against the tagged connector service implementation. Maarg v6.6.7 declares this optional connector outside its default OMS suite; declaration does not prove installation or an enabled route. This is source-only guidance: no authenticated comparison, feed delivery or destination outcome was exercised, and no screenshot is offered as runtime proof.

### When QC Stock Appears Sellable

Use this read-only check when an ERP shows stock in quality control (QC) but the OMS or Shopify still shows units available to sell. Physical stock can include QC units. A stock-status total, a location’s available quantity, and the OMS’s available-to-promise (ATP) are not interchangeable.

**Before you start:** Get authorized access to read the same item and mapped location in the ERP, OMS, and Shopify, plus a copy of the completed import’s input and results. Note each source’s timestamp and whether it is live or a snapshot. Don’t subtract a QC status total from Shopify’s available quantity or assume that a blank field means zero.

1. **Compare the same item and location.** In the ERP, record location on-hand, available, and committed separately, plus units in QC or other non-sellable statuses. In the OMS, compare on-hand and ATP for the mapped facility and check the reservations you can verify. In Shopify Admin, open the same variant at the mapped location and compare [**Available**, **On hand**, **Committed**, and **Unavailable**](https://help.shopify.com/en/manual/inventory-and-locations/fundamentals/inventory-states#unavailable-inventory-state). Check the quality-control breakdown if it is shown. If the statuses or totals don’t reconcile, ask the owner to confirm how each view handles reservations rather than assigning the difference to QC.
2. **Trace what the import actually used.** In [Data Manager Imports](../maarg/data-manager-imports.md), go to **MDM > Imports > Find Import** and open the completed full inventory import. Match the file or resource, run time, item, and location. Have the integration owner compare the ERP export definition with the actual input row and mapped reset mode. A saved search that displays available stock doesn’t prove the delivered field was available stock. Check the corresponding reset result and signed changes, then check subsequent inventory adjustments and the latest Shopify publication separately.
3. **Check the reset basis before proposing a correction.** In the reviewed inventory reset implementation, a QOH-based reset calculates the difference from OMS on-hand and applies that same difference to both on-hand and ATP. An ATP-based reset instead calculates the difference from OMS ATP and applies it to both balances. These two modes preserve the existing difference between the balances; neither separately reconciles reservation rows. Other modes and versions can behave differently. Compare ERP commitment and OMS reservation order references before drawing conclusions from matching totals.
4. **Escalate the smallest confirmed mismatch.** Share the one item and mapped location, the original input and reset basis, the before/after values, and any later adjustment or publication. Ask the integration owner to verify the live export and transformation, test whether changing the basis would count the same commitment twice, and check one unaffected location before proposing a shared change. Do not reset, replay, or change the feed to diagnose the issue.

**Synthetic example (arithmetic only):** OMS on-hand is 24 and ATP is 21. Treating an ERP available quantity of 0 as *on-hand* would apply a difference of −24 to both balances, projecting on-hand 0 and ATP −3. Treating 0 as *ATP* would instead project on-hand 3 and ATP 0. Neither projection establishes the correct stock treatment or predicts the quantity Shopify will accept.

The two-mode calculation was source-reviewed against the inventory reset implementation included in the Maarg v6.3.38 default OMS suite. This does not establish which version or mode a deployment uses. No authenticated demo run or screenshot was used to verify these outcomes.

### Trace A Stock Increase The Store Cannot Confirm

Use this check when the store cannot account for a stock increase and OMS history shows **Incoming Shipment Received**. The event shows that OMS recorded a movement. It does not identify how receiving was initiated or prove that the boxes arrived.

**Before you start:** Get read access to the product's OMS inventory history, the potentially related receiving record, and the mapped destination inventory. Record the exact variant or SKU, receiving facility, units, and time zone. Keep the physical count and its time separate from system snapshots.

1. **Compare the same location and measure.** In Shopify POS, confirm the device location and open the product's details. In Shopify Admin, open **Products → Inventory**, select that location and exact variant, and compare **Available** with **Available**. Compare **On hand** separately with OMS quantity on hand (QOH) and the ERP equivalent. Shopify On hand includes Available, Committed, and Unavailable; it excludes Incoming. Do not assume OMS available to promise (ATP) and Shopify Available use the same configuration.
2. **Reconcile the signed movements.** In OMS, open the product inventory view, filter by facility, and inspect inventory history around the first increase. Record the event, time, QOH and ATP changes, and before/after totals. Separate the stock effects of sales from reservations. For example, 40 on hand, then a receipt of 20, then two one-unit sales explains a later balance of 58. If two reports both rose by 18, that shared increase corroborates the time window, not who posted the receipt or whether the delivery arrived.
3. **Find the source document and saved receipt.** Follow the receipt, order line, or shipment line reference where available. A repeated inventory item ID is not a shipment ID. If history does not show a link, give the receiving or integration owner the facility, product, quantity, and exact time window so they can identify the matching saved receipt and its source. Compare accepted and rejected quantities separately. For a transfer, use [Receiving History](../launchpad/receiving/README.md#open-the-correct-order-and-history).
4. **Check actor and physical evidence separately.** Record the receipt's receiver, receipt time, and inventory posting time where available. A user name may be the integration's login; a blank receiver does not prove automation. Compare the saved receipt with the original app or integration event before classifying it as manual or automated. Separately check the packing slip or tracking, signed handoff if available, and what the store counted. Carrier delivery alone does not prove the exact SKU and accepted quantity.

**Source scope:** In the reviewed OMS and receiving component versions, more than one receiving path can use the same event label. A receiving service can link the stock movement to a saved receipt when it has an order, shipment, or return reference; the movement and the receipt can have different timestamps. Labels and visible references vary by installed version and configuration.

If the recorded receipt and physical count still disagree, escalate the matching references and the missing evidence. Do not receive the shipment again, reverse it, or post an adjustment merely to make the numbers agree.

### When A Store Rejects An Assigned Line As Not In Stock

A rejection records what the store reported when it tried to fulfill a line. It does not tell you how much stock the source system reported or what the routing rule saw when OMS assigned the line. Start with one order line, one store, and one product. Match the order ID and item sequence, facility, internal product ID, and any barcode or external inventory identifier before comparing quantities.

1. **Find the assignment and rejection.** Open the order details in OMS and identify the affected line and ship group. Match the assigned facility and assignment time to the routing record, then find the rejection time, reason, and quantity where recorded. Use [routing-run history](../maarg/order-routing-runs.md) if you need to find the corresponding batch and rule.
2. **Check sellable stock just before assignment.** Look for the rule's recorded inventory input. If it is unavailable, use timestamped inventory and reservation history to see whether that input can be reconstructed. Compare the requested quantity with eligible availability, including any confirmed safety stock or sourcing rule. Keep an assignment separate from a reservation, and compare the balance before the reservation, not the reduced balance after it.
3. **Trace the source quantity into OMS.** Compare the source system's quantity, quantity type, product and facility references, and outbound timestamp with the OMS import result and the time it took effect. A source snapshot or file creation time does not prove that OMS had already applied it. Account for sales, receipts, counts, adjustments, and reservation changes between the assignment and the store's pick.
4. **If it happens again, check what changed.** For the same product and facility, trace the release of the prior reservation and the next stock update before the new assignment. The release and a new inventory update are separate events; establish which happened before concluding that either made the unit available again.

Check the definition of any report column before using it as historical evidence. In the [documented fulfillment rejection report query](https://github.com/hotwax/oms-documentation/blob/11358cee737a210646d3ac7c68c483d350895a24/documents/analytics/reports/fulfillment.md#L48-L74), the column labeled `ATP` comes from the facility's last recorded inventory count, and `SKU` comes from a UPC-A identifier. The query does not reconstruct the assignment-time balance. A customized report can use different fields; verify its definition rather than assuming the labels are interchangeable.

| Evidence | What It Supports |
| --- | --- |
| The routing record shows insufficient eligible units just before assignment, but the line was assigned there | Review the recorded rule and any override or alternate assignment path. |
| OMS had enough eligible units and later movements account for the store's shortage | Stock changed after assignment; check when the movement reached OMS. |
| The source reported units the store could not locate, with no matching movement in the records reviewed | Investigate a possible physical discrepancy or a missing movement. The rejection alone does not establish a source error. |
| The source update was sent before assignment but took effect later, or never took effect | Investigate the source-to-OMS update timing or failure if that update would have changed eligibility. |
| Only the rejection or a later balance is available | The store's reported outcome is known; the assignment-time cause is not. |

Do not change inventory, release reservations, reroute orders, or replay feeds to test these explanations. If the relevant historical balance cannot be recovered, hand off the order line, facility, timestamps, and missing evidence instead of assigning a cause.

### Separate Future Supply From Shopify Presell Availability

An imported purchase-order line or arrival date confirms only that the corresponding source data is present. It does not establish that the variant is eligible for presell, that Shopify accepted the listing update, or that the storefront offers the variant for preorder.

For the same product, variant, shop, and observation time, inspect these stages separately:

- **Future supply:** the PO line, status, remaining quantity, receiving facility, and exact date field.
- **Presell computation:** the active pre-order/backorder category, available future supply, and calculated promise date in the installed flow.
- **Shopify publication:** the mapped variant, publication result, active/inactive presell metadata, and inventory policy. A parent-product tag or a generated feed alone does not prove that the variant update succeeded.
- **Storefront result:** the selected variant's displayed date and preorder availability, checked independently of import or job completion.

If the same arrival metadata appears against several locations, establish whether it belongs to the product/variant, a supply facility, or an inventory channel. Compare the PO's receiving location and configured distribution/publication mapping before treating repeated metadata as separately available stock at every node. The reviewed presell variant-metadata payload is not a location-level inventory-quantity update.

Keep the supplier's expected receipt/arrival date, the presell storefront promise, any linked sales-order-item promise, and ship-group estimated ship/delivery dates separate. Record each field's source, scope, time zone, and update time; matching labels or dates do not establish identical meaning. In the reviewed OMS path, the PO item's `estimatedDeliveryDate` can be assigned to a linked sales-order item's `promisedDatetime`. That is distinct from a Shopify variant's presell metadata or the ship group's estimated dates.

The reviewed Shopify connector maps `fulfillAt` to the ship group's `estimatedShipDate`, not `shipAfterDate`. During the reviewed OMS preparation step, detected preorder/backorder ship groups have `estimatedShipDate` cleared and skip the ordinary ship/delivery estimate fallback. Do not apply an ordinary in-stock fallback or assume every supplied estimate is preserved without checking the installed versions and processing path.

Use [Purchase Order Upload](https://github.com/hotwax/oms-documentation/blob/ca98c89eec3a379c3e2ebb7aef2247875bf8cf4f/documents/retail-operations/orders/pre-orders/purchase-order-uploads.md) and [Presell Audit](https://github.com/hotwax/oms-documentation/blob/ca98c89eec3a379c3e2ebb7aef2247875bf8cf4f/documents/retail-operations/orders/pre-orders/audit-pre-order.md) for the workflow concepts. Confirm the installed path and actual schedule; do not copy a fixed cadence or change eligibility, mappings, inventory policy, dates, or jobs during triage.

## 3. Compare Kits In Complete-Kit Units

First confirm which system computes the kit's availability and whether the installed flow uses OMS component associations. A Shopify-native bundle or a different ERP item type may use a different path.

For an OMS component-derived kit in the reviewed implementation:

1. Verify each effective component association and its required quantity. A missing association or invalid definition needs investigation; it is not interchangeable with a valid kit that has zero availability.
2. At each eligible physical facility, use each component's applicable available quantity, rather than its raw on-hand count.
3. Divide each component's available quantity by the quantity required for one kit, round down to complete kits, and take the smallest result.
4. Complete this calculation separately at each facility before combining complete-kit contributions for a channel. Do not combine loose components from different facilities to construct a kit that no facility can fulfill.

**Example:** A kit requires two units of component A and one of component B. At one facility, the applicable available quantities are 21 A and 9 B. A supports 10 complete kits and B supports 9, so the component-based result is 9 kits before any additional kit/channel policy.

For the same two-A/one-B kit, components split across facilities are not interchangeable with complete kits at a facility:

| Facility | Applicable Available A | Applicable Available B | Complete Kits |
| --- | --- | --- | --- |
| First facility | 4 | 0 | 0 |
| Second facility | 0 | 2 | 0 |

The aggregate component totals are four A and two B, but neither facility can supply a complete kit. This component-derived path therefore contributes zero complete kits from these two facilities, rather than pooling their loose components to advertise two kits. The numbers are illustrative available quantities, not raw QOH or a real inventory snapshot.

The reviewed component-based path accounts for component-level safety stock and brokering eligibility, and can apply configured holds. Additional kit/channel rules can reduce the final published quantity. Do not reuse the example as a universal formula for a different publishing model or deduct the same safeguard twice.

## 4. Separate Reservation, ERP Export, And Fulfillment

For an order with both in-stock and preorder lines, collect the following for **each line and ship group**, rather than relying on the order header alone:

| Question | Evidence To Inspect |
| --- | --- |
| Is the line approved and where is it assigned? | Item status, physical facility or queue, ship group, and routing history. |
| Has physical inventory been reserved? | Reservation quantity and timestamp, linked inventory item, and inventory-history entry at the assigned facility. A location assignment alone is insufficient. |
| Is pending demand reflected in online availability? | The active ATP calculation, relevant queue quantities, applicable store settings, and the latest published result. |
| Does the preorder line have a future supply assignment? | Its purchase-order or future-inventory reference, quantity, expected date, and location mapping. This is distinct from a reservation of physical stock. |
| Is the order eligible for ERP export? | The installed export rules, product and location mappings, customer prerequisites, holds, and any waiting or error result. |
| Has the ERP accepted it? | A correlated ERP order ID and the per-order result, followed by line/location verification in the ERP. A produced or sent batch is not enough. |
| May fulfillment start? | The applicable release policy for the order, ship group, or location, and the actual fulfillment state. |

The reviewed OMS allocation service does not create a physical reservation when moving an item to a virtual facility, and treats an item in `ITEM_CREATED` as a location decision rather than the first reservation. Separately, the reviewed online-ATP calculation can reduce advertised availability for queued demand when the relevant store setting enables reservation logic. Therefore, the absence of a physical reservation alone proves neither that the item is unprotected online nor that overselling has occurred. Verify both paths and their timestamps.

ERP export is another decision. The reviewed NetSuite batch path selects orders and applies order-level prerequisites, so a line-level mapping or hold can affect the order's export eligibility. However, a preorder line is not automatically a reason to hold the order: that implementation has preorder-location handling and configurable brokering-queue location handling. Confirm the installed mapping and selection rules instead of assuming that all lines must be physically available before export, or that in-stock lines are always sent immediately.

For downstream record and billing reconciliation, use [Fulfillment And Invoice Status Troubleshooting](../shopify/fulfillment-status-troubleshooting.md).

Treat **reserve available items**, **create the ERP sales order**, and **release items for fulfillment** as separate requirements. A Ship Complete setting does not establish that a reservation or export succeeded. For mixed-location orders, explicitly confirm whether the intended release policy applies to the entire order or separately to each location, and which system implements it. Do not change that setting to repair an unexplained inventory discrepancy.

## 5. Measure The Actual Delay

Build a timeline for the affected record:

- Source transaction or order change
- OMS import and its record-level result
- Routing or reservation decision, when applicable
- Export selection or inventory calculation
- Message/feed production and delivery attempt
- Destination processing result and readback

These are separate paths and milestones; their order depends on the integration. Inventory publication and sales-order export need separate evidence even when both are described as “sync.”

Inspect each relevant job's scope, schedule, paused state, recent runs, and errors using [Inspect service jobs](../maarg/service-jobs.md). Follow batch, feed, or remote-operation references with [Investigate system messages](../maarg/system-messages.md). A producer's successful run can leave work waiting downstream, and a configured cadence is not an end-to-end completion time.

If an expected record was never selected, investigate eligibility. If it was selected but remains queued, investigate processing and delivery. If the destination reports success but quantities still differ, compare the actual item, location, measure, and timestamp again. Verify the destination result before treating the discrepancy as resolved.

### Read Publisher Outcomes Before Retrying

Use this read-only check when a Shopify publisher job completed but inventory events remain unresolved. This subsection was verified on November 9, 2026 against **Shopify connector v4.3.19** and **Company App v2.10.1**. The latest published distribution by publication time, Maarg v6.3.24, selects that connector in its active default component set. Company is a separate frontend release. Confirm installed versions and the actual job service before applying these details; the demo remained at sign-in, so no live publisher or recovery outcome was verified.

1. Follow the existing [Company inventory-sync monitor](https://github.com/hotwax/oms-documentation/blob/3c150b0c753d78547173d6b73117a5e87d7f60ca/documents/system-admin/administration/company/manage-shopify-inventory-sync.md). Identify **Channel inventory events** or **Physical inventory events**, the shop, inventory channel or Shopify location, and the affected event IDs. Keep the signed delta separate from the resulting inventory balance.
2. In **Inventory sync > Jobs**, select the already configured publisher job and inspect **Recent runs** without changing or running it. Record its service, currently configured scope, run time, errors and available result figures. Confirm the specific run's recorded parameters through the approved run-history process before treating that scope as historical evidence. An all-shops run does not isolate the affected shop. Company v2.10.1 omits zero-valued figures in this dialog; a missing figure alone does not prove zero or a failed backend read.
3. Read the actual result and event/batch evidence together. The result fields below belong to specific services, not every inventory job:

| Evidence | Interpretation and next read |
| --- | --- |
| Physical drain: **Stopped because** is `unpublishable-remaining`, with **Still pending** greater than zero | In this reviewed path, a shop without a write-capable default Shopify remote can retain unassigned events while other shops continue. The drain records a warning without raising a service error for this outcome. Ask the integration owner to identify the affected shop and verify its remote selection/access; do not reconnect or expand access during diagnosis. |
| Channel event: nonzero individual delta, no batch, and **Waiting** | Company derives this badge from the event delta and missing message, without consulting the underlying detail status. Ask the integration owner to distinguish `DETAIL_PENDING` from `DETAIL_NOOP` or terminal `DETAIL_ERROR`. The channel publisher settles a grouped zero total as no-op and a fractional grouped total as error, without creating a message for those details. Neither is automatically eligible for another ordinary batching pass. |
| Physical event: cancelled diagnostic batch | Physical zero-sum or fractional groups instead receive a cancelled diagnostic message. Read its explanation before interpreting cancellation as a delivery failure. Such a message can count toward **Messages created** without changing Shopify inventory. |
| Drain reports an empty eligible queue, or **Messages created** is positive | Follow the affected event to its batch, delivery result and destination evidence. These producer figures do not establish that every original event reached Shopify. They are not counts of products or units synchronized. |

Keep the publisher's selection/settlement result separate from the sender's result. An event still eligible but unbatched, a no-op group, a terminal invalid group, a cancelled diagnostic message and a failed outbound batch need different investigations. Preserve the group total, underlying status, message reference if present, and first meaningful reason. If the UI does not expose that evidence, request a read-only check through the approved support process rather than inferring it from **Waiting**.

For example, nonzero channel details for the same grouped inventory item and target location can offset to zero. Their individual deltas may still produce **Waiting** badges even after the backend settles them as no-op. That example does not prove that unrelated events cancel each other or that a reported stock discrepancy is resolved.

Do not round a fractional group, edit ledger statuses, discard pending events, resend a cancelled diagnostic message, or start an inventory reset to clear a badge. Delta publication uses an incremental adjustment; a reset writes an absolute quantity and needs its own reconciliation and approval. Before any authorized recovery, establish the failed stage, prior attempts and their destination outcomes, the exact affected scope, and how duplicate or stale work will be prevented. Preserve an unknown delivery outcome as unknown until the owner reconciles it.

Public UI source references: [Company delivery badges](https://github.com/hotwax/company/blob/143de5652be6b7ef02d795c5bede57828ce67763/src/utils/inventoryEvents.ts) and [recent-run figures](https://github.com/hotwax/company/blob/143de5652be6b7ef02d795c5bede57828ce67763/src/components/common/ServiceJobDetailsModal.vue).

### Triage Inventory Failure Reports Without Replaying Them

Use this read-only procedure when an inventory-update email or CSV lists failed records, especially repeated inventory-item or location identifier errors. An export is evidence of what its reporting process selected, not a live inventory balance or a list of unique products. Do not upload it as an adjustment file or use it to trigger a bulk retry.

**Prerequisites:** authorized access to the complete original report, its producing job/configuration, the relevant Shopify shop, and the installed integration's mappings and delivery history. Start from [Inspect service jobs](../maarg/service-jobs.md) and [Investigate system messages](../maarg/system-messages.md) for Maarg-managed work. A legacy or external reporting job may not appear in Company; have its integration owner identify the actual producer instead of substituting the nearest similar job.

1. **Establish the report's scope.** Record generation time and time zone, reporting window, filters, limit/pagination and the actual job/run reference if available. Download the complete authorized attachment rather than counting preview rows. Confirm whether it contains attempts, current failures or a historical selection. If the export omits row timestamps or run IDs, record that limitation; do not assign the email's sent time to every attempt or assume that each new email represents a new execution.
2. **Keep row count, affected targets and stock separate.** Preserve the original rows, then summarize exact duplicates and distinct target combinations separately. Include the integration configuration, verified shop, inventory item and location in the comparison key; retain missing values as unresolved. Map configuration identifiers to shops before combining reports. A shared SKU or location name is not a safe cross-shop key. Repeated rows for the same target may represent separate attempts, and a target can carry different attempted quantities or errors. Do not discard that history or sum an `available` value as units lost or stock requiring adjustment.
3. **Read the response, not only the status code.** Separate an inventory-item error from a location error, missing stock association, access failure and an unknown response. A generic HTTP failure does not identify the failed field. Preserve the first meaningful message, attempted identifiers, quantity measure and request/result correlation privately. Treat “invalid” as a reason to verify identity in the actual destination, not proof that a product was deleted or that its quantity is zero.
4. **Reconcile the target read-only.** In the selected Shopify shop, verify the exact product variant and inventory-item identity, the intended location and the item's inventory level at that location. Then compare those identities with the configuration/mapping and the actual failed request. Shopify models an inventory level as an inventory item at a location; a valid variant or item alone does not establish that location-level state. Keep an unavailable or denied read distinct from a confirmed missing record. Use the applicable [Shopify product-sync checks](../shopify/product-sync.md) when identity import is in question, and the current-inventory read above only when the installed monitor supports the affected path.
5. **Compare reports only after aligning scope.** For the same confirmed configuration/window rules, calculate target combinations present in both reports, newly listed and no longer listed. Also compare response categories and attempt details. A missing key may have succeeded, fallen outside a window/limit, been filtered out or stopped being attempted. Its absence alone is not recovery. A smaller headline count can conceal a largely different affected set.
6. **Verify the eventual result.** Correlate any later attempt with its destination response and the same shop/item/location readback, accounting for legitimate later stock changes. If no later result is accessible, keep the outcome unknown. Ask the responsible owner to establish the failed stage and current backlog before proposing a scoped correction. Do not remap identifiers, enable tracking, activate a location, reset stock, resend or expand access as a diagnostic shortcut.

**Check the already-produced message, not only today's mapping.** In the separately source-reviewed Shopify connector **v4.3.23** event senders, retries use the stored query and variables instead of rebuilding them from current mappings. The physical sender requires the stored destination; the channel sender has a legacy fallback for older messages without one. A corrected current mapping alone therefore does not establish that an existing message now targets the corrected identity. Have the integration owner inspect that message and its actual destination before recovery. This behavior is not asserted for every inventory job or legacy report producer.

**Synthetic example:** A first complete report has five rows across targets A, B and C; a later report has four rows across C, D and E. The row count fell, but both reports still cover three distinct targets and only C is shared. Neither A nor B is proved fixed, and the reports do not establish a total stock discrepancy. This example illustrates comparison logic, not a connector's report schema or a real incident.

This report-triage addition was reviewed on November 15, 2026 against Shopify's [InventoryItem](https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryItem) and [InventoryLevel](https://shopify.dev/docs/api/admin-graphql/latest/objects/InventoryLevel) contracts. Report columns, retention, producer selection and current destination state must be verified for the installed route; the Company publisher details above are not asserted for a legacy CSV reporter. The authorized demo reached sign-in only, so no authenticated report, mapping, failed request or recovery was runtime-verified.

## Escalate With A Small, Read-Only Evidence Pack

Provide support with:

- Environment, installed app/connector versions, active integration paths, and relevant configuration scope
- Mapped product and location identifiers, exact quantity labels and units, and timestamped before/after values
- For Shopify holds, the affected draft/order/transfer, hold creation or release evidence, named quantity states, adjustment-history creator, and the event/batch/current-read timestamps
- For shared availability, ownership/subsidiary scope, participating stores, overlapping source facilities, destination mappings, and evidence of how each store's demand affects the pool
- For kits, effective component quantities and per-facility calculations
- Order and item identifiers, ship groups, queues, reservations, future-supply references, and the routing run
- For presell, the PO receiving facility, category state, mapped Shopify variant, separate publication/storefront outcomes, and each date field's scope and source
- Relevant job/run, message/feed, and ERP correlation IDs with the first meaningful error or waiting reason
- For Shopify publishers, the service and run-specific scope, stopped reason and pending count when returned, underlying detail/group outcome, and each affected batch or missing message reference
- For failure reports, complete-export scope/limits, raw-row and distinct-target counts, missing identity fields, response categories, cross-report changes and the later result supporting any claimed recovery
- The expected reservation, export, and release behavior, identifying whether each is confirmed configuration or a requested change

Share only the necessary records through the approved support channel. Remove credentials and unrelated customer data from screenshots or logs.

{% hint style="warning" %}
Do not reset inventory, broadly resync products or orders, rerun allocation, enable Test Drive, replay integration messages, or post an order directly to the ERP merely to make counts match. These actions can change reservations, create duplicate downstream work, or erase useful evidence. Have the responsible owner establish the failed stage and approve a targeted recovery first.
{% endhint %}
