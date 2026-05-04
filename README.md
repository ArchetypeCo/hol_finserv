# Financial Services Hands-on Lab — Portfolio Rebalancing with Cortex Code

## Overview

This hands-on lab teaches you how to use **Cortex Code** and **Snowflake Intelligence** to build a portfolio rebalancing solution for financial services. You'll source live market data, create Cortex Code skills for repeatable workflows, and build a Snowflake Intelligence agent that portfolio managers can use to analyze and rebalance portfolios through natural language.

**Duration:** ~2 hours
**Prerequisites:** Cortex Code CLI installed, active Snowflake connection
**Use Case:** Portfolio management — data sourcing, analysis, and AI-powered rebalancing

---

## Lab Agenda

| Section | Focus Area | Duration | What You'll Do |
|---------|------------|----------|----------------|
| Intro to Cortex Code | CLI vs Snowsight, skill development | 30 min | Guided walkthrough of Cortex Code capabilities |
| [Exercise 0](exercises/exercise-0-setup.md) | Install & Connect | 10 min | Install Cortex Code CLI, connect to Snowflake, clone repo |
| [Exercise 1](exercises/exercise-1-data-sourcing.md) | Data Sourcing | 20 min | Source market data with yfinance (ad-hoc and via skills) |
| [Exercise 2](exercises/exercise-2-efficiency.md) | Skills Efficiency | 10 min | Compare ad-hoc vs skill-based workflows |
| [Exercise 3](exercises/exercise-3-portfolio-agent.md) | Portfolio Rebalancing Agent | 30 min | Build semantic views, stored procedures, and SI agent |
| Takeaways & Q&A | Wrap-up | 15 min | Review work, next steps, Q&A |

---

## Getting Started

### Step 1: Verify Your Environment

Your lab administrator has pre-provisioned your account. Confirm you have:

| Item | Your Value |
|------|------------|
| **Username** | `FINSERV_HOL_USER_<N>` (your assigned number) |
| **Password** | `SnowflakeHOL2026!` |
| **Role** | `FINSERV_HOL_RL` |
| **Warehouse** | `FINSERV_HOL_WH` |
| **Your number (N)** | _______ (fill in your assigned number) |

### Step 2: Launch Cortex Code

Navigate to your lab materials folder and launch Cortex Code:

```bash
cd ~/finserv_hol
cortex
```

Verify your Snowflake connection:
```
List my available Snowflake connections
```

Set your active connection if needed, then verify:
```
Show my current role and warehouse
```

You should see `FINSERV_HOL_RL` and `FINSERV_HOL_WH`.

### Step 3: Create Your Database

Each attendee works in their own isolated database. Replace `<N>` with your assigned number:

```
Create a database called FINSERV_HOL_DB_<N> with two schemas: RAW and ANALYTICS
```

### Step 4: Verify Skills

```
list skills
```

You should see `source-historical-data` and `source-recent-data` in the project-local skills.

---

## Lab Data Model

By the end of the lab, your database will contain:

```
FINSERV_HOL_DB_<N>
├── RAW
│   └── TICKER_HISTORY          ← OHLCV data from yfinance
└── ANALYTICS
    ├── PORTFOLIO_HOLDINGS      ← Current shares held per ticker
    ├── INDUSTRY_MAPPING        ← Ticker → industry classification
    ├── PORTFOLIO_MIX_HISTORICAL← Historical % allocation by industry
    ├── PORTFOLIO_MIX_CURRENT   ← Target vs actual weights by industry
    ├── SV_TICKER_VALUES        ← Semantic view on ticker data
    ├── SV_PORTFOLIO_MIX_HIST   ← Semantic view on historical mix
    ├── SV_PORTFOLIO_MIX_CURRENT← Semantic view on current mix
    ├── ADJUST_TARGET_WEIGHTS() ← Stored procedure to change targets
    └── BUY_SELL_SHARES()       ← Stored procedure to simulate trades
```

---

## Key Concepts

### Cortex Code
AI-powered CLI for developing on Snowflake. Generates SQL, Snowpark code, semantic views, and more through natural language conversation.

### Cortex Code Skills
Reusable workflow instructions packaged as `SKILL.md` files. Skills encode domain-specific knowledge so complex tasks become repeatable one-liners.

### Semantic Views
A metadata layer describing your data model to Cortex Analyst — tables, relationships, metrics, and business definitions. Enables natural language to SQL.

### Snowflake Intelligence
A conversational AI interface built on Cortex Agents. Business users ask questions in plain English and get answers from your data.

### External Access Integration
Allows Snowpark stored procedures to make HTTPS calls to external APIs (like Yahoo Finance). Pre-configured by your lab admin.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Role does not exist" | Run `USE ROLE FINSERV_HOL_RL;` — if it fails, contact your lab admin |
| "Warehouse does not exist" | Run `USE WAREHOUSE FINSERV_HOL_WH;` — if it fails, contact your lab admin |
| "Database already exists" | Another attendee may have your number — check with admin |
| yfinance timeout | Yahoo Finance APIs can be slow — wait 30s and retry |
| "External access integration not found" | Use the exact name: `FINSERV_HOL_YFINANCE_EAI` |
| "Insufficient privileges" | Verify you're using role `FINSERV_HOL_RL` |
| Cortex Code connection error | Run `cortex connections list` and verify your connection is active |
