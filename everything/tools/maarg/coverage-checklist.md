---
description: >-
  Track which Maarg support and developer workflows have operational guides,
  which reuse existing documentation, and what still needs deeper coverage.
---

# Maarg Documentation Coverage

This checklist tracks the **Maarg v6.4.0** documentation expansion. It records publication status checked on **October 12, 2026**, against `everything-bagel-pub` at commit `009787b80d2e0af36d6e11890fe963139a77ee06`.

**Merged** means a guide is present in that checked publication-branch snapshot. All 26 platform/support workflow families below now have merged dedicated guides, including the former proposals in PRs #1902–#1905. Merged status establishes guide presence only; it does not establish product deployment or runtime acceptance.

The goal is a usable backend manual for support engineers, developers, and administrators. A guide should explain how to find the right screen, interpret the result, recognize a failure, and decide what is safe to do next.

## Fulfillment Queue Backfill: October 11, 2026

The proposed [Fulfillment Queue Troubleshooting guide](../launchpad/fulfillment/README.md) replaces the former blanket indexed-record deletion recipe with a read-only, modern OMS investigation. It distinguishes the indexed Open queue from shipment-backed In Progress and Completed lists, explains their status, facility, date, grouping, and result limits, and covers cancelled or reassigned work, failed reads, partial lookup details, carrier-error evidence, bounded recovery, and outcome verification. The linked [Order Fulfillment overview](../order-flow/order-fulfillment.md) now separates picking, packing, shipping, and downstream delivery. Navigation points to the diagnostic guide once rather than duplicating the same page.

This addition is source-verified against Fulfillment App v4.2.2, OMS component v3.3.3, and Poorti v3.3.3. The latest distribution by publication time remains v6.3.9, published October 8 at 13:34:59 UTC; its active manifest includes the reviewed backend components and Shopify connector v4.3.8. XML-commented components were excluded. The semver-higher v6.4.2 was published earlier, and standalone Poorti v3.4.1 is not the included v3.3.3 baseline. Fulfillment App v4.2.2 is a separate standalone release, not a frontend pin or installation claim.

The cloud demo reached sign-in, so no authenticated queue, installed pairing, carrier result, or recovery outcome was verified. Related workflow pages and seven existing screenshots were reviewed; no new or borrowed screenshots are introduced. Customer reports informed investigation priorities but are not published as reproduced defects. This business-workflow addition does not change the 26-family platform count or the independent open product-import, transfer-sync, and Cycle Count import batches.

Remaining priorities: verify a synthetic cancelled/reassigned queue and partial shipment read on an approved installed pairing; backfill fresh-read checks for Receiving App v4.2.2 history after an uncertain receipt, because reopening its dialog can show previously loaded data and a failed history fetch can appear empty; confirm receiving-history product-name changes against release and installation evidence; retain the existing export/import runtime and consumer-screenshot backlog.

## How Coverage Is Counted

- Count a coherent workflow once. A parent screen, list, detail page, and dialog do not become four separate documentation gaps.
- Search the entire documentation set before declaring a workflow missing. Existing Shopify, Unigate, webhook, deployment, and monitoring pages were reviewed for overlap.
- Use the current OMS flow when an equivalent exists. Historical implementation instructions do not establish the current service-job behavior.
- Distinguish generic platform operation from a provider-specific recipe. A Shopify sync article can be useful without covering the generic message or job tools.
- Use release-pinned source for action semantics, and identify the different runtime version used for screenshots. A screenshot of a filter does not validate a write operation or a populated result.
- Do not treat every release-manifest component as an enabled screen. Optional integrations, tenant extensions, wrappers, print templates, and test screens require separate relevance checks.

The matrix groups **26 platform/support workflow families**, with **26 merged dedicated guides** in the checked publication-branch snapshot. Customer-driven business guides are tracked separately below; adding one does not change this platform count.

This is guide-presence coverage, not a claim that the whole manual is complete or that the procedures have passed end-to-end tests. Runtime acceptance, safe failure examples, security-owner review, deployment differences, and customer-driven business workflows remain.

## Platform And Support Coverage

