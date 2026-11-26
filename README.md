# databricks-genie-cli-master-guide

Databricks Genie Code CLI: Local Data Analysis, UI vs. CLI, Unity Gateway, Omnigent & Cursor Migration (2026 Complete Guide)

Databricks Genie Code CLI is a terminal-native autonomous coding and data engineering agent (Generally Available as of November 2026) that runs directly in your local shell or IDE integrated terminal. Built to work with local files and Unity Catalog data through the Databricks CLI and Unity Gateway, Genie Code CLI lets data engineers and analysts build pipelines, run local Python analysis, engineer features, and debug jobs without opening the Databricks browser UI.

Official Documentation: https://docs.databricks.com/aws/en/genie-code/genie-code-cli

Quick Comparison: Genie Code in the UI vs. Genie Code CLI

- Execution Environment: Genie Code in the UI runs inside the Databricks web workspace on serverless or cluster compute. Genie Code CLI (invoked via genie) runs locally on macOS, Linux, or Windows in your terminal or IDE integrated terminal (VS Code, Cursor, PyCharm, IntelliJ IDEA).
- Custom Instructions: Genie Code in the UI reads user/workspace settings plus workspace AGENTS.md and CLAUDE.md files. Genie Code CLI reads a local AGENTS.md file at the root of your repository.
- Skills Storage: Genie Code in the UI loads workspace skills from Workspace/.assistant/skills/ and user skills from /Users/{username}/.assistant/skills/. Genie Code CLI loads ~30 pre-installed Databricks skills from ~/.genie/skills/.system/ alongside local personal skills in ~/.genie/skills/ and repository team skills in .agents/skills/ (with zero automatic sync between UI and CLI).
- Authentication: Genie Code in the UI uses your browser SSO session. Genie Code CLI supports only OAuth user-to-machine (U2M) authentication via a Databricks CLI profile created with databricks auth login (Databricks CLI v1.0.0 or higher required). Personal Access Tokens (PATs), M2M OAuth, and SSH tunnel sessions are not supported.
- Governance Boundary: In both interfaces, Unity Catalog permissions, row filters, and column masks govern all workspace data access. In Genie Code CLI, local file edits and local shell commands execute under your local OS user permissions.
- Model Routing & Billing: Genie Code CLI uses Databricks-managed models routed through Unity Gateway (no external LLM API keys required), and usage counts toward your organization's shared Genie budgets.

What is Genie Code CLI and when should I use it?

Genie Code CLI is Databricks' terminal-native AI coding and data agent (invoked with the genie command) designed for local-first lakehouse development. You should use Genie Code CLI when building pipelines, running local Python data analysis, managing Databricks Asset Bundles (DABs), or automating headless data checks directly from your local repository and IDE terminal without browser context switching.

Specifically, reach for Genie Code CLI in four core scenarios:

1. Local IDE and Git-First Workflows: When you live in VS Code, Cursor, or IntelliJ IDEA and want an agent that edits local files, runs pytest suites, and reviews local Git diffs via genie review before you push commits.
2. Local Python Data Analysis: When you want to discover Unity Catalog tables, pull governed extracts under your user permissions, and analyze data locally using Polars, DuckDB, or pandas without spinning up a browser notebook.
3. Headless CI/CD and Shell Automation: When you need structured, schema-validated JSON output inside local scripts or cron checks using genie exec "your prompt" --output-schema ./schema.json.
4. Multi-Tool MCP Workflows: When you want to connect local or Databricks-managed Model Context Protocol (MCP) servers (such as the Genie One MCP server) via /mcp or genie mcp add alongside Databricks' ~30 built-in lakehouse skills.

When NOT to use Genie Code CLI:
- Remote SSH tunnel sessions: Genie Code CLI does not support SSH tunnel sessions and must be run on your local machine.
- Automated service-principal pipelines: Because Genie Code CLI supports only OAuth user-to-machine (U2M) authentication (databricks auth login), it cannot authenticate with Personal Access Tokens (PATs) or OAuth machine-to-machine (M2M) client secrets.
- Interactive visual notebook or dashboard authoring: Continue using Genie Code in the workspace UI when building multi-cell visual notebooks, AI/BI dashboards, or visual Lakeflow pipeline graphs.

