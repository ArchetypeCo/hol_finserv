# Exercise 0: Install & Connect Cortex Code

## Overview

In this exercise, you'll install the **Cortex Code CLI**, connect it to the HOL Snowflake account, clone the project repository (which contains pre-built skills), and verify everything is working.

> **Time estimate:** ~10 minutes

---

## Part 1: Install Cortex Code CLI

Cortex Code CLI is available for macOS, Linux, and Windows.

### macOS / Linux (including WSL)

```bash
curl -LsS https://ai.snowflake.com/static/cc-scripts/install.sh | sh
```

The `cortex` executable is installed to `~/.local/bin`. The installer adds this to your `PATH` automatically.

### Windows (native PowerShell)

```powershell
irm https://ai.snowflake.com/static/cc-scripts/install.ps1 | iex
```

The `cortex` executable is installed to `%LOCALAPPDATA%\cortex` and added to your `PATH`.

### Verify Installation

Open a **new terminal** (so PATH changes take effect) and run:

```bash
cortex --version
```

You should see a version string like `cortex 1.x.x`.

---

## Part 2: Connect to Snowflake

Launch Cortex Code:

```bash
cortex
```

The setup wizard will prompt you to configure a Snowflake connection. 

1. Choose `Enter connection details manually`
2. Type in the account URL provided by the instructor.
3. Login Name: `FINSERV_HOL_USER_<N>` (replace `<N>` with your assigned number)
4. Choose `Personal Access Token (PAT)`
5. Role: `FINSERV_HOL_RL`
6. Warehouse: `FINSERV_HOL_WH`
7. Leave defaults for remainder of options
8. After choosing the connection, answer `y` to using the same connection for sql

> **Tip:** If you already have Snowflake connections configured (e.g., from the Snowflake CLI), you can select an existing connection from the list instead.

Once connected, you should see the Cortex Code prompt ready for input.

---

## Part 3: Clone the Project Repository

The HOL project repository contains **pre-built Cortex Code skills** that you'll use in later exercises. Clone it and navigate into the directory:

```bash
git clone https://github.com/ArchetypeCo/hol_finserv
cd hol_finserv
```

> **Note:** Replace `<REPO_URL>` with the URL provided by your instructor.

Restart Cortex Code from inside the project directory so it picks up the local skills:

```bash
cortex
```

Cortex Code automatically discovers skills in the `.cortex/skills/` directory of the current project.

---

## Part 4: Verify Your Environment

Run these commands inside Cortex Code to confirm everything is set up correctly.

### Check Connection

```sql
/sql SELECT CURRENT_USER();       -- Should show FINSERV_HOL_USER_<N>
/sql SELECT CURRENT_ROLE();       -- Should show FINSERV_HOL_RL
/sql SELECT CURRENT_WAREHOUSE();  -- Should show FINSERV_HOL_WH
```

### Create Your Database

Each attendee creates their own database. Replace `<N>` with your user number:

```sql
/sql CREATE DATABASE IF NOT EXISTS FINSERV_HOL_DB_<N>;
/sql CREATE SCHEMA IF NOT EXISTS FINSERV_HOL_DB_<N>.RAW;
/sql CREATE SCHEMA IF NOT EXISTS FINSERV_HOL_DB_<N>.ANALYTICS;
/sql USE DATABASE FINSERV_HOL_DB_<N>;
```

### Verify Skills

Type `$` in the Cortex Code prompt. You should see the project skills:

- `$source-historical-data`
- `$source-recent-data`
- `$create-interactive-warehouse`
- `$create-interactive-table`

If you don't see them, make sure you launched `cortex` from the `finserv_hol` directory.

---

## Checkpoint

By the end of this exercise, you should have:

- [x] Cortex Code CLI installed and accessible via `cortex` command
- [x] Connected to the HOL Snowflake account with your assigned user
- [x] Project repository cloned locally
- [x] Database `FINSERV_HOL_DB_<N>` created with `RAW` and `ANALYTICS` schemas
- [x] Project skills visible in the Cortex Code prompt

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `cortex: command not found` | Open a new terminal so PATH changes take effect, or add `~/.local/bin` to your PATH manually |
| Connection wizard fails | Verify your account URL, username, and password with your instructor |
| `FINSERV_HOL_RL` role not found | Ask your instructor to confirm the setup script has been run |
| Skills not showing with `$` | Ensure you're running `cortex` from inside the `finserv_hol` directory |
| `CREATE DATABASE` permission denied | Verify you're using role `FINSERV_HOL_RL`: run `USE ROLE FINSERV_HOL_RL;` |
