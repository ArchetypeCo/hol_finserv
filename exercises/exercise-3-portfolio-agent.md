# Exercise 3: Build a Portfolio Rebalancing Agent

## Overview

This is the capstone exercise. You'll build a complete **Snowflake Intelligence agent** that a portfolio manager can use to analyze portfolio composition, compare against targets, and execute rebalancing actions — all through natural language conversation.

You'll create:
1. **Analytics tables** — portfolio holdings, industry mapping, portfolio mix
2. **Interactive tables** — for low-latency agent queries
3. **Semantic view** — for Cortex Analyst (natural language to SQL)
4. **Stored procedures** — for agent actions (rebalancing)
5. **Cortex Agent** — registered in Snowflake Intelligence

> **Time estimate:** ~45 minutes

---

## Data Model

```
RAW.TICKER_HISTORY (from Exercise 1)
    │
    ▼
ANALYTICS.PORTFOLIO_HOLDINGS          ANALYTICS.INDUSTRY_MAPPING
┌──────────────────────────┐          ┌──────────────────────────┐
│ TICKER        VARCHAR    │          │ TICKER        VARCHAR    │
│ SHARES_HELD   NUMBER     │          │ INDUSTRY      VARCHAR    │
│ AVG_COST      FLOAT      │          │ SECTOR        VARCHAR    │
│ ACQUIRED_DATE DATE       │          │ MARKET_CAP    VARCHAR    │
└──────────────────────────┘          └──────────────────────────┘
    │                                     │
    ▼                                     ▼
ANALYTICS.TARGET_WEIGHTS              ANALYTICS.PORTFOLIO_MIX_HISTORICAL
┌──────────────────────────┐          ┌──────────────────────────────┐
│ INDUSTRY      VARCHAR    │          │ DATE          DATE           │
│ TARGET_WEIGHT FLOAT      │          │ INDUSTRY      VARCHAR        │
└──────────────────────────┘          │ WEIGHT        FLOAT          │
    │                                 │ MARKET_VALUE  FLOAT          │
    ▼                                 │ TARGET_WEIGHT FLOAT          │
ANALYTICS.PORTFOLIO_MIX_CURRENT       │ DRIFT         FLOAT          │
┌──────────────────────────────┐      └──────────────────────────────┘
│ INDUSTRY       VARCHAR       │
│ CURRENT_WEIGHT FLOAT         │
│ TARGET_WEIGHT  FLOAT         │
│ DRIFT          FLOAT         │
│ MARKET_VALUE   FLOAT         │
│ NUM_TICKERS    NUMBER        │
└──────────────────────────────┘
```

---

## Part 1: Create Analytics Tables

### Step 1A: Portfolio Holdings

This table represents the portfolio's current positions.

**Prompt Cortex Code:**

> Create a table ANALYTICS.PORTFOLIO_HOLDINGS with columns: TICKER (VARCHAR), SHARES_HELD (NUMBER), AVG_COST (FLOAT), ACQUIRED_DATE (DATE). Then insert sample data for these positions:
>
> | Ticker | Shares | Avg Cost | Acquired |
> |--------|--------|----------|----------|
> | AAPL | 500 | 142.50 | 2022-03-15 |
> | MSFT | 350 | 285.00 | 2022-01-10 |
> | GOOGL | 200 | 98.75 | 2022-06-20 |
> | AMZN | 300 | 120.00 | 2022-04-05 |
> | JPM | 400 | 135.25 | 2021-11-01 |
> | BAC | 600 | 38.50 | 2021-08-15 |
> | GS | 150 | 325.00 | 2022-02-28 |
> | MS | 450 | 88.75 | 2022-05-12 |
> | BLK | 100 | 680.00 | 2021-12-20 |
> | V | 250 | 210.00 | 2022-07-01 |

### Step 1B: Target Weights

This table defines the target allocation percentages per industry. It will be used by the portfolio mix calculations and is editable via a stored procedure for rebalancing.

**Prompt Cortex Code:**

> Create a table ANALYTICS.TARGET_WEIGHTS with columns: INDUSTRY (VARCHAR), TARGET_WEIGHT (FLOAT). Insert these target allocations:
>
> | Industry | Target Weight |
> |----------|--------------|
> | Technology | 0.40 |
> | Banking | 0.30 |
> | Asset Management | 0.15 |
> | Financial Services | 0.15 |

