---
description: >-
  Upload Cycle Count CSV files directly over HTTPS, track asynchronous
  ImportInventoryCounts messages, and verify created counts.
---

# Upload Cycle Count Files Over HTTPS

Use this guide when an integration uploads Cycle Count CSV files directly to OMS (bypassing the Cycle Count App's mapping screen) and needs to verify message processing and created counts.

Check the installed contract in **Developer > REST APIs** under `inventory-cycle-count` (see [REST API Explorer](../../maarg/rest-api-explorer.md)), and confirm the consumer job for `ImportInventoryCounts` is enabled/scheduled in [Service Jobs](../../maarg/service-jobs.md) (seeded paused in default distributions).

## CSV Format

Send a UTF-8 CSV with exact service column headers as the first row (do not use app mapping names like `productSku` or `facility`, and do not prepend an entity/service row). Preserve leading zeros in identifiers.

| CSV Header | Required | Notes |
| --- | --- | --- |
| `countImportName` | Yes | Identifies the count name and import session. Reuse the same name across rows belonging to one count. |
| `facilityId` | Recommended | Internal OMS facility ID (takes precedence over `externalFacilityId`). |
| `externalFacilityId` | Alternative | Resolved against facility external ID (first match used). |
| `purposeType` | Recommended | `DIRECTED_COUNT` (default when omitted) or `HARD_COUNT`. |
| `productId` | For directed rows | Internal OMS product ID (takes precedence over `idType`/`idValue`). |
| `idType` | With `idValue` | Active product identification type (e.g. `SKU`). |
| `idValue` | With `idType` | Product identifier value (takes first active match ordered by `fromDate`). |
| `estimatedStartDate` | Optional | `MM-dd-yyyy HH:mm:ss` in the facility's time zone (falls back to server zone). |
| `estimatedCompletionDate` | Optional | `MM-dd-yyyy HH:mm:ss`. Validation checks format only, not ordering against start date. |

**Important importer behaviors:**
- **Reuse & duplicates:** The importer reuses the first matching count with the same `countImportName` and facility while in `CYCLE_CNT_CREATED` status and appends rows to its session without deduplicating. Re-uploading the same file adds duplicate product rows. Once a count moves past Created, a new upload creates a separate count with the same name.
- **No dry-run:** Row validation runs asynchronously when `ImportInventoryCounts` consumes the message; uploading a test CSV creates live counts.

## Upload Endpoint

- **Method & Path:** `POST inventory-cycle-count/cycleCounts/upload`
- **Body:** `multipart/form-data` with the CSV attached in the `contentFile` part (include the filename on the multipart part; do not send raw `text/csv` or JSON).
- **Response:** Returns `systemMessageId` and `contentLocation` with initial status `SmsgReceived`. Count/session IDs are not returned synchronously because row import runs asynchronously.

If a request times out or returns an ambiguous error, inspect existing messages before re-uploading.

## Track the Import Message

1. Poll `GET inventory-cycle-count/cycleCounts/systemMessages?systemMessageId=<id>&systemMessageTypeId=ImportInventoryCounts` (note: `/systemMessages/{systemMessageId}` is a write route, not a singular `GET`). If `systemMessageId` was lost, query by `messageText=<contentLocation>` or inspect [System Messages](../../maarg/system-messages.md).
2. Paginate with zero-based `pageIndex` and `pageSize` (check `X-Total-Count`, `X-Page-Index`, `X-Page-Size`, `X-Page-Max-Index`). Note that the app's recent-upload widget only displays the latest 100 messages from the last 24 hours.
3. On failure, inspect `GET inventory-cycle-count/cycleCounts/systemMessages/{systemMessageId}/errors`. To retrieve the uploaded CSV text, `GET inventory-cycle-count/cycleCounts/systemMessages/{systemMessageId}/downloadFile` returns JSON with the content in `csvData`.

| Status | Meaning |
| --- | --- |
| `SmsgReceived` | Queued for consumption (failed attempts can return a message here while incrementing `failCount`). |
| `SmsgConsuming` | Currently being processed by a worker. |
| `SmsgConsumed` | Consumer finished; verify the created count and items below. |
| `SmsgError` | Failed and exhausted retries; check `/errors` before resetting or replaying. |
| `SmsgCancelled` | Marked cancelled (does not roll back changes already committed by an active worker). |

## Verify Created Counts and Items

Because the importer does not store a direct foreign key from `systemMessageId` to `workEffortId`, verify the result against OMS:

1. Search `GET inventory-cycle-count/cycleCounts/workEfforts` with `facilityId`, `keyword`, and status filters (defaults to Created and In Progress, so include later statuses when checking older runs; `pageIndex` starts at `0`, default `pageSize=20`).
2. Read `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}` and `GET inventory-cycle-count/cycleCounts/workEfforts/{workEffortId}/sessions` to confirm `workEffortId` and `inventoryCountImportId`.
3. Read `GET inventory-cycle-count/cycleCounts/sessions/{inventoryCountImportId}/items` (and `/items/count`, which returns `{count: N}`). Note that `/items` joins inventory records by `facilityId`—without a `facilityId` filter, a single import item can repeat across multiple inventory facilities. Deduplicate by `inventoryCountImportId` + `importItemSeqId`.
4. Confirm store visibility using the [app verification checklist](import-troubleshooting.md#verify-the-count-before-stores-begin). For results exports after counting, see [Cycle Count Export Troubleshooting](export-troubleshooting.md).
