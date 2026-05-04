---
name: source-historical-data
description: Generate a Snowpark Python stored procedure to pull historical OHLCV market data via yfinance into RAW.TICKER_HISTORY
---

# Source Historical Market Data

## Purpose

Generate a Snowpark Python stored procedure that uses the `yfinance` library to pull historical OHLCV (Open, High, Low, Close, Volume) daily data for a set of stock tickers and writes the results to a Snowflake table.

## Collect Inputs

Before generating any code, ask the user for:

1. **Procedure name** — the fully-qualified name (e.g., `RAW.SP_LOAD_TICKER_HISTORY`)
2. **Ticker list** — comma-separated symbols (e.g., `AAPL, MSFT, GOOGL, JPM, BAC`)
3. **Start year** — integer year to begin pulling data from (e.g., `2020`)

## Generation Requirements

Generate a `CREATE OR REPLACE PROCEDURE` statement with the following specifications:

### Procedure Signature
- Two input parameters:
  - `TICKERS VARCHAR` — comma-separated ticker symbols
  - `START_YEAR INT` — the year to start from
- Returns `VARCHAR` — a summary message

### Mandatory Clauses
- `LANGUAGE PYTHON` (no equals sign — `LANGUAGE = PYTHON` causes a compilation error)
- `RUNTIME_VERSION = '3.11'`
- `PACKAGES = ('snowflake-snowpark-python', 'yfinance', 'pandas', 'pytz', 'tzdata')` (pytz and tzdata are **required** — without them yfinance fails with `'No time zone found with key America/New_York'`)
- `ARTIFACT_REPOSITORY = snowflake.snowpark.pypi_shared_repository`
- `EXTERNAL_ACCESS_INTEGRATIONS = (FINSERV_HOL_YFINANCE_EAI)`
- `HANDLER = 'run'`

### Python Handler Logic

The `run(session, tickers: str, start_year: int) -> str` function must:

1. Parse the `tickers` string into a list (split by comma, strip whitespace, uppercase)
2. **Use `yf.Ticker(symbol).history()` per-ticker** (do NOT use `yf.download()` — it returns empty DataFrames with multi-level column issues in the Snowflake runtime):
   ```python
   for ticker in ticker_list:
       tkr = yf.Ticker(ticker)
       df = tkr.history(start=start_date, end=end_date)
   ```
3. For each ticker's DataFrame:
   - Drop rows where Close is NaN (`df.dropna(subset=['Close'])`)
   - Iterate rows and build a list of lists: `[ticker, idx.date(), float(Open), float(High), float(Low), float(Close), int(Volume)]`
4. Delete existing rows for the requested tickers from the target table before inserting
5. **Use `session.create_dataframe(rows, schema=schema)`** with a StructType schema and list-of-lists data (do NOT use `session.write_pandas()` or pass a pandas DataFrame — these fail with a `MissingDependencyError: pandas` in the Snowflake runtime):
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
   snowpark_df.write.mode("append").save_as_table("RAW.TICKER_HISTORY")
   ```
6. Return a summary string: `"{N} rows loaded for {M} tickers from {START_YEAR}"`

### Error Handling
- Wrap the yfinance download in a try/except block
- If a ticker fails, log it but continue with other tickers
- If no data is returned at all, return a clear error message

### Target Table Schema

The procedure writes to `RAW.TICKER_HISTORY` with this schema (assume it already exists):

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

- Do NOT use `ACCOUNTADMIN` role — the procedure should be created with the user's current role
- The `EXTERNAL_ACCESS_INTEGRATIONS` clause is required for yfinance to reach Yahoo Finance APIs
- Always test with a small ticker list first (2-3 tickers) before loading the full universe
- Drop NaN rows (days with no trading) using `df.dropna(subset=['Close'])`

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
2. Test it with a small set: `CALL <procedure_name>('AAPL,MSFT', 2024)`
3. Verify the data: `SELECT TICKER, COUNT(*), MIN(DATE), MAX(DATE) FROM RAW.TICKER_HISTORY GROUP BY TICKER`