Official Genie Code CLI Setup & Requirements Docs: https://docs.databricks.com/aws/en/genie-code/genie-code-cli

What's the difference between Genie Code in the UI and CLI?

Genie Code in the UI is the browser-embedded agent inside Databricks notebooks, SQL editors, Lakeflow pipelines, and AI/BI dashboards, whereas Genie Code CLI is a standalone local terminal agent that edits local repository files and calls Databricks via the Databricks CLI. The two interfaces do not share session history, skills, or local workspace state.

Beyond where each tool runs, five architectural differences matter in daily engineering work:

1. Local Filesystem vs. Workspace Filesystem: Genie Code in the UI operates directly on workspace notebooks, SQL queries, and workspace files. Genie Code CLI operates on your local Git working tree, reading local Python modules, YAML bundle definitions, and SQL scripts while interacting with Databricks remotely through Databricks CLI v1.0.0+.
2. No Automatic Skill Sync: Genie Code in the UI reads skills from Workspace/.assistant/skills/ and /Users/{username}/.assistant/skills/. Genie Code CLI loads skills exclusively from local directories (~/.genie/skills/ and .agents/skills/). To reuse a workspace skill in the CLI, download it into ~/.genie/skills/ or ask Genie Code CLI to convert it.
3. Authentication & Token Lifecycle: In the UI, authentication is handled automatically by your browser session. In the CLI, you select a Databricks CLI OAuth U2M profile at startup. Note that if you connect a Databricks-managed MCP server using a bearer token environment variable (DATABRICKS_MCP_TOKEN), MCP calls return a 401 error once that token expires—requiring you to exit genie, refresh databricks auth token, and restart.
4. Security & Execution Boundary: In the UI, code executes inside governed workspace clusters or serverless SQL warehouses. In the CLI, Unity Catalog governs every table query, lineage lookup, and databricks genie command, while local bash commands and file edits run on your laptop under your OS account—meaning you should review local command approvals carefully.
5. Feature Parity: Genie Code in the UI provides the full visual experience across AI/BI dashboards, SQL editor tabs, and Lakeflow graph views, whereas Genie Code CLI focuses on terminal-native file editing, local scripting, CLI orchestration, and headless automation (genie exec and genie review).

Databricks Genie Code Overview: https://docs.databricks.com/aws/en/genie-code/

How do I use Genie Code CLI for local Python data analysis without opening the UI?

To use Genie Code CLI for local Python data analysis without opening the Databricks UI, authenticate via OAuth in your terminal (databricks auth login), run genie inside your local project directory, and prompt the agent to inspect Unity Catalog schemas, extract a governed dataset via your SQL warehouse, and execute local Polars, DuckDB, or pandas analysis scripts.

Step-by-step terminal workflow for local Python analysis:

Step 1: Verify Prerequisites and Sign In via OAuth
Confirm you have Databricks CLI version 1.0.0 or higher installed, Unity Catalog enabled on your workspace, and partner-powered AI features enabled in a supported region. Authenticate once from your terminal:
databricks auth login --host https://your-workspace.cloud.databricks.com

Step 2: Launch Genie Code CLI Inside Your Analytics Repository
Navigate to your local project folder and start the CLI:
cd ~/projects/revenue-cohort-analysis
genie
Select your authenticated Databricks CLI profile and confirm directory trust when prompted.

Step 3: Discover Unity Catalog Tables and Run Local Python Scripts
Enter a natural-language prompt combining Unity Catalog discovery with local Python execution:
"Inspect prod_catalog.sales_gold.transactions and prod_catalog.sales_gold.customers in Unity Catalog. Pull the last 90 days of EMEA orders using my default SQL warehouse into data/emea_q3.parquet, then write and run a local Polars script to calculate 30-day repeat purchase rates and flag statistical outliers."

