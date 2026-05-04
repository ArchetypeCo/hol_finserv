# Cortex Code Skills — Development Guide

## What Are Skills?

Skills are **reusable prompt templates** that encode domain knowledge, workflows, and best practices into a format that Cortex Code can load on demand. Instead of typing the same complex instructions every session, you write them once as a **SKILL.md** file and invoke them by name.

Think of skills as **runbooks for AI** — they capture the expertise of your team so that anyone (or any AI session) can execute a workflow consistently.

---

## Why Skills Matter

| Without Skills | With Skills |
|---|---|
| Re-type the same detailed prompt every session | Invoke `$skill-name` and the context is loaded automatically |
| Each person prompts differently, getting inconsistent results | Everyone gets the same high-quality starting point |
| New team members don't know what to ask | Skills encode institutional knowledge |
| Token usage is high from long ad-hoc prompts | Skills are loaded only when needed, reducing context waste |
| Hard to share workflows across a team | Skills live in version control alongside your code |

---

## Skill File Structure

A skill is defined by a `SKILL.md` file placed in a specific directory. The file uses a simple structure:

```
.cortex/
  skills/
    my-skill-name/
      SKILL.md        <-- The skill definition
```

### SKILL.md Anatomy

```markdown
---
name: my-skill-name
description: A brief description of what this skill does (shown in skill listings)
---

# Skill Title

Instructions for the AI go here. Write them as if you're briefing a knowledgeable
colleague — be specific about what you want done, what decisions to make, and what
the output should look like.

## Section 1: Context
Provide background the AI needs to do this task well.

## Section 2: Steps
Walk through the workflow step by step.

## Section 3: Output Format
Describe what the result should look like.
```

### Key Rules

1. **Frontmatter is required** — The `---` block with `name` and `description` fields
2. **Name must match the directory name** — `skills/my-skill/SKILL.md` → `name: my-skill`
3. **Write for an AI audience** — Be explicit about decisions, constraints, and edge cases
4. **Include examples** — Show the AI what good output looks like

---

## Skill Locations

Skills can live in three places, searched in this order:

| Location | Path | Scope | Use Case |
|---|---|---|---|
| **Project** | `.cortex/skills/<name>/SKILL.md` | This repo only | Project-specific workflows (e.g., your data sourcing pattern) |
| **Global** | `~/.cortex/skills/<name>/SKILL.md` | All projects for this user | Personal workflows you use everywhere |
| **Bundled** | Shipped with Cortex Code | All users | Built-in skills (semantic-view, cortex-agent, etc.) |

Project skills **override** global skills of the same name. This lets you customize behavior per-project.

---

## Using Skills

### Invoke a Skill

Type the skill name prefixed with `$` in your Cortex Code prompt:

```
$source-historical-data
```

Cortex Code will load the SKILL.md content into the conversation context and follow its instructions.

### Discover Available Skills

```
/skills
```

Lists all available skills (bundled + global + project) with their descriptions.

---

## Writing Effective Skills

### DO

- **Be specific about inputs and outputs.** Tell the AI exactly what parameters to ask for and what to produce.
- **Include guardrails.** Specify constraints (e.g., "always use `EXTERNAL_ACCESS_INTEGRATIONS`", "never use ACCOUNTADMIN").
- **Show examples.** Include sample SQL, sample output, or sample file structures.
- **Use sections.** Break the skill into logical parts — context, steps, output format.
- **Reference real object names.** Use your actual schema names, table patterns, and conventions.

### DON'T

- **Don't be vague.** "Write a stored procedure" is too broad. "Write a Snowpark Python stored procedure that uses yfinance to pull OHLCV data for a list of tickers" is actionable.
- **Don't include secrets.** Never put passwords, tokens, or API keys in SKILL.md files.
- **Don't make skills too large.** A skill that tries to do everything will confuse the AI. Split into focused skills.
- **Don't duplicate built-in skills.** Check `/skills` first — Cortex Code already has skills for semantic views, agents, Streamlit, and more.

---

## Skill Design Patterns

