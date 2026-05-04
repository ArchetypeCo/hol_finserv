# Exercise 2: Skills Efficiency — Ad-Hoc vs. Skills

## Overview

In this exercise, you'll repeat the data sourcing task from Exercise 1, but this time using **pre-built Cortex Code Skills**. You'll compare the experience — prompt length, iterations needed, and output consistency — to understand when and why skills matter.

> **Time estimate:** ~10 minutes

---

## Part 1: Use the Historical Data Skill

Instead of writing a detailed prompt from scratch, invoke the project skill:

```
$source-historical-data new procedure called `RAW.SP_LOAD_TICKER_HISTORY_V2`
```

### What Happens

1. Cortex Code loads the skill instructions automatically
2. It **asks you** for the required inputs (procedure name, tickers, start year)
3. It generates the stored procedure following the skill's predefined rules
4. It executes the DDL and tests the procedure

### Provide These Inputs When Asked

| Input | Value |
|---|---|
| Procedure name | `RAW.SP_LOAD_TICKER_HISTORY_V2` |
| Ticker list | `AAPL, MSFT, GOOGL, AMZN, JPM, BAC, GS, MS, BLK, V` |
| Start year | `2024` |

> **Note:** Use a V2 suffix so it doesn't conflict with your Exercise 1 procedure.

---

## Part 2: Use the Recent Data Skill

Now invoke the incremental loader skill:

```
$source-recent-data new procedure called `RAW.SP_LOAD_RECENT_TICKER_DATA_V2`
```

### Provide These Inputs When Asked

| Input | Value |
|---|---|
| Procedure name | `RAW.SP_LOAD_RECENT_TICKER_DATA_V2` |
| Ticker list | `AAPL, MSFT, GOOGL, AMZN, JPM, BAC, GS, MS, BLK, V` |
| Target source table | `RAW.TICKER_HISTORY` |

---

## Part 3: Compare the Experiences

Fill in this comparison based on your Exercise 1 and Exercise 2 experiences:

| Metric | Exercise 1 (Ad-Hoc) | Exercise 2 (Skill) |
|---|---|---|
| Number of prompts to get working code | ___ | ___ |
| Did you need to correct generated code? | ___ | ___ |
| Were edge cases handled (single ticker, empty table)? | ___ | ___ |
| Was EXTERNAL_ACCESS_INTEGRATIONS included? | ___ | ___ |
| Did it include error handling? | ___ | ___ |
| Total conversation turns | ___ | ___ |

### Key Observations

**Ad-hoc prompting:**
- You had to specify every detail: EAI name, packages, column types, error handling
- If you forgot something (like the EAI), you needed a follow-up prompt
- The AI had no prior context about your project's conventions

**Skill-based prompting:**
- The skill embedded all project conventions (EAI name, table schema, packages)
- Edge cases were pre-defined in the skill
- You only needed to provide the variable inputs (name, tickers, year)
- Output was consistent regardless of who ran the skill

### Token Usage Insight

In a real team setting:
- **5 developers × 10 ad-hoc sessions** = each person re-describes the same context
- **5 developers × 10 skill invocations** = context is loaded once from SKILL.md, inputs are minimal

Skills reduce redundant context, which means:
- Fewer tokens per session
- Faster time-to-result
- More consistent output across the team

---

## Part 4: When NOT to Use Skills

Skills are not always the answer. Consider:

| Situation | Best Approach |
|---|---|
| One-off data exploration | Ad-hoc prompt |
| Debugging a specific error | Ad-hoc prompt |
| Repeatable team workflow | Skill |
| Standardized artifact generation | Skill |
| Learning / experimenting with a new API | Ad-hoc prompt |
| Onboarding a new team member | Skills + guide |

The rule of thumb: **if you'll do it more than twice, or if more than one person needs to do it, write a skill.**

---

## Checkpoint

By the end of this exercise, you should understand:

- [x] How to invoke project-level skills with `$skill-name`
- [x] The difference in effort between ad-hoc prompting and skill-based workflows
- [x] When skills provide the most value (repeated tasks, team consistency)
- [x] The token efficiency implications for team-scale usage