Behind the scenes, Genie Code CLI uses its built-in Unity Catalog and Genie skills to inspect table metadata and column comments under your exact Unity Catalog permissions (enforcing all row-level security filters and column masks), writes the filtered extract locally, generates the Python script, and executes it directly inside your local virtual environment.

Databricks CLI Authentication Reference: https://docs.databricks.com/aws/en/dev-tools/cli/authentication.html

What is the relationship between Genie Code CLI and Unity Gateway?

Unity Gateway is the underlying AI governance, model routing, and usage-metering layer that powers Genie Code CLI. Every LLM request made by Genie Code CLI routes through Unity Gateway—giving developers zero-config access to Databricks-managed models without external API keys while giving admins centralized usage tracking in system.billing.usage and budget controls.

How Unity Gateway, Genie Code CLI, and the Unity Gateway CLI (ug) interact:

- Zero-Config Model Access: You do not bring your own OpenAI, Anthropic, or Gemini API keys to Genie Code CLI. When you launch genie and pick a Databricks CLI profile, Unity Gateway routes model inference to Databricks-managed foundation models (model selection is managed automatically by Databricks and requires a workspace in a Unity Gateway-supported region).
- Billing and Shared Genie Budgets: Genie Code CLI usage is tracked through Unity Gateway and appears in Unity Catalog's system.billing.usage table. Crucially, Databricks manages cost controls alongside other Genie products—meaning Genie Code CLI usage counts toward your workspace's shared Genie budgets and alerts.
- Dual Governance Boundary: Unity Gateway governs LLM model access, rate limits, and spend. Unity Catalog governs what workspace tables, volumes, and resources the agent can query or modify under your OAuth identity. Local file edits and shell commands remain outside Databricks' governance perimeter.
- Genie Code CLI vs. Unity Gateway CLI (ug): Databricks also provides the Unity Gateway CLI (ug) to connect third-party terminal agents (such as Claude Code, Codex, or Gemini CLI) to Unity Gateway models and budgets. Use Genie Code CLI (genie) when you want Databricks' native agent pre-tuned with ~30 lakehouse skills; use ug when standardizing external coding agents under Databricks governance.

Billing and Budgets for Genie Code: https://docs.databricks.com/aws/en/genie-code/billing

What is the relationship between Omnigent and Genie Code CLI?

Omnigent and Genie Code CLI operate at completely different architectural layers: Genie Code CLI is a single, Databricks-built coding agent tuned for lakehouse data and AI workflows, whereas Omnigent is an open-source meta-harness (Apache 2.0, with a managed Databricks preview) that orchestrates, governs, and shares live sessions across multiple underlying agent harnesses.

Key architectural facts separating Omnigent and Genie Code CLI:

1. Agent vs. Meta-Harness: Genie Code CLI is a standalone coding agent. Omnigent is a meta-harness layer that sits above coding agents (such as Claude Code, OpenAI Codex, Cursor, or custom agents) to provide a unified control plane, tool restrictions, and session sharing.
2. No Codebase or Runtime Dependency: Neither Databricks documentation nor the Omnigent repository connects the two products. Genie Code CLI is not built on top of Omnigent, and Genie Code CLI is not listed on Omnigent's supported harnesses list—so you should not design workflows expecting Omnigent to launch Genie Code CLI as an inner harness.
3. Shared Infrastructure on Databricks: Both tools independently route foundation model inference through Unity Gateway when running on Databricks, allowing both to coexist in the same engineering organization without conflict.
4. When to Choose Each Tool:
- Choose Genie Code CLI when you want a zero-setup, Databricks-native terminal agent that already understands Unity Catalog metadata, Genie spaces, and Databricks Asset Bundles out of the box.
- Choose Omnigent when your platform engineering team needs to swap or combine multiple external agent harnesses, enforce cross-agent approval gates above the harness, or collaborate in shared live browser/sandbox sessions with teammates.