### Step 1C: Industry Mapping

**Prompt Cortex Code:**

> Create a table ANALYTICS.INDUSTRY_MAPPING with columns: TICKER (VARCHAR), INDUSTRY (VARCHAR), SECTOR (VARCHAR), MARKET_CAP (VARCHAR). Insert mappings:
>
> | Ticker | Industry | Sector | Market Cap |
> |--------|----------|--------|------------|
> | AAPL | Technology | Consumer Electronics | Mega Cap |
> | MSFT | Technology | Software | Mega Cap |
> | GOOGL | Technology | Internet Services | Mega Cap |
> | AMZN | Technology | E-Commerce / Cloud | Mega Cap |
> | JPM | Banking | Diversified Banking | Large Cap |
> | BAC | Banking | Diversified Banking | Large Cap |
> | GS | Banking | Investment Banking | Large Cap |
> | MS | Banking | Investment Banking | Large Cap |
> | BLK | Asset Management | Investment Management | Large Cap |
> | V | Financial Services | Payment Processing | Mega Cap |

### Step 1D: Portfolio Mix — Historical

This table tracks how the portfolio's industry weights have changed over time.

**Prompt Cortex Code:**

> Create a stored procedure ANALYTICS.SP_CALCULATE_PORTFOLIO_MIX that:
> - Joins TICKER_HISTORY (CLOSE prices) with PORTFOLIO_HOLDINGS (shares) and INDUSTRY_MAPPING
> - For each date in TICKER_HISTORY, calculates: market value per ticker (CLOSE × SHARES_HELD), total portfolio value, weight per industry (industry market value / total portfolio value)
> - Joins ANALYTICS.TARGET_WEIGHTS to get the target weight per industry
> - Calculates DRIFT as (actual weight - target weight)
> - Writes results to ANALYTICS.PORTFOLIO_MIX_HISTORICAL
> - Creates the target table if it doesn't exist
>
> Then execute the procedure.

### Step 1E: Portfolio Mix — Current

**Prompt Cortex Code:**

> Create a view or table ANALYTICS.PORTFOLIO_MIX_CURRENT that shows the most recent date's data from PORTFOLIO_MIX_HISTORICAL joined with ANALYTICS.TARGET_WEIGHTS — one row per industry with: INDUSTRY, CURRENT_WEIGHT, TARGET_WEIGHT (from ANALYTICS.TARGET_WEIGHTS), DRIFT (CURRENT_WEIGHT - TARGET_WEIGHT), MARKET_VALUE, and NUM_TICKERS (count of tickers in that industry).

---

## Part 2: Create Interactive Tables & Warehouse

Interactive tables require an **interactive warehouse** for low-latency query serving. You'll use two project skills to create them.

### Step 2A: Create Interactive Warehouse

Invoke the skill:

```
$create-interactive-warehouse
```

When prompted, provide:

| Input | Value |
|---|---|
| Warehouse name | `FINSERV_HOL_IWH_<N>` (replace `<N>` with your user number) |
| Tables to associate | `ANALYTICS.PORTFOLIO_MIX_CURRENT_IT, ANALYTICS.PORTFOLIO_MIX_HISTORICAL_IT, ANALYTICS.PORTFOLIO_HOLDINGS_IT` |

### Step 2B: Create Interactive Tables

Invoke the `$create-interactive-table` skill **three times** — once for each table below.

**Table 1 — Portfolio Mix Current:**

```
$create-interactive-table ANALYTICS.PORTFOLIO_MIX_CURRENT_IT
```

| Input | Value |
|---|---|
| Interactive table name | `ANALYTICS.PORTFOLIO_MIX_CURRENT_IT` |
| Source table or query | `ANALYTICS.PORTFOLIO_MIX_CURRENT` |
| Interactive warehouse | `FINSERV_HOL_IWH_<N>` |
| Target lag | `1 minute` |

**Table 2 — Portfolio Mix Historical:**

```
$create-interactive-table ANALYTICS.PORTFOLIO_MIX_HISTORICAL_IT
```

| Input | Value |
|---|---|
| Interactive table name | `ANALYTICS.PORTFOLIO_MIX_HISTORICAL_IT` |
| Source table or query | `ANALYTICS.PORTFOLIO_MIX_HISTORICAL` |
| Interactive warehouse | `FINSERV_HOL_IWH_<N>` |
| Target lag | `1 minute` |

