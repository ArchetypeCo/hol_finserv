# Exercise 1: Data Sourcing with yfinance

## Overview

In this exercise, you'll use Cortex Code to build a **Snowpark Python stored procedure** that pulls historical stock market data from Yahoo Finance using the `yfinance` library. You'll do this through **ad-hoc prompting** — giving Cortex Code natural-language instructions and iterating on the results.

> **Time estimate:** ~25 minutes

---

## Prerequisites

Before starting, verify your environment is ready:

```sql
-- Run these in Cortex Code to confirm access
/sql SELECT CURRENT_USER();          -- Should show FINSERV_HOL_USER_<N>
/sql SELECT CURRENT_DATABASE();      -- Should show FINSERV_HOL_DB_<N>
/sql SHOW SCHEMAS IN DATABASE;       -- Should show RAW and ANALYTICS
```

If your database doesn't exist yet, create it:

```sql
/sql CREATE DATABASE IF NOT EXISTS FINSERV_HOL_DB_<N>;
/sql CREATE SCHEMA IF NOT EXISTS FINSERV_HOL_DB_<N>.RAW;
/sql CREATE SCHEMA IF NOT EXISTS FINSERV_HOL_DB_<N>.ANALYTICS;
/sql USE DATABASE FINSERV_HOL_DB_<N>;
```

Replace `<N>` with your assigned user number.

---

## Part 1: Create the Historical Data Table

First, create the target table that will hold ticker price history.

**Prompt Cortex Code:**

> Create a table called RAW.TICKER_HISTORY with columns for: TICKER (VARCHAR), DATE (DATE), OPEN (FLOAT), HIGH (FLOAT), LOW (FLOAT), CLOSE (FLOAT), and VOLUME (NUMBER). Make TICKER and DATE the primary key.

**Expected result:** Cortex Code generates and executes the DDL:

```sql
CREATE OR REPLACE TABLE RAW.TICKER_HISTORY (
    TICKER  VARCHAR(10)   NOT NULL,
    DATE    DATE          NOT NULL,
    OPEN    FLOAT,
    HIGH    FLOAT,
    LOW     FLOAT,
    CLOSE   FLOAT,
    VOLUME  NUMBER(38,0),
    PRIMARY KEY (TICKER, DATE)
);
```

---

## Part 2: Build the Historical Data Loader

Now you'll ask Cortex Code to generate a stored procedure that uses yfinance to pull data. This is where you'll practice **ad-hoc prompting** — describing what you want in natural language.

**Prompt Cortex Code:**

> Create a Snowpark Python stored procedure called RAW.SP_LOAD_TICKER_HISTORY that:
> - Takes two parameters: TICKERS (a comma-separated string of ticker symbols) and START_YEAR (an integer)
> - Uses the yfinance library to download historical daily OHLCV data for those tickers from the start year to today
> - Writes the data to RAW.TICKER_HISTORY, replacing any existing data for those tickers
> - Returns a summary string with the number of rows loaded
> - Uses the external access integration FINSERV_HOL_YFINANCE_EAI
> - Needs packages: snowflake-snowpark-python, yfinance, pandas

### What to Look For

When Cortex Code generates the procedure, review it for:

- [ ] **EXTERNAL_ACCESS_INTEGRATIONS** — Must reference `FINSERV_HOL_YFINANCE_EAI`
- [ ] **PACKAGES** — Must include `yfinance` and `pandas`
- [ ] **HANDLER** — Should be a Python function name
- [ ] **Error handling** — Should handle API failures gracefully
- [ ] **Data transformation** — yfinance returns a pandas DataFrame that needs to be converted to Snowpark format

### Common Issues & Fixes

| Issue | Fix |
|---|---|
| `yfinance` download returns empty DataFrame | Check ticker symbols are valid (e.g., AAPL not Apple) |
| Permission denied on external access | Verify `FINSERV_HOL_YFINANCE_EAI` is granted to your role |
| "Unknown function" error | Ensure `PACKAGES` clause includes all dependencies |
| Data type mismatch on VOLUME | Cast VOLUME to INTEGER — yfinance returns float for volume |

---

## Part 3: Execute the Procedure

Load data for a set of financial services tickers:

```sql
/sql CALL RAW.SP_LOAD_TICKER_HISTORY('AAPL,MSFT,GOOGL,AMZN,JPM,BAC,GS,MS,BLK,V', 2024);
```

**Verify the data:**

```sql
-- Row count by ticker
/sql SELECT TICKER, COUNT(*) AS NUM_ROWS, MIN(DATE) AS EARLIEST, MAX(DATE) AS LATEST FROM RAW.TICKER_HISTORY GROUP BY TICKER ORDER BY TICKER;
```

You should see ~1,200+ rows per ticker (roughly 252 trading days per year × number of years).

---

## Part 4: Explore the Data

Practice asking Cortex Code ad-hoc questions about the loaded data:

**Try these prompts:**

1. > Show me the top 5 best single-day percentage gains across all tickers since 2023

2. > Which ticker has had the highest total volume in the last 30 days?

3. > Create a query that calculates 50-day and 200-day moving averages for AAPL and flags golden cross / death cross events

Notice how each prompt requires you to describe the full context. Cortex Code doesn't "remember" your data model between prompts unless you tell it. This is where **skills** will help — which you'll explore in Exercise 2.

---

## Part 5: Build the Recent Data Loader (Incremental)

Now create a second procedure that only loads **new data** — from the last date in the table to today.

**Prompt Cortex Code:**

> Create a stored procedure called RAW.SP_LOAD_RECENT_TICKER_DATA that:
> - Takes one parameter: TICKERS (comma-separated string)
> - For each ticker, queries RAW.TICKER_HISTORY to find the MAX(DATE)
> - Uses yfinance to download data from that date + 1 day to today
> - Inserts only the new rows (no duplicates)
> - Uses the external access integration FINSERV_HOL_YFINANCE_EAI
> - Returns a summary: "{N} new rows loaded for {M} tickers"

### Key Difference from Part 2

This procedure must:
1. **Query Snowflake first** to find the latest date per ticker
2. **Download only the delta** from yfinance
3. **Avoid duplicates** — use MERGE or filter by date

This is a common pattern in data engineering: initial bulk load followed by incremental refreshes.

---

## Checkpoint

By the end of this exercise, you should have:

- [x] `RAW.TICKER_HISTORY` table with historical OHLCV data
- [x] `RAW.SP_LOAD_TICKER_HISTORY` — bulk historical loader
- [x] `RAW.SP_LOAD_RECENT_TICKER_DATA` — incremental loader
- [x] Familiarity with prompting Cortex Code for stored procedure generation
- [x] Understanding of external access integrations for API egress

---

## Reflection

Before moving to Exercise 2, note:

1. **How many prompts did it take** to get the stored procedure right?
2. **Did you need to correct** anything in the generated code?
3. **How much context** did you have to provide in each prompt?

You'll compare this experience against using a **pre-built Cortex Code Skill** in the next exercise.
