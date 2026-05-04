---
name: create-interactive-warehouse
description: Create a Snowflake interactive warehouse for low-latency query serving with interactive tables
---

# Create Interactive Warehouse

## Purpose

Create a Snowflake **interactive warehouse** — a specialized warehouse designed for sub-second, low-latency queries against interactive tables. Interactive warehouses are required before creating interactive tables.

## Collect Inputs

Before generating any SQL, ask the user for:

1. **Warehouse name** — the name for the interactive warehouse (e.g., `FINSERV_HOL_IWH_3`)
2. **Tables to associate** — list of interactive tables to serve from this warehouse (e.g., `ANALYTICS.PORTFOLIO_MIX_CURRENT_IT, ANALYTICS.PORTFOLIO_MIX_HISTORICAL_IT`)

## Generation Requirements

Generate a `CREATE INTERACTIVE WAREHOUSE` statement with the following specifications:

### SQL Statement

```sql
CREATE INTERACTIVE WAREHOUSE <warehouse_name>
  TABLES (<table_1>, <table_2>, ...)
  WAREHOUSE_SIZE = 'XSMALL'
  AUTO_SUSPEND = 86400
  AUTO_RESUME = TRUE;
```

### Parameters

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| TABLES | User-provided list | Associates interactive tables with the warehouse and starts cache-warming immediately |
| WAREHOUSE_SIZE | XSMALL | Sufficient for HOL-scale interactive table serving |
| AUTO_SUSPEND | 86400 | Minimum allowed value for interactive warehouses (24 hours). Values below 86400 cause a compilation error. |
| AUTO_RESUME | TRUE | Automatically resumes when interactive tables receive queries |

## Important Notes

- The user's role must have `CREATE INTERACTIVE WAREHOUSE ON ACCOUNT` privilege
- Interactive warehouses are separate from standard warehouses — they are dedicated to serving interactive table queries
- One interactive warehouse can serve multiple interactive tables
- Do NOT use `ACCOUNTADMIN` — the warehouse should be created with the user's current role

## After Generation

After creating the warehouse:
1. Execute the CREATE statement
2. Verify it exists (note: use `SHOW WAREHOUSES`, not `SHOW INTERACTIVE WAREHOUSES` which is invalid syntax):
   ```sql
   SHOW WAREHOUSES LIKE '%<warehouse_name>%';
   ```
3. Confirm the state is `STARTED` or `SUSPENDED` (both are normal)
