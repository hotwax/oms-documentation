---
description: >-
  Query Cycle Count data via GraphQL (moqui-gql), handle connection pagination
  vs. bounded nested lists, and resolve common GraphQL errors.
---

# Read-Only Cycle Count Query Diagnostics

Use this guide when a Cycle Count GraphQL integration cannot find a count, gets truncated sessions/items/locks, or receives query errors (`moqui-gql 1.5.2`).

## Inspect the Installed Schema

Fetch the instance's GraphQL SDL at `GET /rest/s1/graphql/sdl` (see [Getting Started](getting-started.md)) to verify available roots, filterable fields, and pagination limits on that environment. (For REST endpoints, see [REST API Explorer](rest-api-explorer.md).)

## Select Counts Without Ambiguity

- **By ID:** Use the `cycleCount` root with `workEffortId`.
- **By name:** When querying `cycleCounts`, filter `workEffortTypeId = "CYCLE_COUNT_RUN"` and `facilityId`—`cycleCounts` reads `WorkEffort` records, so matching by `workEffortName` alone can return non-cycle-count records.

| Field | Use |
| --- | --- |
| `workEffortId`, `workEffortName`, `workEffortTypeId`, `facilityId`, `statusId` | Count identity, type, facility, and lifecycle state |
| `inventoryCountImportId`, `workEffortId` | Session identity and parent count link |
| `importItemSeqId`, `productId`, `productIdentifier` | Item identity (pair `inventoryCountImportId` + `importItemSeqId` when deduplicating across sessions) |
| `quantity`, `systemQuantityOnHand`, `isRequested` | Counted quantity, system snapshot, and directed/requested flag |

## Pagination vs. Bounded Nested Lists

- **Nested `sessions` and `locks` are bounded plain lists (default `5`):** They do not expose connection cursors—a returned list of 5 does not mean only 5 exist.
  - To paginate all sessions, query the `cycleCountSessions` root filtered by `workEffortId` and follow its connection cursors.
  - For items, use the session's `items` connection or query the `cycleCountItems` root filtered by `inventoryCountImportId` (nested `items` defaults to `100`).
  - For `locks`, pass an explicit limit argument supported by the schema (there is no cursor connection).

## Common GraphQL Errors

| Error | Fix |
| --- | --- |
| `FIRST_REQUIRED` / `FIRST_TOO_LARGE` | Supply a `first` page size within the schema's allowed maximum. |
| `FIELD_NOT_FILTERABLE` / `OPERATOR_NOT_ALLOWED` | Filter only on fields/operators marked filterable in the SDL (selectable fields aren't automatically filterable). |
| `DEPTH_EXCEEDED` / `COST_EXCEEDED` | Reduce query nesting and selected fields, or request smaller pages. |
| `THROTTLED` | Honor the returned rate-limit budget and back off retries. |
| Auth / permission denied | Verify caller identity and artifact permissions via [User Accounts](user-accounts.md) and [Groups And Artifact Authorization](authorization-groups.md). |

For CSV exports from the UI, see [Cycle Count Export Troubleshooting](../launchpad/cycle-count/export-troubleshooting.md).
