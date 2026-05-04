---
name: source-recent-data
description: Generate a Snowpark Python stored procedure to incrementally load recent market data via yfinance (delta from MAX(DATE) per ticker)
---

# Source Recent Market Data (Incremental)

## Purpose

Generate a Snowpark Python stored procedure that incrementally loads **only new** daily OHLCV data from Yahoo Finance via `yfinance`. The procedure queries the target table to find the latest date per ticker, then downloads only the data from that date forward — avoiding duplicates and minimizing API calls.

## Collect Inputs

Before generating any code, ask the user for:

1. **Procedure name** — the fully-qualified name (e.g., `RAW.SP_LOAD_RECENT_TICKER_DATA`)
2. **Ticker list** — comma-separated symbols (e.g., `AAPL, MSFT, GOOGL, JPM, BAC`)
3. **Target source table** — the table to check for existing data and write new data to (e.g., `RAW.TICKER_HISTORY`)

## Generation Requirements

Generate a `CREATE OR REPLACE PROCEDURE` statement with the following specifications:

### Procedure Signature
- One input parameter:
  - `TICKERS VARCHAR` — comma-separated ticker symbols
- Returns `VARCHAR` — a summary message

### Mandatory Clauses
- `LANGUAGE PYTHON` (no equals sign — `LANGUAGE = PYTHON` causes a compilation error)
- `RUNTIME_VERSION = '3.11'`
- `PACKAGES = ('snowflake-snowpark-python', 'yfinance', 'pandas', 'pytz', 'tzdata')` (pytz and tzdata are **required** — without them yfinance fails with `'No time zone found with key America/New_York'`)
- `ARTIFACT_REPOSITORY = snowflake.snowpark.pypi_shared_repository`
- `EXTERNAL_ACCESS_INTEGRATIONS = (FINSERV_HOL_YFINANCE_EAI)`
- `HANDLER = 'run'`

### Python Handler Logic

The `run(session, tickers: str) -> str` function must:

1. Parse the `tickers` string into a list (split by comma, strip whitespace, uppercase)
2. **Query the target table** to find the MAX(DATE) per ticker:
   ```python
   max_dates_df = session.sql(f"""
       SELECT TICKER, MAX(DATE) AS MAX_DATE
       FROM {target_table}
       WHERE TICKER IN ({ticker_in_clause})
       GROUP BY TICKER
   """).to_pandas()
   ```
3. Build a dictionary of `{ticker: max_date}` from the query results
4. For tickers NOT in the table, use a default start date (30 days ago)
5. **Use `yf.Ticker(symbol).history()` per-ticker** (do NOT use `yf.download()` — it returns empty DataFrames with multi-level column issues in the Snowflake runtime):
   ```python
   for ticker in ticker_list:
       tkr = yf.Ticker(ticker)
       df = tkr.history(start=start_date, end=end_date)
   ```
6. For each ticker's DataFrame:
   - Drop rows where Close is NaN (`df.dropna(subset=['Close'])`)
   - Drop any rows where DATE <= the existing MAX(DATE) for that ticker (safety check)
   - Iterate rows and build a list of lists: `[ticker, idx.date(), float(Open), float(High), float(Low), float(Close), int(Volume)]`
7. **Use `session.create_dataframe(rows, schema=schema)`** with a StructType schema and list-of-lists data (do NOT use `session.write_pandas()` or pass a pandas DataFrame — these fail in the Snowflake runtime):
   ```python
   from snowflake.snowpark.types import StructType, StructField, StringType, DateType, FloatType, LongType
   schema = StructType([
       StructField("TICKER", StringType()),
       StructField("DATE", DateType()),
       StructField("OPEN", FloatType()),
       StructField("HIGH", FloatType()),
       StructField("LOW", FloatType()),
       StructField("CLOSE", FloatType()),
       StructField("VOLUME", LongType())
   ])
   snowpark_df = session.create_dataframe(rows, schema=schema)
   snowpark_df.write.mode("append").save_as_table(target_table)
   ```
8. Return: `"{N} new rows loaded for {M} tickers"`

### Edge Cases to Handle
- **Ticker has no existing data** — treat as new; download last 30 days
- **Ticker is already up to date** (MAX(DATE) = today or yesterday if markets are closed) — skip it, report "already current"
- **yfinance returns no new data** — report "no new data available" (e.g., weekends, holidays)
- **Empty target table** — if the table exists but has no rows, download last 30 days for all tickers

### Target Table Schema

Same as the historical loader — writes to the target table with this schema:

| Column | Type | Description |
|--------|------|-------------|
| TICKER | VARCHAR(10) | Stock symbol |
| DATE | DATE | Trading date |
| OPEN | FLOAT | Opening price |
| HIGH | FLOAT | Day's high |
| LOW | FLOAT | Day's low |
| CLOSE | FLOAT | Closing price |
| VOLUME | NUMBER(38,0) | Shares traded |

## Important Notes

- The `EXTERNAL_ACCESS_INTEGRATIONS` clause is required for yfinance to reach Yahoo Finance APIs
- This procedure is designed to be **idempotent** — running it multiple times should not create duplicates
- The procedure reads from AND writes to the same table — this is intentional for incremental patterns
- Use `MERGE` or date filtering to ensure no duplicate rows are inserted

### Snowflake Runtime Pitfalls (Lessons Learned)

These are critical issues discovered through testing that will cause silent failures:

1. **`LANGUAGE PYTHON` not `LANGUAGE = PYTHON`** — the equals sign causes `SQL compilation error: cannot set parameter 'LANGUAGE' at 'PROCEDURE'`
2. **`pytz` and `tzdata` packages are required** — the Snowflake Python runtime lacks timezone data. Without these, yfinance fails with `'No time zone found with key America/New_York'`
3. **Do NOT use `yf.download()`** — it returns empty DataFrames (shape `(0, N)`) in the Snowflake runtime due to multi-level column handling issues. Use `yf.Ticker(symbol).history()` per-ticker instead.
4. **Do NOT use `session.write_pandas()`** — it fails with `MissingDependencyError: pandas` even though pandas is installed. Use `session.create_dataframe(list_of_lists, schema=StructType(...))` with `write.mode("append").save_as_table()` instead.
5. **Do NOT pass a pandas DataFrame to `session.create_dataframe()`** — it raises `TypeError: create_dataframe() function only accepts data as a list, tuple or a pandas DataFrame` (the pandas path is broken). Use a list of lists with an explicit schema.
6. **Do NOT use `.to_pandas()`** on Snowpark DataFrames — it fails with `MissingDependencyError: pandas`. Use `.collect()` instead, which returns a list of Row objects you can iterate with `row['COLUMN_NAME']`.

## After Generation

After generating the procedure, also:
1. Execute the CREATE PROCEDURE statement
2. Test it: `CALL <procedure_name>('AAPL,MSFT')`
3. Verify incremental behavior:
   ```sql
   -- Check that running it again loads 0 new rows
   CALL <procedure_name>('AAPL,MSFT');
   -- Should return "0 new rows loaded" since data is current
   ```
4. Verify data continuity:
   ```sql
   -- No gaps in trading days
   SELECT TICKER, DATE, LAG(DATE) OVER (PARTITION BY TICKER ORDER BY DATE) AS PREV_DATE,
          DATEDIFF('day', LAG(DATE) OVER (PARTITION BY TICKER ORDER BY DATE), DATE) AS DAY_GAP
   FROM RAW.TICKER_HISTORY
   WHERE DATEDIFF('day', LAG(DATE) OVER (PARTITION BY TICKER ORDER BY DATE), DATE) > 4
   ORDER BY TICKER, DATE;
   ```