**Table 3 — Portfolio Holdings (with industry data):**

```
$create-interactive-table ANALYTICS.PORTFOLIO_HOLDINGS_IT
```

| Input | Value |
|---|---|
| Interactive table name | `ANALYTICS.PORTFOLIO_HOLDINGS_IT` |
| Source table or query | `SELECT h.*, m.INDUSTRY, m.SECTOR FROM ANALYTICS.PORTFOLIO_HOLDINGS h JOIN ANALYTICS.INDUSTRY_MAPPING m ON h.TICKER = m.TICKER` |
| Interactive warehouse | `FINSERV_HOL_IWH_<N>` |
| Target lag | `1 minute` |

**Verification:**

```sql
-- Check all interactive tables
/sql SHOW INTERACTIVE TABLES;
```


---

## Part 3: Create Semantic View

A semantic view tells Cortex Analyst how to interpret your data. You'll create a single semantic view that spans all three analytical tables, giving the agent a unified understanding of the portfolio.

**Prompt Cortex Code:**

> Create a semantic view called ANALYTICS.SV_PORTFOLIO on top of these three tables:
>
> **Table 1: RAW.TICKER_HISTORY** — Historical daily stock prices
> - Dimensions: TICKER, DATE (as time dimension)
> - Facts: OPEN, HIGH, LOW, CLOSE, VOLUME
> - Metrics: daily_return (percent change of CLOSE), avg_close (average CLOSE), total_volume (sum of VOLUME), price_range (HIGH - LOW)
>
> **Table 2: ANALYTICS.PORTFOLIO_MIX_HISTORICAL_IT** — Historical portfolio composition
> - Dimensions: INDUSTRY, DATE (as time dimension)
> - Facts: WEIGHT, MARKET_VALUE, TARGET_WEIGHT, DRIFT
> - Metrics: avg_drift (average DRIFT), max_drift (max absolute DRIFT), total_market_value (sum of MARKET_VALUE)
>
> **Table 3: ANALYTICS.PORTFOLIO_MIX_CURRENT_IT** — Current portfolio state
> - Dimensions: INDUSTRY
> - Facts: CURRENT_WEIGHT, TARGET_WEIGHT, DRIFT, MARKET_VALUE, NUM_TICKERS
> - Metrics: total_market_value (sum of MARKET_VALUE), avg_drift (average DRIFT), max_overweight (max DRIFT where DRIFT > 0), max_underweight (min DRIFT where DRIFT < 0)
>
> Description: "Portfolio analytics combining stock price history, historical allocation tracking, and current portfolio state with drift analysis"

**Verify:**

```sql
SHOW SEMANTIC VIEWS IN DATABASE FINSERV_HOL_DB_<N>;
```

---

## Part 4: Create Action Stored Procedures

These procedures let the agent take action on behalf of the portfolio manager.

### Step 4A: Adjust Target Weights

**Prompt Cortex Code:**

> Create a stored procedure ANALYTICS.SP_ADJUST_TARGET_WEIGHTS that:
> - Takes parameters: INDUSTRY (VARCHAR) and NEW_WEIGHT (FLOAT)
> - Updates the TARGET_WEIGHT for the given industry in ANALYTICS.TARGET_WEIGHTS
> - Returns a confirmation: "Target weight for {INDUSTRY} updated to {NEW_WEIGHT}. New drift: {DRIFT}"
> - Validates that NEW_WEIGHT is between 0 and 1
> - Warns if total target weights across all industries no longer sum to 1.0
> - Add ALTER INTERACTIVE TABLE PORTFOLIO_MIX_CURRENT_IT REFRESH to the end of the procedure

### Step 4B: Buy/Sell Shares

**Prompt Cortex Code:**

> Create a stored procedure ANALYTICS.SP_BUY_SELL_SHARES that:
> - Takes parameters: TICKER (VARCHAR), QUANTITY (NUMBER), ACTION (VARCHAR — 'BUY' or 'SELL')
> - For BUY: increases SHARES_HELD in PORTFOLIO_HOLDINGS by QUANTITY, updates AVG_COST using weighted average with current price from TICKER_HISTORY
> - For SELL: decreases SHARES_HELD by QUANTITY (error if insufficient shares)
> - Recalculates PORTFOLIO_MIX_CURRENT after the trade
> - Returns: "{ACTION} {QUANTITY} shares of {TICKER} at ${PRICE}. New position: {SHARES_HELD} shares"
> - Add ALTER INTERACTIVE TABLE PORTFOLIO_HOLDINGS_IT REFRESH to the end of the procedure