| # | Workflow Family | Publication Status And Guide | Remaining Verification |
| --- | --- | --- | --- |
| 1 | System Tasks | **Merged:** [Dedicated guide](system-tasks.md) | Populated task detail, history, and approved lifecycle example; list/filter screenshots already available |
| 2 | Relational database schema checks | **Merged:** [DB Missing Columns](db-missing-columns.md) | Isolated example with an actual missing column and generated SQL; current demo result is a clean scan |
| 3 | Service Jobs and Job Runs | **Merged:** [Dedicated runbook](service-jobs.md) | Representative successful/failed runs and approved recovery demonstration in an isolated environment |
| 4 | System Message investigation | **Merged:** [Dedicated runbook](system-messages.md) | Safe synthetic payload/error/history example and integration-specific replay verification |
| 5 | MDM configuration | **Merged:** [Dedicated guide](data-manager-configuration.md) | Approved sample configuration/template walkthrough; filter screenshot does not validate configuration changes |
| 6 | MDM import monitoring and failures | **Merged:** [Dedicated runbook](data-manager-imports.md) | Synthetic success, partial failure, cancellation, and crash-recovery examples |
| 7 | REST API discovery | **Merged:** [REST API Explorer](rest-api-explorer.md) | Safe API contract example and an explicitly approved test request if execution coverage is needed |
| 8 | Runtime log-file inspection | **Merged:** [Log Files](log-files.md) | Runtime verification and synthetic log example for the release-pinned screen; distinguish it from other log viewers |
| 9 | Search schema and indexing administration | **Merged:** [Search Admin](search-admin.md) | Approved isolated examples of schema differences and indexing completion; current screenshots only inspect controls/dialogs |
| 10 | Read-only indexed-document queries | **Merged:** [Solr Search](solr-search.md) | Sanitized representative results and failed-query examples; current screenshot shows the blank form |
| 11 | Order-routing execution diagnosis | **Merged:** [Order Routing Run Diagnostics](order-routing-runs.md) | Safe linked group/batch/run/log example; filter visibility alone does not validate execution outcomes |
| 12 | Getting started, version checks, and navigation | **Merged:** [Getting Started](getting-started.md) | Access-denied and session-expiry examples remain untested |
| 13 | Message Types and Remotes administration | **Merged:** [Message Types And Remotes](message-configuration.md) | Blank type form observed only; approved synthetic transport, mapping, shared-configuration, and receiver verification remain |
| 14 | Data Documents and Data Feeds | **Merged:** [Data Documents And Data Feeds](data-documents-feeds.md) | Generated/indexed payloads, release-specific output/window behavior, and receiver outcomes remain untested |
| 15 | Entity inspection and relationships | **Merged:** [Entity Inspection](entity-inspection.md) | Synthetic record-level relationship example remains untested |
| 16 | SQL Runner and SQL Script Runner | **Merged:** [SQL Tools](sql-tools.md) | Only literal SELECT and form evidence, with isolated change/recovery examples pending |
| 17 | Service definitions and execution tools | **Merged:** [Service Definitions And Execution](service-tools.md) | Approved service execution and downstream completion examples pending |
| 18 | Raw entity import, export, and snapshots | **Merged:** [Raw Entity Data Movement](entity-data-movement.md) | Authorized format round trips, partial failures, and isolated recovery pending |
| 19 | User-account administration | **Merged:** [User Accounts And Access Diagnosis](user-accounts.md) | Source-verified only; security-owner review and approved synthetic lifecycle/denial examples for the deployed realm |
| 20 | User groups, artifact groups, and authorization | **Merged:** [Groups And Artifact Authorization](authorization-groups.md) | Source-verified only; approved positive/negative permission tests, deployment policy review, and safe synthetic identities |
| 21 | Token administration | **Merged:** [Token Administration](token-administration.md) | Source-verified only; credential-specific issuance, expiry, replacement, and containment verification under an approved secure process |
| 22 | Component upgrades and recovery | **Merged:** [Component Upgrade Diagnosis](component-upgrades.md) | Populated failures and approved isolated repair/rollback outcomes remain |
| 23 | System dashboard, instances, threads, and caches | **Merged:** [Runtime Health Diagnostics](runtime-health.md) | Multi-node incident and approved recovery examples, active Instances probes untested |
| 24 | Audit, visit, and performance diagnostics | **Merged:** [Audit And Performance](audit-performance.md) | Synthetic populated records and effective deployment collection/retention verification remain |
| 25 | Resource inspection | **Merged:** [Resource Inspection](resource-inspection.md) | Source-verified only; an owner-approved synthetic location and metadata/content/download examples remain |
| 26 | Entity synchronization | **Merged:** [Entity Synchronization](entity-synchronization.md) | Selection/window/dependent validation, populated history, and destination outcomes pending |