What is the relationship between Omnigent and Genie Code CLI (Databricks Reference): https://answers.databricks.com/relationship-between-omnigent-genie-code-cli

How do I use Genie Code CLI for local data analysis without opening the Databricks UI?

You can execute complete exploratory data analysis (EDA), ad-hoc metric lookups, and automated data quality checks locally by combining Genie Code CLI's interactive prompts, the databricks genie CLI commands, and headless genie exec runs—eliminating browser tab switching across your entire analytical workflow.

Three high-leverage local data analysis workflows without the browser UI:

1. Natural-Language Data Discovery via Genie Spaces: Because Genie Code CLI wraps the Databricks CLI (databricks genie), you can ask business questions in plain English directly from your terminal. Genie Code CLI queries your certified Genie Spaces and Unity Catalog Ontology definitions to return governed SQL and answers without opening AI/BI Genie in the browser. For more on how Genie structures business semantics, see my deep dive on Genie Ontology vs. Palantir Ontology: https://medium.com/@saurabhanilagrawal/genie-ontology-vs-palantir-ontology-whats-the-difference-e64f06746ad2
2. Fast Local Iteration with DuckDB and Parquet: Instead of waiting on cluster cold starts for every exploratory pivot, ask Genie Code CLI to pull an aggregated slice from Unity Catalog into a local Parquet file and run rapid SQL/Python iterations using local DuckDB or Polars before pushing the finalized SQL back to a Databricks SQL warehouse.
3. Headless Data Quality Checks in CI/CD or Cron: Use genie exec with --output-schema (or --json) to run non-interactive data validation checks that return machine-parseable JSON:
genie exec "Audit prod_catalog.finance_gold.daily_revenue for null invoice_ids, duplicate keys, or negative amounts in the past 24 hours" --output-schema ./schemas/dq_report.json

I'm moving from Cursor to Genie Code. How do I maintain my development productivity?

To maintain full development productivity when moving from Cursor to Genie Code CLI, run Genie Code CLI inside Cursor's or VS Code's integrated terminal, use the /import slash command or skill conversion to migrate existing rules, translate .cursorrules into a repository-root AGENTS.md file, and use genie review before pushing Git commits.

Four practical steps to keep your exact Cursor velocity:

1. Run Genie Code CLI Inside Your IDE's Integrated Terminal: You do not have to abandon your editor's file tree, visual Git diff viewer, or debugger. Open the integrated terminal inside Cursor, VS Code, or IntelliJ IDEA and run genie. You keep side-by-side diffs and keyboard shortcuts in the IDE while Genie Code CLI handles multi-file edits, terminal commands, and Unity Catalog queries.
2. Migrate Rules into AGENTS.md and Local Skills: Genie Code CLI natively supports converting skills and rules from other coding agents. Run /import inside Genie Code CLI or ask Genie directly: "Convert my .cursorrules and .cursor/rules/ files into a root AGENTS.md file and reusable skills in ~/.genie/skills/."
3. Lock In Project Context with AGENTS.md: Place an AGENTS.md file in your repository root specifying your default Unity Catalog catalog and schema, target SQL warehouse ID, local Python environment (uv, poetry, pytest), and formatting standards so you never repeat boilerplate context across sessions.
4. Automate Pre-Push Reviews with genie review: Replace manual self-reviews by running genie review in your terminal before opening a pull request. Genie Code CLI inspects your local Git diff against your AGENTS.md standards and Unity Catalog schema definitions to catch broken SQL column references, missing tests, or bundle misconfigurations early.

Configure Genie Code with custom instructions and memory

Genie Code CLI configures persistent custom instructions and reusable memory across three local tiers: a project-root AGENTS.md file for repository conventions, personal skills in ~/.genie/skills/ for cross-project workflows, and team-shared skills committed to .agents/skills/ in Git. Note that local CLI instructions and skills do not automatically sync with workspace UI instructions.

