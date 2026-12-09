---
description: Create a dataset from a table or SQL query and maintain the fields and metrics used by your reports.
---

# Create and manage datasets

Create a dataset in [Tathya](https://tathya.hotwax.io/) when you want to reuse the same data, filters, and metric definitions across multiple charts.

Before you start, confirm that your account can create datasets and access the reporting database and schema you need. To build a dataset from a query, you also need access to **SQL Lab**. To edit an existing dataset, you need edit access to that dataset.

| If you need to report on… | Use… |
| --- | --- |
| One existing table or view | A physical dataset that points to that table or view |
| A subset of records, a join across tables, or fields computed in SQL | A virtual dataset that uses a saved SQL query |

## Create a dataset from a table or view

1. Open **Datasets** and select **+ Dataset**.
2. Select your **Database**, **Schema** if applicable, and **Table**.
3. Select **Add**. Open the new dataset from the **Datasets** list to check its columns or start a chart.

## Create a dataset from a SQL query

1. Open **SQL Lab** and go to **SQL Editor**.
2. Select your reporting **Database** and **Schema**, if applicable.
3. Write a `SELECT` query. Select the columns you need, use distinct names for the result columns, and start with a short date range to check the results.
4. Select **Run**. In the results, check that one row represents what you expect, such as one order or one order item. Check the date range and compare a few totals with a report you trust.
5. From **Save**, select **Save dataset**. Choose the option to save a new dataset, enter a descriptive name, and save it. Find the dataset by name in **Datasets**.

For example, a dataset with one row per order could use this query if your source has these fields. Replace the table name, column names, and dates with the ones you verified in your reporting database.

```sql
SELECT
  order_id,
  entry_date AS order_date,
  status_id AS order_status
FROM order_header
WHERE entry_date >= '2026-01-01'
  AND entry_date < '2026-01-08';
```

The saved query defines which rows the dataset can return. If you keep the example dates, charts using the dataset can only report on that week. Set the query's date range to match your intended reporting scope before you save.

## Update a dataset

1. Open **Datasets**, find the dataset, and choose the pencil icon to edit it. For a shared dataset, check which charts and dashboards use it before changing fields, metrics, or SQL.
2. Make the change you need:
   - **Source**: Review the source table or the SQL behind a virtual dataset. If you change SQL, run the updated query in SQL Lab first and check that existing chart fields still appear in the results.
   - **Columns**: Review display labels and choose which fields can be filtered or used to group results. Mark date or timestamp fields as temporal where appropriate.
   - **Calculated columns**: Add an expression that runs for each row, such as assigning orders to a status category.
   - **Metrics**: Save a reusable calculation, such as `COUNT(DISTINCT order_id)`. Use a name that describes what the metric measures.
3. Select **Save**. Open a chart that uses the dataset, run it for a known date range, and check its totals and filters. If you changed a shared dataset, check the dashboards that use it too.

For a change that would remove or rename fields used in existing reports, create a new dataset and validate the replacement charts before switching them over. Check which reports use a dataset before deleting it.

## Use a dataset in a chart

1. Open the dataset from **Datasets**. In the chart editor, choose the visualization and configure the columns, metrics, and date filters it should use.
2. Run the chart and check the output. Select **Save** to name it and, if needed, add it to a new or existing dashboard.
3. Before sharing the dashboard, ask an intended viewer to check that the charts load with their own access.

## Troubleshoot access and results

| What you see | What to check |
| --- | --- |
| **SQL Lab** or **+ Dataset** is missing | Ask your Tathya administrator to check your authoring permissions. |
| A database or schema is missing | Confirm which reporting connection you should use and ask your administrator to check your access to it. |
| A dataset opens but has no edit action | Ask the dataset owner or administrator to review your edit access. |
| The query or chart shows no rows | Check the database, schema, date range, and filters. Run a small query against a date when you know data exists. |
| A chart total is higher than expected | Check whether a join returns multiple rows for each record you are counting. Compare a few record IDs with your source. |
