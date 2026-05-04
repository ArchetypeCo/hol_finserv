---
name: create-interactive-table
description: Create a Snowflake interactive table from a source table or query, with interactive warehouse validation
---

# Create Interactive Table

## Purpose

Create a Snowflake **interactive table** — a materialized, low-latency copy of a source table or query result that is automatically kept in sync. Interactive tables are served by an interactive warehouse and provide sub-second query response times for agent and dashboard workloads.

## Collect Inputs

Before generating any SQL, ask the user for:

1. **Interactive table name** — fully-qualified name (e.g., `ANALYTICS.PORTFOLIO_MIX_CURRENT_IT`)
2. **Source table or query** — either a table name (e.g., `ANALYTICS.PORTFOLIO_MIX_CURRENT`) or a SELECT statement for more complex sources (e.g., a JOIN of multiple tables)
3. **Refresh warehouse** — a **standard** warehouse used to refresh the interactive table (e.g., `FINSERV_HOL_WH`)
4. **Interactive warehouse** — the interactive warehouse that will serve queries for this table (e.g., `FINSERV_HOL_IWH_3`)
5. **Cluster key** — one or more columns for clustering (REQUIRED — interactive tables will not create without a cluster key)
6. **Target lag** — how fresh the data should be (default: `'1 minute'`)

## Validation

Before generating the CREATE statement, **validate that the standard warehouse exists**:

```sql
SHOW WAREHOUSES LIKE '<warehouse_name>';
```

- If the warehouse **exists** and type is `STANDARD`, proceed with creation
- If the warehouse **does not exist**, stop and tell the user to create one

## Generation Requirements

Generate a `CREATE OR REPLACE INTERACTIVE TABLE` statement.

### When source is a simple table

```sql
CREATE OR REPLACE INTERACTIVE TABLE <interactive_table_name>
  TARGET_LAG = '<target_lag>'
  WAREHOUSE = <standard_warehouse>
  CLUSTER BY (<cluster_key>)
  AS SELECT * FROM <source_table>;
```

### When source is a query (e.g., a JOIN)

```sql
CREATE OR REPLACE INTERACTIVE TABLE <interactive_table_name>
  TARGET_LAG = '<target_lag>'
  WAREHOUSE = <standard_warehouse>
  CLUSTER BY (<cluster_key>)
  AS <source_query>;
```

### Parameters

| Parameter | Description |
|-----------|-------------|
| TARGET_LAG | Maximum allowed staleness (e.g., `'1 minute'`, `'5 minutes'`, `'downstream'`) |
| WAREHOUSE | A **standard** warehouse used for refreshing the table (NOT the interactive warehouse) |
| CLUSTER BY | Required clustering key — pick the most common filter/join column |

## Important Notes

- **CLUSTER BY is mandatory** — interactive tables fail to create without it. Pick a logical partition column (e.g., TICKER, DATE, INDUSTRY).
- **WAREHOUSE must be a standard warehouse** — the interactive warehouse serves queries automatically but CANNOT be used as the refresh warehouse. Using an interactive warehouse here causes: `Warehouse must not be an interactive warehouse`.
- The interactive warehouse (`FINSERV_HOL_IWH_1`) automatically serves queries against all interactive tables in the account — no explicit binding is needed.
- The source table/query must exist and be accessible before creating the interactive table.
- Interactive tables automatically refresh based on the TARGET_LAG setting.
- The first refresh may take a moment; check status with `SHOW INTERACTIVE TABLES`.
- Do NOT use `ACCOUNTADMIN` — create with the user's current role.

### Snowflake Runtime Pitfalls (Lessons Learned)

1. **CLUSTER BY is required** — without it: `An interactive table must contain clustering keys`
2. **WAREHOUSE must be STANDARD** — using an interactive warehouse causes: `Warehouse 'X' must not be an interactive warehouse`
3. **`INTERACTIVE_WAREHOUSE` is NOT a valid property** — do not try to set it; interactive warehouses serve tables automatically
4. **Use `SHOW WAREHOUSES`** not `SHOW INTERACTIVE WAREHOUSES` — the latter is invalid syntax

## After Generation

After creating the interactive table:
1. Execute the CREATE statement
2. Associate the table with the interactive warehouse:
   ```sql
   ALTER WAREHOUSE <interactive_warehouse> ADD TABLES (<interactive_table_name>);
   ```
3. Verify it exists and check its refresh status:
   ```sql
   SHOW INTERACTIVE TABLES LIKE '%<table_name>%';
   ```
4. Confirm the table is refreshing or has completed its initial refresh
5. Optionally, run a test query to verify data:
   ```sql
   SELECT COUNT(*) FROM <interactive_table_name>;
   ```