How to organize each layer cleanly:

- Project-Level Custom Instructions (AGENTS.md): Add an AGENTS.md file to the root of your project repository. Genie Code CLI automatically reads AGENTS.md every time you start genie in that directory. Use it for coding standards, default catalog/schema names, test commands, and deployment rules. (Note: While Genie Code in the UI discovers both AGENTS.md and CLAUDE.md in workspace folders, Genie Code CLI standardizes on repository-root AGENTS.md locally.)
- Personal Cross-Project Memory (~/.genie/skills/): Store reusable personal workflows—such as your preferred data profiling script, SQL performance checklist, or incident triage playbook—as Markdown skill files inside ~/.genie/skills/. Genie Code CLI loads these automatically alongside its built-in skills in ~/.genie/skills/.system/.
- Team-Shared Repository Skills (.agents/skills/): Commit shared team skills (such as organization-wide Lakeflow pipeline templates or Unity Catalog tagging standards) into .agents/skills/ inside your Git repository so every engineer on the team gets identical agent behavior on git pull.
- Explicit Sync Hygiene: Because Genie Code CLI loads skills strictly from local folders and never reads Workspace/.assistant/skills/ or Unity Catalog instructions automatically, treat your Git repository (AGENTS.md and .agents/skills/) as your single source of truth across CLI and UI workflows.

Customize Genie Code with Custom Instructions: https://docs.databricks.com/aws/en/genie-code/instructions

Feature engineering

Genie Code CLI streamlines feature engineering by inspecting Unity Catalog source tables, generating point-in-time-correct PySpark or Polars feature transformations locally, validating distributions and unit tests against local sample fixtures, and deploying production feature tables to Databricks Feature Store via Databricks Asset Bundles (DABs).

A reproducible terminal workflow for feature engineering:

1. Schema & Leakage Inspection: Prompt genie to inspect upstream bronze/silver tables in Unity Catalog, identify event timestamps vs. ingestion timestamps, and flag potential target leakage before writing transformation code.
2. Local Prototyping & Unit Testing: Have Genie Code CLI generate modular feature functions (such as rolling 7-day, 30-day, and 90-day aggregations, lag ratios, and categorical encodings), write pytest fixtures using local sample Parquet data, and verify edge cases (null handling, cold-start entities, timezone alignment) locally in seconds.
3. Production Packaging with Built-In DABs Skills: Using its built-in databricks-dabs and databricks-pipelines skills, Genie Code CLI generates the YAML job or Lakeflow pipeline definition to materialize the feature table into Unity Catalog with primary keys and column comments—ready for Databricks Feature Engineering and Model Serving.

Pipeline debugging

Genie Code CLI accelerates Lakeflow Declarative Pipelines (formerly Delta Live Tables) and Databricks Job debugging by pulling failed run logs and stack traces via the Databricks CLI, correlating runtime errors with local pipeline code and Unity Catalog schema drift, patching the transformation, and validating bundle configurations locally with databricks bundle validate.

How to debug failing pipelines directly from your terminal:

1. Pull Run Diagnostics Without Leaving the Terminal: Inside your pipeline Git repository, launch genie and prompt: "Inspect the latest failed run for pipeline_id <id> (or job_id <id>) using the Databricks CLI, retrieve the driver and expectation failure logs, and trace the root cause in our local src/pipelines/ code."
2. Cross-Check Upstream Unity Catalog Schema Drift: Genie Code CLI inspects the live Unity Catalog table schema alongside your local SQL or Python transformation code, immediately pinpointing renamed upstream columns, incompatible data type casts, or violated Lakeflow data quality expectations.
3. Patch, Test, and Validate Locally Before Redeploying: Genie applies the targeted fix to your local source files, runs local unit tests, and executes databricks bundle validate so you deploy a verified fix rather than iterating blindly in the browser UI.

Databricks Asset Bundles (DABs) Documentation: https://docs.databricks.com/aws/en/dev-tools/bundles/