## NetSuite Order Push Backfill: October 17, 2026

The proposed [NetSuite order-push and mapping diagnostic guide](../Netsuite/order-push-troubleshooting.md) follows the current Company monitor through order selection, Data Manager processing, actual mapping and destination acknowledgement. It covers prerequisites, navigation, pending-versus-eligible scope, bounded cached histories, ignored rule-condition warnings, blank correlation fields, sales-channel/department/location identity and uncertain outcomes. It avoids history deletion, blanket replay and assumed mapping fallbacks.

The source baseline is Company App v2.8.0 and NetSuite connector v3.3.6, with relevant Data Manager behavior checked at util v4.3.3. The latest distribution by publication time remains v6.3.13, published October 16 at 12:21:21 UTC. Its active manifest declares NetSuite connector v3.3.6, but the default production component set excludes this optional connector. Company v2.8.0 is a separate frontend release. Commented entries were ignored; neither publication nor manifest presence establishes installation.

The complete linked processing, entity, fulfillment and inventory guides were reviewed, including the actual pixels of both Data Manager/System Messages filter images. No new image is used as runtime proof. Demo access reached sign-in only; installed-version pairing, populated monitor results, destination acceptance and recovery remain unverified. This business-workflow addition leaves the 26 platform families unchanged.

Active drafts [#1918](https://github.com/hotwax/oms-documentation/pull/1918), [#1923](https://github.com/hotwax/oms-documentation/pull/1923), [#1928](https://github.com/hotwax/oms-documentation/pull/1928), [#1929](https://github.com/hotwax/oms-documentation/pull/1929), [#1932](https://github.com/hotwax/oms-documentation/pull/1932) and [#1934](https://github.com/hotwax/oms-documentation/pull/1934) retain their distinct fulfillment, receiving and count work. Priority remains approved isolated acceptance, unknown/partial correction outcomes, agreed recount selection and valuation, and incremental results. Further source-qualified gaps include Shopify held-inventory comparisons and modern variance-reason administration. Consumer navigation in merged #1935 and Products screenshots in [#1927](https://github.com/hotwax/oms-documentation/pull/1927) stay separate. Support reports are leads, not independently reproduced defects.

**November 12, 2026 checkpoint:** The existing fulfillment/billing guide now adds [later-payment deposit diagnosis](../shopify/fulfillment-status-troubleshooting.md#trace-a-later-shopify-payment-to-its-netsuite-deposit), linked from the order-push guide. It separates Shopify transaction evidence, OMS payment/history, current per-payment selection and claims, remote deposit results and accounting application. It does not generalize a post-checkout incident into an unsupported-feature claim or prescribe legacy feed reruns. New source checks use Shopify 4.6.3 and optional NetSuite 3.6.2; older sections retain their baselines. All 356 distribution releases were checked: latest remains Maarg 6.6.3, published November 10 at 13:38:12 UTC. Active default membership includes Shopify but not NetSuite; Company 2.10.1 remains standalone. Demo access stops at sign-in, so installation, schedules, populated records and recovery outcomes remain unverified. No new screenshot or operational action. All 26 platform families and earlier backlog remain, including intake #1966, inventory/publisher #1937, transfer closure #1967 and approved synthetic receiving/count and consumer screenshot work. Next: verify installed payment/deposit routing and approved late-payment, preparation-failure, missing-result and duplicate-risk examples.

**November 14, 2026 checkpoint:** The existing order-push guide now adds [customer-identity triage](../Netsuite/order-push-troubleshooting.md#check-customer-identity-at-the-stage-that-uses-it): configured customer selection, a missing bill-to NetSuite identity, the facility-default alternative, and a rejected or stale destination reference. It distinguishes current party mappings, the order's saved customer identity and the actual request, without prescribing customer changes, history deletion or reprocessing. New behavior is source-verified at optional NetSuite v3.6.3 in the separately published Maarg v6.6.4; earlier guide baselines remain explicit. All 360 distribution releases were checked: latest by publication is v6.3.29, published November 13 at 14:07:46 UTC, with optional NetSuite v3.3.13. Both releases exclude NetSuite from their default production set; standalone Company v2.10.1 and Receiving v4.2.4 do not establish installation. The demo still reaches sign-in only, so populated identity selection, customer results, destination merge behavior and recovery remain unverified. No new screenshot or operational action. All 26 platform families and earlier backlog remain, including inventory/publisher #1937, intake #1966, transfer closure #1967, catalog readiness #1970 and approved synthetic receiving/count and consumer screenshot work. Next: verify the installed customer producer and order resolver with approved missing-identity, waiting, conflicting saved-identity and unknown-result examples; retain late-payment/deposit verification and existing coverage integration conflicts.

**November 16, 2026 checkpoint:** The fulfillment guide now adds [package-aware NetSuite shipment diagnosis](../shopify/fulfillment-status-troubleshooting.md#trace-netsuite-boxes-before-shipment-import), separating box polling, package-file import, shipment selection and per-package tracking. It explains presence versus completeness, no-box read limits, blank tracking, and the first-created-shipment scope without prescribing replay or data changes. New behavior is source-verified at optional NetSuite v3.3.14; payment/customer sections retain their separate baselines. All 361 distribution releases were checked: latest by publication is v6.3.30, published November 14 at 11:46:12 UTC, with optional NetSuite v3.3.14. Separately published Maarg v6.6.4 includes optional NetSuite v3.6.3; neither default production set includes NetSuite. Company v2.10.1 and Receiving v4.2.4 remain standalone, not proof of installation. Demo access still stops at sign-in; installed jobs/schema, populated boxes and end-to-end tracking remain unverified. No new screenshot or operational action. All 26 platform families and earlier backlog remain, including inventory/publisher #1937, intake #1966, transfer closure #1967, catalog readiness #1970 and approved synthetic receiving/count and consumer screenshot work. Next: verify approved zero-box, partial-box, blank-tracking and split-shipment examples on the installed path; retain customer/payment verification and existing coverage integration conflicts.

**November 30, 2026 checkpoint:** [Disabled or duplicate customer diagnosis](../Netsuite/order-push-troubleshooting.md#when-the-order-points-to-a-disabled-or-duplicate-customer) distinguishes an effective order role from the linked party's status, and separates customer identity from POS order export and acknowledgement. Source-checked against the optional NetSuite connector v3.6.3 party resolution; hosted and installed behavior remain unverified.

## Existing Documentation To Reuse

These pages contain useful domain-specific detail. They should remain the primary source for that detail rather than being copied into each platform guide.

- [Shopify product sync](../shopify/product-sync.md): configuration, shared/per-shop job responsibilities, the message-to-MDM pipeline, and legacy migration
- [Unigate email integration](../unigate/email-integration.md): tenant onboarding, provider configuration, credentials, and validation
- [Custom webhook mechanism](../../knowledge-base/custom-webhook-mechanism.md): business event, DataDocument, DataFeed, and message architecture
- [Post-migration sanity checks](../../monitoring/README.md): cross-platform checks; use the generic Maarg runbooks for screen-level investigation and obtain specific approval for changes

These articles do not replace current OMS operating instructions. Use [Service Jobs](service-jobs.md) and [System Messages](system-messages.md) for the supported investigation paths; do not apply historical monitoring thresholds or recovery actions without checking the installed implementation.

## Customer-Support Backfill: October 10, 2026

The merged [Shopify Transfer Sync investigation guide](../shopify/transfer-sync-troubleshooting.md) connects native transfer monitoring with receiving reconciliation and channel/physical-location inventory events. It covers ownership and start-date eligibility, staging versus record-level delivery, missing or ambiguous mappings, list/history limits, and approval-bound recovery. The receiving guide and Shopify navigation link to it. Duplicate product mappings can block native creation for a whole order; the guide does not prescribe keeping an arbitrary listing or toggling sync as a repair.

Source verification uses Company App v2.7.0 and Shopify connector v4.3.8 separately. The latest distribution by publication time remains Maarg v6.3.9, published October 8 at 13:34:59 UTC, with active Poorti v3.3.3 and connector v4.3.8 pins. Commented components were ignored. The higher-numbered v6.4.2 was published October 7 with Poorti v3.4.1 and connector v4.4.2. Company v2.7.0, published October 9, is a standalone frontend release; the distribution manifest does not establish its installation.

The guide distinguishes physical native-owner suppression from aggregate-channel routing, and ATP-to-Shopify-Available event delivery from physical quantity-on-hand and derived-kit reset exceptions. It uses the current Company flow and links to the existing inventory monitor rather than introducing legacy Job Manager screenshots. The four images across that complete inventory workflow and the linked System Messages filter image were inspected in full. No new image or runtime proof is claimed. The read-only demo remained at sign-in; installed versions, permissions, delivery outcomes, and any recovery remain unverified.

This addition leaves the platform-family count unchanged. Transfer-sync PR #1913 and Cycle Count import/recount PR #1912 are merged in the October 12 snapshot. Remaining priorities are approved synthetic runtime verification of transfer and count workflows, safe correction outcomes, and the receiving-history work below. The fulfillment-queue guide remains in draft PR #1918. Reports remain investigation leads, not reproduced defects.

## Next Work Batches

1. **Keep publication and verification status separate.** The 26 platform guides are merged. Continue their remaining checks below and refresh this snapshot after later documentation merges. A published guide does not turn a source-only procedure into runtime acceptance.
2. **Complete support examples.** Add synthetic job/message/import/routing failures and verification of their downstream outcomes. Keep replay, cancellation, and lock recovery behind an explicit approved test procedure.
3. **Validate access procedures.** Have the identity/security owner review the deployed authentication and authorization policy before any synthetic lifecycle or positive/negative permission tests. Never generate a credential or expose an identity merely to obtain a screenshot.
4. **Validate data and recovery outcomes.** Use approved isolated examples for entity formats, feed/synchronization selection and time boundaries, upgrade failures, and repair/rollback. Record resulting state and downstream verification.
5. **Verify diagnostic collection.** Add synthetic multi-node audit/visit/performance cases and check effective collection, node scope, and retention settings.
6. **Backfill customer-driven business workflows.** Prioritize recurring support questions and confirmed release changes across OMS record inspection, decision rules, Shopify setup/imports, order routing, fulfillment, and connector administration. Reuse existing domain guides before adding another page.
7. **Review specialized tools when needed.** Test/validation dashboards, AI operations, optional preorder, and tenant-specific screens need their own audience, version, security, and environment assessment. Their presence in a manifest alone is not a documentation priority.

## Product Import Backfill: October 10, 2026

The existing [Shopify product sync guide](../shopify/product-sync.md) now covers missing Draft/prelaunch products, effective query filters, product/variant identity, the separate selected-product path, stage-specific verification, bounded recent views, and approved recovery. The existing navigation path and the `run-and-verify-a-sync` anchor are preserved. This is a substantive update to the current Company workflow rather than a duplicate guide or a legacy created-products-feed recipe.

The source baseline is Company App v2.7.0 with connector v4.3.8 reviewed separately. The connector's default bulk query excludes Archived products, not Draft; custom queries can override that default. Product import has no inventory-tracking or Online Store publication gate in this reviewed path. Full sync retains eligibility filtering and is not forced recreation or deletion reconciliation. The selected-product path has a first-250-variants limit per product, and a per-product synced result can include unchanged data. These distinctions are documented without asserting a customer's deployed configuration or changing launch/publication decisions.

The latest distribution by publication remains Maarg v6.3.9, with active connector v4.3.8 and Poorti v3.3.3. XML comments were excluded. Standalone Poorti v3.4.1 and Company v2.7.0 releases do not establish inclusion or installation. Demo sign-in remains pending, so this batch is source-verified only; no live import, migration, retry, or correction was performed.

The complete related product-operation and console pages were read, and their nine referenced images plus the System Messages filter image were visually reviewed. Loading-only and older console illustrations are not reused as current-flow screenshots. This target-branch guide contains no screenshot, credential-entry recipe, private connection example, or customer-specific data. The consumer-branch illustration cleanup remains separate.

Product-import PR #1915 is merged in the October 12 snapshot, alongside PRs #1912 and #1913. Next priorities: approved runtime checks for Draft and archived/custom-filter cases, targeted partial or unknown outcomes, products with more than 250 variants, identifier conflicts, and safe count/receiving corrections. Fulfillment-queue diagnosis is covered by the separate draft PR #1918. Reports remain leads rather than reproduced defects.

## Verification Standard For Future Updates

A workflow is ready to call **runtime-verified** only when its actual steps, resulting state, and meaningful failure case have been checked in an appropriate environment. Otherwise label it **source-verified** or **UI-observed**, state the runtime version, and describe exactly what remains untested. Never create production data, rerun an integration, change access, alter a schema, or expose private information solely to obtain a screenshot.

## Customer-Support Backfill: October 6, 2026

The [Cycle Count Export Troubleshooting guide](../launchpad/cycle-count/export-troubleshooting.md) adds source-verified coverage for history loading, queued generation, disabled downloads, file retrieval, local saving, and report-scope validation. It is merged in the October 8 publication snapshot, but is not runtime-verified. The published frontend baseline is Cycle Count App v5.2.1; a separate build-specific section covers merged source for Error/No file labels, the latest-error dialog, and inconclusive error-detail responses. The Poorti v3.3.2 baseline is compared with corrected v3.3.3 and v3.4.1 generation code. The guide includes a preservation and outcome-verification checklist for approved recovery. No installed pairing or live export outcome is claimed.

Remaining work: inspect an approved synthetic export end to end, including an empty selection and retrieval failure; verify the installed versions, effective export selection, and file retention. This business-workflow addition does not change the 26-family platform coverage count above. Continue the remaining platform verification and customer-driven backlog rather than treating this one guide as completion.

Release review late on October 6 found Maarg v6.4.1 (published 13:06:27 UTC) as the latest publication. Its active manifest pins Poorti v3.4.1; the same day's v6.3.5 pins Poorti v3.3.3. Both include the reviewed CSV generation correction. XML-commented entries were excluded. These distribution checks do not update the v6.4.0 platform-guide baseline automatically or establish deployment. Cycle Count App v5.2.1 remains the newest published app release at this check; its later merged error-display change is documented conditionally, not as a released or installed feature. Other message/fulfillment changes require their own tagged-source comparison before updating a guide.

Priority after this update: confirm an authorized synthetic export fixture and installed versions; check empty-selection, failed generation, error-detail request failure, and readable output after approved recovery. The read-only demo check reached the sign-in page, so it supplied no authenticated fixture or installed-version evidence. Continue improving the merged receiving, order-sync, and product-import guides rather than adding duplicate generic guides; qualify new connector behavior against its exact release and configured route.

## Customer-Support Backfill: October 8, 2026

The merged [Cycle Count Import And Recount Troubleshooting guide](../launchpad/cycle-count/import-troubleshooting.md) fills the gap between a usable export and a store-ready recount. It covers template/mapping preparation, local parsing versus server acceptance, recent-history limits, asynchronous processing, error/file inspection, duplicate-prone name reuse, facility/date/product verification, and approval-bound correction. It uses the incoming `ImportInventoryCounts` path rather than assuming generic Data Manager log actions apply. Navigation and the merged export guide link to it. No customer incident, private source, or live data is reproduced.

The new guide is source-verified against Cycle Count App v5.2.1 and Poorti v3.3.3. A read-only demo check reached sign-in, so installed versions, a successful upload, invalid-input outcome, uncertain submission, safe correction, and store readiness remain unverified. No new screenshots are included. The linked System Messages filter image was inspected in full and remains consistent with its existing limited filter-only caption.

Release scope was refreshed separately: Maarg v6.3.9, published October 8 at 13:34:59 UTC, is the latest distribution by publication time. Its active `myaddons.xml` pins Poorti v3.3.3 and Shopify connector v4.3.8; XML-commented entries were excluded. The semver-higher v6.4.2 was published October 7 and pins Poorti v3.4.1 and connector v4.4.2. Cycle Count App v5.2.1 remains the latest standalone app release and is not a frontend pin in that distribution manifest. These facts do not establish installed versions or replace the platform guides' v6.4.0 source baseline.

Remaining priorities: approved synthetic export/import verification; source-qualified Draft/prelaunch product eligibility; exact-release native-transfer switch coverage; safe count/receiving correction procedures; and read-only diagnosis of reported fulfillment-queue symptoms. Customer reports are investigation leads, not reproduced defects. Receiving-history product-name changes require release and installation evidence before being described as available.

## Receiving History Backfill: October 12, 2026

The proposed update to [Investigate Receiving Discrepancies](../launchpad/receiving/README.md) adds order-wide and line-specific history navigation, released history fields, safe freshness checks after an uncertain submission, grouped/paginated-history limits, an outcome decision table, and correction boundaries. The existing navigation and guide path remain intact. It also qualifies the later box filters, `Scan all` label, and receipt-review safeguard so they are not presented as v4.2.2 controls.

Source verification uses Receiving App v4.2.2 and Poorti v3.3.3. The released dialog reads cached history; reopening it alone does not refresh. Re-entering transfer detail starts new reads, but an empty result can also follow a failed history read. The guide therefore requires preserved entries and authoritative receipt/line reconciliation before an approved retry. It does not prescribe a negative receipt, zero-and-complete, cancellation, or general inventory adjustment as a reversal.

All 316 published distribution records were reviewed by publication time. Maarg v6.3.9 remains latest, published October 8 at 13:34:59 UTC; production uses the active `oms-suite` group with Poorti v3.3.3, OMS v3.3.3, and connector v4.3.8. XML comments were excluded. Receiving v4.2.2 remains the latest of 72 standalone app releases reviewed, with no frontend pin in that distribution manifest. Release source, distribution inclusion, and installed runtime are separate checks.

The complete related Receiving pages, receipt-to-Shopify investigation, product-sync guide, entity-inspection guide, System Messages guide, and linked inventory-event workflow were reviewed. Receiving pages contain no screenshots. The five images in the linked System Messages and Company inventory workflow were inspected as actual pixels; they remain consistent with their existing limited captions. No image was added or reused to imply a live receipt result. The demo remains at sign-in, so runtime permissions, history reads, uncertain outcomes, corrections, and downstream results remain unverified.

Support correspondence and conversations supplied leads about uncertain receiving outcomes, receipt reconciliation, and history labels. Resolved correspondence was treated as resolved; reports do not establish a reproduced defect. Later history/cache/pagination source changes and requested product-name display changes need release and installation evidence before becoming default operating instructions. This batch does not overlap the open fulfillment draft #1918, deployment PR #1920, or the consumer Products update #1921.

Prioritized remaining work:

1. Approved synthetic receiving verification: successful and failed history reads, a lost submission response, repeated-product lines, completed orders, supplemental-history limits, and confirmed correction results across connected systems.
2. Safe count/import correction outcomes and store readiness after an unknown or partial submission, using the merged Cycle Count guides.
3. Review the existing fulfillment-queue draft #1918 and its runtime gap; customer-reported queue symptoms remain leads.
4. Consumer-guide version qualifications and screenshot recapture remain separate from this publication branch. The [Products update #1921](https://github.com/hotwax/oms-documentation/pull/1921) removes the stale workbench illustration; [product details](https://github.com/hotwax/oms-documentation/blob/df78e2e3e6479986e47c333f88b50f1d6cf47b75/documents/retail-operations/.gitbook/assets/product-details.png) and [Products settings](https://github.com/hotwax/oms-documentation/blob/df78e2e3e6479986e47c333f88b50f1d6cf47b75/documents/retail-operations/.gitbook/assets/products-settings.png) still require installed-build screenshot review. Do not replace them with unverified images or claim runtime acceptance of merged product-source changes.

This business-guide update leaves all 26 merged platform families unchanged.