---

## Part 5: Create the Snowflake Intelligence Agent

Now bring everything together into a conversational agent.

**Prompt Cortex Code:**

> Create a Snowflake Intelligence Cortex Agent called PORTFOLIO_ADVISOR in the ANALYTICS schema with:
>
> **System prompt:**
> "You are a Portfolio Advisor assistant for a financial services firm. You help portfolio managers analyze their portfolio composition, track performance, identify drift from target allocations, and execute rebalancing actions. Always explain your reasoning and provide specific numbers. When suggesting rebalancing actions, show the current state before and expected state after the change."
>
> **Tools:**
> 1. Semantic View: ANALYTICS.SV_PORTFOLIO — for stock price, allocation, and drift queries (tool type: `cortex_analyst_text_to_sql`)
> 2. Stored Procedure: ANALYTICS.SP_ADJUST_TARGET_WEIGHTS — to change target allocations (tool type: `generic` with `input_schema`)
> 3. Stored Procedure: ANALYTICS.SP_BUY_SELL_SHARES — to simulate trades (tool type: `generic` with `input_schema`)
>
> **Important:** The agent spec should be JSON format inside the `FROM SPECIFICATION $$ ... $$` block. Use these tool configurations:
> - Semantic views use tool type `cortex_analyst_text_to_sql` with `tool_resources` pointing to the semantic view
> - Stored procedures use tool type `generic` (NOT `custom_tool` — that type is invalid) with an `input_schema` defining the procedure parameters, and `tool_resources` specifying `"type": "procedure"`, `"identifier"`, and `"execution_environment"` with a warehouse
>
> Example tool_resources for a stored procedure:
> ```json
> "MyTool": {
>   "type": "procedure",
>   "identifier": "DB.SCHEMA.MY_PROCEDURE",
>   "execution_environment": {
>     "type": "warehouse",
>     "warehouse": "MY_WAREHOUSE"
>   }
> }
> ```

---

## Part 6: Test the Agent

Open Snowflake Intelligence in Snowsight and select your PORTFOLIO_ADVISOR agent. 

Alternatively you can go directly to Snowflake Intelligence at: https://ai.snowflake.com

Try these conversations:

### Test 1: Portfolio Overview
> "Show me my current portfolio allocation by industry. How does it compare to targets?"

### Test 2: Historical Analysis
> "How has my technology sector weight changed over the past 6 months?"

### Test 3: Stock Performance
> "What were the best and worst performing stocks in my portfolio this year?"

### Test 4: Rebalancing Action
> "I want to reduce my technology exposure to 35% and increase asset management to 20%. Make these changes."

### Test 5: Trade Execution
> "Buy 200 shares of BLK to increase my asset management position."

### Test 6: Multi-Step Analysis
> "Analyze my portfolio drift, identify the most out-of-balance sectors, and recommend specific trades to bring everything within 2% of target weights."

---

## Checkpoint

By the end of this exercise, you should have:

- [x] 6 analytics tables / views with sample data
- [x] 1 interactive warehouse (FINSERV_HOL_IWH_&lt;N&gt;)
- [x] 3 interactive tables for low-latency queries
- [x] 1 semantic view for Cortex Analyst (SV_PORTFOLIO)
- [x] 2 action stored procedures
- [x] 1 Snowflake Intelligence agent (PORTFOLIO_ADVISOR)
- [x] Tested the agent with at least 3 different query types

---

## Troubleshooting

| Issue | Fix |
|---|---|
| Semantic view not found by agent | Verify it's created in the same schema; check `SHOW SEMANTIC VIEWS` |
| Agent can't execute stored procedure | Verify role has USAGE on the procedure; check `SHOW GRANTS ON PROCEDURE` |
| Interactive table shows STALE | Wait for initial refresh; check `SHOW INTERACTIVE TABLES` for status |
| Agent gives wrong numbers | Check semantic view definitions — verify facts/dimensions match actual columns |
| "Object does not exist" errors | Verify you're using the correct database: `SELECT CURRENT_DATABASE()` |