### Pattern 1: The Generator

The skill produces a complete artifact (SQL, code, config) based on user inputs.

```markdown
---
name: generate-sproc
description: Generate a Snowpark Python stored procedure from a template
---

# Generate Stored Procedure

Ask the user for:
1. Procedure name
2. What it should do (brief description)
3. Target schema

Then generate a complete Snowpark Python stored procedure that:
- Uses the Snowpark session object
- Includes proper error handling with try/except
- Returns a status message as VARCHAR
- Follows the naming convention: SP_<NAME>
```

### Pattern 2: The Workflow

The skill walks through a multi-step process, producing artifacts at each step.

```markdown
---
name: setup-data-pipeline
description: End-to-end data pipeline setup — tables, procedures, tasks
---

# Data Pipeline Setup

## Step 1: Create Target Tables
Ask the user for the data model. Create tables in the RAW schema.

## Step 2: Create Ingestion Procedure
Generate a stored procedure that loads data into the RAW tables.

## Step 3: Create Transformation
Generate SQL or a procedure that transforms RAW data into ANALYTICS tables.

## Step 4: Schedule with Tasks
Create a Snowflake TASK that runs the pipeline on a schedule.
```

### Pattern 3: The Questionnaire

The skill collects information through structured questions before producing output.

```markdown
---
name: assess-portfolio
description: Gather portfolio requirements and generate a data model
---

# Portfolio Assessment

Before generating anything, ask the user these questions:

1. What asset classes are in scope? (equities, fixed income, alternatives, etc.)
2. How many portfolios need to be tracked?
3. What is the rebalancing frequency? (daily, weekly, monthly)
4. Are there compliance constraints? (max sector exposure, ESG filters, etc.)
5. What benchmark are portfolios measured against?

Once all questions are answered, generate the data model DDL.
```

---

## Example: A Complete Skill

Here is a complete, production-quality skill for this lab:

```markdown
---
name: source-historical-data
description: Generate a Snowpark Python stored procedure to pull historical market data via yfinance
---

# Source Historical Market Data

## What This Skill Does
Generates a Snowpark Python stored procedure that uses the `yfinance` library
to pull historical OHLCV (Open, High, Low, Close, Volume) data for a set of
stock tickers and writes it to a Snowflake table.

## Collect Inputs
Ask the user for:
1. **Procedure name** — e.g., SP_LOAD_HISTORICAL_PRICES
2. **Ticker list** — e.g., AAPL, MSFT, GOOGL, JPM, BAC
3. **Start year** — e.g., 2020

## Generation Rules
- Language: Python (Snowpark)
- The procedure MUST include `EXTERNAL_ACCESS_INTEGRATIONS = (FINSERV_HOL_YFINANCE_EAI)`
  and `PACKAGES = ('snowflake-snowpark-python', 'yfinance', 'pandas')`
- Use `yf.download(tickers, start='{year}-01-01')` to pull data
- Write results to `RAW.TICKER_HISTORY` with columns:
  TICKER, DATE, OPEN, HIGH, LOW, CLOSE, VOLUME
- Include error handling for API failures
- Return a summary string: "{N} rows loaded for {M} tickers"
```

---

## Skills vs Ad-Hoc Prompting: When to Use Which

| Scenario | Approach |
|---|---|
| One-off exploration or question | Ad-hoc prompt |
| Task you'll repeat more than twice | Create a skill |
| Onboarding new team members | Skills encode your team's patterns |
| Complex multi-step workflow | Skill with numbered steps |
| Generating standardized artifacts | Skill with strict output format |
| Quick debugging or investigation | Ad-hoc prompt |

---

## Next Steps

In this lab, you'll:
1. **Use ad-hoc prompting** to explore yfinance and create a stored procedure manually (Exercise 1)
2. **Use skills** to do the same task with a pre-built skill, and compare token usage (Exercise 2)
3. **Use built-in skills** to create semantic views and a Snowflake Intelligence agent (Exercise 3)

The contrast between approaches will demonstrate when skills add value and how they improve team efficiency.
