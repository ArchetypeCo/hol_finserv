# Takeaways & Next Steps

## What You Built Today

In this lab, you used Cortex Code to build a complete financial services application stack:

```
Yahoo Finance API
    │
    ▼
Snowpark Python Stored Procedures (with External Access Integration)
    │
    ▼
RAW.TICKER_HISTORY (daily OHLCV data)
    │
    ▼
Analytics Tables (Holdings, Industry Mapping, Portfolio Mix)
    │
    ▼
Interactive Tables (low-latency copies)
    │
    ▼
Semantic Views (Cortex Analyst metadata layer)
    │
    ▼
Cortex Agent + Stored Procedures (analysis + actions)
    │
    ▼
Snowflake Intelligence (conversational interface for portfolio managers)
```

---

## Key Concepts Covered

### 1. External Data Ingestion
- **External Access Integrations** allow Snowpark procedures to call external APIs (Yahoo Finance)
- **Network Rules** control exactly which endpoints are reachable
- Data stays in Snowflake — no external compute needed

### 2. Cortex Code Skills
- Skills encode **reusable AI workflows** as SKILL.md files
- Project skills live in `.cortex/skills/<name>/SKILL.md`
- Skills reduce token usage and increase consistency across teams
- Skills are version-controlled alongside your code

### 3. Semantic Views
- Define your **data model in business terms** — dimensions, facts, metrics
- Cortex Analyst reads semantic views to generate accurate SQL from natural language
- Separate the "what the data means" from "how the data is stored"

### 4. Interactive Tables
- Provide **sub-second query latency** for agent-facing workloads
- Backed by automatic refresh from source tables
- No indexing or tuning required — Snowflake manages the optimization

### 5. Snowflake Intelligence Agents
- Combine **Cortex Analyst** (structured queries), **Cortex Search** (document retrieval), and **Stored Procedures** (actions) into a single conversational interface
- Agents route questions to the right tool automatically
- Business users get self-service analytics without writing SQL

---

## The Skills Efficiency Lesson

| Approach | Pros | Cons |
|---|---|---|
| **Ad-hoc prompting** | Flexible, good for exploration | Inconsistent, verbose, requires domain knowledge every time |
| **Cortex Code Skills** | Consistent, reusable, lower tokens per task | Upfront investment to write the skill |

**For teams:** Skills pay for themselves after the second use. One person writes the skill; the entire team benefits.

---

## Architecture Patterns to Remember

### Pattern: External API → Snowflake → AI Agent

```
External API ──→ Snowpark Procedure ──→ Raw Table ──→ Analytics ──→ Semantic View ──→ Agent
                 (with EAI)                            (transform)   (business model)   (tools)
```

This pattern works for any external data source — market data, CRM, ERP, third-party risk scores.

### Pattern: Query + Action Agent

```
User Question ──→ Agent routes to Cortex Analyst ──→ SQL ──→ Results
User Request  ──→ Agent routes to Stored Procedure ──→ Action ──→ Confirmation
```

Agents that can both **answer questions** and **take actions** are more useful than query-only agents.

---

## Next Steps for Your Organization

### Quick Wins (immediate value)
- Identify 2-3 repetitive data workflows → convert to Cortex Code Skills
- Build semantic views on your most-queried tables → enable natural-language access
- Create a read-only Intelligence agent for a business team → self-service analytics

### Medium-Term
- Add Cortex Search over internal documents (compliance policies, research reports)
- Build action procedures for common operations (trade entry, risk limit updates)
- Create a skill library for your team's common patterns

### Strategic
- Fine-tune models on your domain terminology (Cortex Fine-Tuning)
- Build multi-agent workflows for complex processes
- Integrate Snowflake Intelligence into existing portals and dashboards

---

## Resources

| Resource | What It Covers |
|---|---|
| [Snowflake Documentation — Cortex](https://docs.snowflake.com/en/guides-overview-ai-features) | Full AI platform reference |
| [Snowflake Documentation — Intelligence](https://docs.snowflake.com/en/user-guide/snowflake-intelligence) | Agent creation and management |
| [Snowflake Documentation — Cortex Analyst](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-analyst) | Semantic views and NL-to-SQL |
| [Cortex Code Documentation](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code) | CLI and Snowsight usage |
| [yfinance Documentation](https://github.com/ranaroussi/yfinance) | Python library for market data |

---

## Thank You

Thank you for participating in this hands-on lab. The combination of Cortex Code (developer productivity), Semantic Views (data modeling), and Snowflake Intelligence (end-user access) represents a complete AI-powered data application stack — built entirely on Snowflake.

Your feedback helps us improve future labs. Please share your experience with the lab facilitators.
