# Skill Inventory — full frontmatter

Verbatim YAML frontmatter for all 99 mirrored skills, grouped by plugin. (Claude Desktop ships 103; the proprietary `docx`, `pdf`, `pptx`, and `xlsx` built-ins are omitted from this public mirror — see the note in the `anthropic-skills` section.) The full `SKILL.md` bodies and bundled scripts now live alongside each skill under `plugins/<category>/skills/<name>/` and `anthropic-skills/skills/<name>/`. See [LOCATIONS.md](LOCATIONS.md) for source paths.

## plugin: `cowork-plugin-management` (v0.2.2)

> Create, customize, and manage plugins tailored to your organization's tools and workflows. Configure MCP servers, adjust plugin behavior, and adapt templates to match how your team works.

### cowork-plugin-management / cowork-plugin-customizer
```yaml
name: cowork-plugin-customizer
description: >
  Customize a Claude Code plugin for a specific organization's tools and workflows.
  Use when: customize plugin, set up plugin, configure plugin, tailor plugin, adjust plugin settings,
  customize plugin connectors, customize plugin skill, tweak plugin, modify plugin configuration.
compatibility: Requires Cowork desktop app environment with access to mounted plugin directories (mnt/.local-plugins, mnt/.plugins).
```

### cowork-plugin-management / create-cowork-plugin
```yaml
name: create-cowork-plugin
description: >
  Guide users through creating a new plugin from scratch in a cowork session.
  Use when users want to create a plugin, build a plugin, make a new plugin, develop a plugin, scaffold a plugin, start a plugin from scratch, or design a plugin.
  This skill requires Cowork mode with access to the outputs directory for delivering the final .plugin file.
compatibility: Requires Cowork desktop app environment with access to the outputs directory for delivering .plugin files.
```

## plugin: `data` (v1.1.0)

> Write SQL, explore datasets, and generate insights faster. Build visualizations and dashboards, and turn raw data into clear stories for stakeholders.

### data / analyze
```yaml
name: analyze
description: Answer data questions -- from quick lookups to full analyses. Use when looking up a single metric, investigating what's driving a trend or drop, comparing segments over time, or preparing a formal data report for stakeholders.
argument-hint: "<question>"
```

### data / build-dashboard
```yaml
name: build-dashboard
description: Build an interactive HTML dashboard with charts, filters, and tables. Use when creating an executive overview with KPI cards, turning query results into a shareable self-contained report, building a team monitoring snapshot, or needing multiple charts with filters in one browser-openable file.
argument-hint: "<description> [data source]"
```

### data / create-viz
```yaml
name: create-viz
description: Create publication-quality visualizations with Python. Use when turning query results or a DataFrame into a chart, selecting the right chart type for a trend or comparison, generating a plot for a report or presentation, or needing an interactive chart with hover and zoom.
argument-hint: "<data source> [chart type]"
```

### data / data-context-extractor
```yaml
name: data-context-extractor
description: >
  Generate or improve a company-specific data analysis skill by extracting tribal knowledge from analysts.

  BOOTSTRAP MODE - Triggers: "Create a data context skill", "Set up data analysis for our warehouse",
  "Help me create a skill for our database", "Generate a data skill for [company]"
  → Discovers schemas, asks key questions, generates initial skill with reference files

  ITERATION MODE - Triggers: "Add context about [domain]", "The skill needs more info about [topic]",
  "Update the data skill with [metrics/tables/terminology]", "Improve the [domain] reference"
  → Loads existing skill, asks targeted questions, appends/updates reference files

  Use when data analysts want Claude to understand their company's specific data warehouse,
  terminology, metrics definitions, and common query patterns.
```

### data / data-visualization
```yaml
name: data-visualization
description: Create effective data visualizations with Python (matplotlib, seaborn, plotly). Use when building charts, choosing the right chart type for a dataset, creating publication-quality figures, or applying design principles like accessibility and color theory.
user-invocable: false
```

### data / explore-data
```yaml
name: explore-data
description: Profile and explore a dataset to understand its shape, quality, and patterns. Use when encountering a new table or file, checking null rates and column distributions, spotting data quality issues like duplicates or suspicious values, or deciding which dimensions and metrics to analyze.
argument-hint: "<table or file>"
```

### data / sql-queries
```yaml
name: sql-queries
description: Write correct, performant SQL across all major data warehouse dialects (Snowflake, BigQuery, Databricks, PostgreSQL, etc.). Use when writing queries, optimizing slow SQL, translating between dialects, or building complex analytical queries with CTEs, window functions, or aggregations.
user-invocable: false
```

### data / statistical-analysis
```yaml
name: statistical-analysis
description: Apply statistical methods including descriptive stats, trend analysis, outlier detection, and hypothesis testing. Use when analyzing distributions, testing for significance, detecting anomalies, computing correlations, or interpreting statistical results.
user-invocable: false
```

### data / validate-data
```yaml
name: validate-data
description: QA an analysis before sharing -- methodology, accuracy, and bias checks. Use when reviewing an analysis before a stakeholder presentation, spot-checking calculations and aggregation logic, verifying a SQL query's results look right, or assessing whether conclusions are actually supported by the data.
argument-hint: "<analysis to review>"
```

### data / write-query
```yaml
name: write-query
description: Write optimized SQL for your dialect with best practices. Use when translating a natural-language data need into SQL, building a multi-CTE query with joins and aggregations, optimizing a query against a large partitioned table, or getting dialect-specific syntax for Snowflake, BigQuery, Postgres, etc.
argument-hint: "<description of what data you need>"
```

## plugin: `design` (v1.2.0)

> Accelerate design workflows — critique, design system management, UX writing, accessibility audits, research synthesis, and dev handoff. From exploration to pixel-perfect specs.

### design / accessibility-review
```yaml
name: accessibility-review
description: Run a WCAG 2.1 AA accessibility audit on a design or page. Trigger with "audit accessibility", "check a11y", "is this accessible?", or when reviewing a design for color contrast, keyboard navigation, touch target size, or screen reader behavior before handoff.
argument-hint: "<Figma URL, URL, or description>"
```

### design / design-critique
```yaml
name: design-critique
description: Get structured design feedback on usability, hierarchy, and consistency. Trigger with "review this design", "critique this mockup", "what do you think of this screen?", or when sharing a Figma link or screenshot for feedback at any stage from exploration to final polish.
argument-hint: "<Figma URL, screenshot, or description>"
```

### design / design-handoff
```yaml
name: design-handoff
description: Generate developer handoff specs from a design. Use when a design is ready for engineering and needs a spec sheet covering layout, design tokens, component props, interaction states, responsive breakpoints, edge cases, and animation details.
argument-hint: "<Figma URL or design description>"
```

### design / design-system
```yaml
name: design-system
description: Audit, document, or extend your design system. Use when checking for naming inconsistencies or hardcoded values across components, writing documentation for a component's variants, states, and accessibility notes, or designing a new pattern that fits the existing system.
argument-hint: "[audit | document | extend] <component or system>"
```

### design / research-synthesis
```yaml
name: research-synthesis
description: Synthesize user research into themes, insights, and recommendations. Use when you have interview transcripts, survey results, usability test notes, support tickets, or NPS responses that need to be distilled into patterns, user segments, and prioritized next steps.
argument-hint: "<research data, transcripts, or survey results>"
```

### design / user-research
```yaml
name: user-research
description: Plan, conduct, and synthesize user research. Trigger with "user research plan", "interview guide", "usability test", "survey design", "research questions", or when the user needs help with any aspect of understanding their users through research.
```

### design / ux-copy
```yaml
name: ux-copy
description: Write or review UX copy — microcopy, error messages, empty states, CTAs. Trigger with "write copy for", "what should this button say?", "review this error message", or when naming a CTA, wording a confirmation dialog, filling an empty state, or writing onboarding text.
argument-hint: "<context or copy to review>"
```

## plugin: `engineering` (v1.2.0)

> Streamline engineering workflows — standups, code review, architecture decisions, incident response, and technical documentation. Works with your existing tools or standalone.

### engineering / architecture
```yaml
name: architecture
description: Create or evaluate an architecture decision record (ADR). Use when choosing between technologies (e.g., Kafka vs SQS), documenting a design decision with trade-offs and consequences, reviewing a system design proposal, or designing a new component from requirements and constraints.
argument-hint: "<decision or system to design>"
```

### engineering / code-review
```yaml
name: code-review
description: Review code changes for security, performance, and correctness. Trigger with a PR URL or diff, "review this before I merge", "is this code safe?", or when checking a change for N+1 queries, injection risks, missing edge cases, or error handling gaps.
argument-hint: "<PR URL, diff, or file path>"
```

### engineering / debug
```yaml
name: debug
description: Structured debugging session — reproduce, isolate, diagnose, and fix. Trigger with an error message or stack trace, "this works in staging but not prod", "something broke after the deploy", or when behavior diverges from expected and the cause isn't obvious.
argument-hint: "<error message or problem description>"
```

### engineering / deploy-checklist
```yaml
name: deploy-checklist
description: Pre-deployment verification checklist. Use when about to ship a release, deploying a change with database migrations or feature flags, verifying CI status and approvals before going to production, or documenting rollback triggers ahead of time.
argument-hint: "[service or release name]"
```

### engineering / documentation
```yaml
name: documentation
description: Write and maintain technical documentation. Trigger with "write docs for", "document this", "create a README", "write a runbook", "onboarding guide", or when the user needs help with any form of technical writing — API docs, architecture docs, or operational runbooks.
```

### engineering / incident-response
```yaml
name: incident-response
description: Run an incident response workflow — triage, communicate, and write postmortem. Trigger with "we have an incident", "production is down", an alert that needs severity assessment, a status update mid-incident, or when writing a blameless postmortem after resolution.
argument-hint: "<incident description or alert>"
```

### engineering / standup
```yaml
name: standup
description: Generate a standup update from recent activity. Use when preparing for daily standup, summarizing yesterday's commits and PRs and ticket moves, formatting work into yesterday/today/blockers, or structuring a few rough notes into a shareable update.
argument-hint: "[yesterday | today | blockers]"
```

### engineering / system-design
```yaml
name: system-design
description: Design systems, services, and architectures. Trigger with "design a system for", "how should we architect", "system design for", "what's the right architecture for", or when the user needs help with API design, data modeling, or service boundaries.
```

### engineering / tech-debt
```yaml
name: tech-debt
description: Identify, categorize, and prioritize technical debt. Trigger with "tech debt", "technical debt audit", "what should we refactor", "code health", or when the user asks about code quality, refactoring priorities, or maintenance backlog.
```

### engineering / testing-strategy
```yaml
name: testing-strategy
description: Design test strategies and test plans. Trigger with "how should we test", "test strategy for", "write tests for", "test plan", "what tests do we need", or when the user needs help with testing approaches, coverage, or test architecture.
```

## plugin: `finance` (v1.3.0)

> Streamline finance and accounting workflows, from journal entries and reconciliation to financial statements and variance analysis. Speed up audit prep, month-end close, and keeping your books clean.

### finance / audit-support
```yaml
name: audit-support
description: Support SOX 404 compliance with control testing methodology, sample selection, and documentation standards. Use when generating testing workpapers, selecting audit samples, classifying control deficiencies, or preparing for internal or external audits.
user-invocable: false
```

### finance / close-management
```yaml
name: close-management
description: Manage the month-end close process with task sequencing, dependencies, and status tracking. Use when planning the close calendar, tracking close progress, identifying blockers, or sequencing close activities by day.
user-invocable: false
```

### finance / financial-statements
```yaml
name: financial-statements
description: Generate financial statements (income statement, balance sheet, cash flow) with period-over-period comparison and variance analysis. Use when preparing a monthly or quarterly P&L, closing the books and need to flag material variances, comparing actuals to budget, building a financial summary for leadership review, or looking up GAAP presentation requirements and period-end adjustments.
argument-hint: "<frequency> <period>"
```

### finance / journal-entry-prep
```yaml
name: journal-entry-prep
description: Prepare journal entries with proper debits, credits, and supporting documentation for month-end close. Use when booking accruals, prepaid amortization, fixed asset depreciation, payroll entries, revenue recognition, or any manual journal entry.
user-invocable: false
```

### finance / journal-entry
```yaml
name: journal-entry
description: Prepare journal entries with proper debits, credits, and supporting detail. Use when booking month-end accruals (AP, payroll, prepaid), recording depreciation or amortization, posting revenue recognition or deferred revenue adjustments, or documenting an entry for audit review.
argument-hint: "<entry type> [period]"
```

### finance / reconciliation
```yaml
name: reconciliation
description: Reconcile accounts by comparing GL balances to subledgers, bank statements, or third-party data. Use when performing bank reconciliations, GL-to-subledger recs, intercompany reconciliations, or identifying and categorizing reconciling items.
argument-hint: "<account> [period]"
```

### finance / sox-testing
```yaml
name: sox-testing
description: Generate SOX sample selections, testing workpapers, and control assessments. Use when planning quarterly or annual SOX 404 testing, pulling a sample for a control (revenue, P2P, ITGC, close), building a testing workpaper template, or evaluating and classifying a control deficiency.
argument-hint: "<control area> [period]"
```

### finance / variance-analysis
```yaml
name: variance-analysis
description: Decompose financial variances into drivers with narrative explanations and waterfall analysis. Use when analyzing budget vs. actual, period-over-period changes, revenue or expense variances, or preparing variance commentary for leadership.
argument-hint: "<line item> <period> vs <comparison>"
```

## plugin: `operations` (v1.3.0)

> Optimize business operations — vendor management, process documentation, change management, capacity planning, and compliance tracking. Keep your organization running efficiently.

### operations / capacity-plan
```yaml
name: capacity-plan
description: Plan resource capacity — workload analysis and utilization forecasting. Use when heading into quarterly planning, the team feels overallocated and you need the numbers, deciding whether to hire or deprioritize, or stress-testing whether upcoming projects fit the people you have.
argument-hint: "<team or project scope>"
```

### operations / change-request
```yaml
name: change-request
description: Create a change management request with impact analysis and rollback plan. Use when proposing a system or process change that needs approval, preparing a change record for CAB review, documenting risk and rollback steps before a deployment, or planning stakeholder communications for a rollout.
argument-hint: "<change description>"
```

### operations / compliance-tracking
```yaml
name: compliance-tracking
description: Track compliance requirements and audit readiness. Trigger with "compliance", "audit prep", "SOC 2", "ISO 27001", "GDPR", "regulatory requirement", or when the user needs help tracking, preparing for, or documenting compliance activities.
```

### operations / process-doc
```yaml
name: process-doc
description: Document a business process — flowcharts, RACI, and SOPs. Use when formalizing a process that lives in someone's head, building a RACI to clarify who owns what, writing an SOP for a handoff or audit, or capturing the exceptions and edge cases of how work actually gets done.
argument-hint: "<process name or description>"
```

### operations / process-optimization
```yaml
name: process-optimization
description: Analyze and improve business processes. Trigger with "this process is slow", "how can we improve", "streamline this workflow", "too many steps", "bottleneck", or when the user describes an inefficient process they want to fix.
```

### operations / risk-assessment
```yaml
name: risk-assessment
description: Identify, assess, and mitigate operational risks. Trigger with "what are the risks", "risk assessment", "risk register", "what could go wrong", or when the user is evaluating risks associated with a project, vendor, process, or decision.
```

### operations / runbook
```yaml
name: runbook
description: Create or update an operational runbook for a recurring task or procedure. Use when documenting a task that on-call or ops needs to run repeatably, turning tribal knowledge into exact step-by-step commands, adding troubleshooting and rollback steps to an existing procedure, or writing escalation paths for when things go wrong.
argument-hint: "<process or task name>"
```

### operations / status-report
```yaml
name: status-report
description: Generate a status report with KPIs, risks, and action items. Use when writing a weekly or monthly update for leadership, summarizing project health with green/yellow/red status, surfacing risks and decisions that need stakeholder attention, or turning a pile of project tracker activity into a readable narrative.
argument-hint: "[weekly | monthly | quarterly] [project or team]"
```

### operations / vendor-review
```yaml
name: vendor-review
description: Evaluate a vendor — cost analysis, risk assessment, and recommendation. Use when reviewing a new vendor proposal, deciding whether to renew or replace a contract, comparing two vendors side-by-side, or building a TCO breakdown and negotiation points before procurement sign-off.
argument-hint: "<vendor name or proposal>"
```

## plugin: `product-management` (v1.2.0)

> Write feature specs, plan roadmaps, and synthesize user research faster. Keep stakeholders updated and stay ahead of the competitive landscape.

### product-management / competitive-brief
```yaml
name: competitive-brief
description: Create a competitive analysis brief for one or more competitors or a feature area. Use when informing product strategy or feature prioritization, building sales battle cards, prepping board or investor materials, or deciding where to differentiate vs. achieve parity.
argument-hint: "<competitor or feature area>"
```

### product-management / metrics-review
```yaml
name: metrics-review
description: Review and analyze product metrics with trend analysis and actionable insights. Use when running a weekly, monthly, or quarterly metrics review, investigating a sudden spike or drop, comparing performance against targets, or turning raw numbers into a scorecard with recommended actions.
argument-hint: "<time period or metric focus>"
```

### product-management / product-brainstorming
```yaml
name: product-brainstorming
description: Brainstorm product ideas, explore problem spaces, and challenge assumptions as a thinking partner. Use when exploring a new opportunity, generating solutions to a product problem, stress-testing an idea, or when a PM needs to think out loud with a sharp sparring partner before converging on a direction.
```

### product-management / roadmap-update
```yaml
name: roadmap-update
description: Update, create, or reprioritize your product roadmap. Use when adding a new initiative and deciding what moves to make room, shifting priorities after new information comes in, moving timelines due to a dependency slip, or building a Now/Next/Later view from scratch.
argument-hint: "<update description>"
```

### product-management / sprint-planning
```yaml
name: sprint-planning
description: Plan a sprint — scope work, estimate capacity, set goals, and draft a sprint plan. Use when kicking off a new sprint, sizing a backlog against team availability (accounting for PTO and meetings), deciding what's P0 vs. stretch, or handling carryover from the last sprint.
argument-hint: "[sprint name or date range]"
```

### product-management / stakeholder-update
```yaml
name: stakeholder-update
description: Generate a stakeholder update tailored to audience and cadence. Use when writing a weekly or monthly status for leadership, announcing a launch, escalating a risk or blocker, or translating the same progress into exec-brief, engineering-detail, or customer-facing versions.
argument-hint: "<update type and audience>"
```

### product-management / synthesize-research
```yaml
name: synthesize-research
description: Synthesize user research from interviews, surveys, and feedback into structured insights. Use when you have a pile of interview notes, survey responses, or support tickets to make sense of, need to extract themes and rank findings by frequency and impact, or want to turn raw feedback into roadmap recommendations.
argument-hint: "<research topic or question>"
```

### product-management / write-spec
```yaml
name: write-spec
description: Write a feature spec or PRD from a problem statement or feature idea. Use when turning a vague idea or user request into a structured document, scoping a feature with goals and non-goals, defining success metrics and acceptance criteria, or breaking a big ask into a phased spec.
argument-hint: "<feature or problem statement>"
```

## plugin: `productivity` (v1.3.0)

> Manage tasks, plan your day, and build up memory of important context about your work. Syncs with your calendar, email, and chat to keep everything organized and on track.

### productivity / memory-management
```yaml
name: memory-management
description: Two-tier memory system that makes Claude a true workplace collaborator. Decodes shorthand, acronyms, nicknames, and internal language so Claude understands requests like a colleague would. CLAUDE.md for working memory, memory/ directory for the full knowledge base.
user-invocable: false
```

### productivity / start
```yaml
name: start
description: Initialize the productivity system and open the dashboard. Use when setting up the plugin for the first time, bootstrapping working memory from your existing task list, or decoding the shorthand (nicknames, acronyms, project codenames) you use in your todos.
```

### productivity / task-management
```yaml
name: task-management
description: Simple task management using a shared TASKS.md file. Reference this when the user asks about their tasks, wants to add/complete tasks, or needs help tracking commitments.
user-invocable: false
```

### productivity / update
```yaml
name: update
description: Sync tasks and refresh memory from your current activity. Use when pulling new assignments from your project tracker into TASKS.md, triaging stale or overdue tasks, filling memory gaps for unknown people or projects, or running a comprehensive scan to catch todos buried in chat and email.
argument-hint: "[--comprehensive]"
```

## plugin: `small-business` (v0.3.0)

> Pre-built small business workflows (including payroll planning, month-end close, weekly briefs, and growth campaigns) using your QuickBooks, PayPal, HubSpot, Docusign, Gsuite, O365, Canva, and other connected tools. You approve every step that touches money or customers.

### small-business / business-pulse
```yaml
name: business-pulse
description: >
  Produces a one-page cross-functional business snapshot for SMB owners —
  cash position (QuickBooks), sales trend (PayPal/Square), pipeline movement
  (HubSpot), this week's commitments (Calendar), urgent watch-list items
  (Gmail/Slack), and the single most important thing needing attention today.
  Proactively tries every available connector and gracefully scopes to
  whatever is connected — one connector gives a partial pulse; the full stack
  gives the full picture. Trigger when the user asks how the business is
  doing, wants a snapshot, a weekly summary, a Monday brief, or says
  anything like "what am I missing" or "catch me up on the business."
```

### small-business / call-list
```yaml
name: call-list
description: Ranks the top-5 leads most worth calling today, supplies talking points from email history, blocks time on the calendar, and drafts follow-up messages. Accepts optional count and date arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / canva-creator
```yaml
name: canva-creator
description: >
  Takes an approved content brief and executes a campaign end-to-end: builds
  the posting calendar, generates Canva designs for social posts, drafts
  caption and email copy, and stages social sends in HubSpot. Canva is used
  for social posts only (Instagram, Facebook, X, LinkedIn) — email content
  is drafted as plain text and surfaced inline for the owner to send from
  their own tool. Every step requires explicit owner approval. Use when the
  user says "make the content," "generate the posts," "create the assets,"
  "turn this into a campaign," or hands off an approved brief for execution.
```

### small-business / cash-flow-snapshot
```yaml
name: cash-flow-snapshot
description: >
  Reads AR/AP, historical cash timing, and known fixed costs from QuickBooks,
  PayPal, Stripe, or Square — or a CSV upload — and produces a 30/60/90-day
  cash flow forecast with percentage-variance confidence bands and named risk
  flags. Delivers a chat summary and a downloadable XLSX. Use when the user
  asks "forecast my cash flow," "will I make payroll," mentions "runway," or
  says "cash crunch." Falls back to CSV upload when no connector is live.
compatibility: "Requires one or more of: QuickBooks MCP, PayPal MCP, Stripe MCP, Square MCP, file upload (CSV fallback). Output uses xlsx skill."
```

### small-business / close-month
```yaml
name: close-month
description: Closes the month — reconciles QB vs payment processors, flags gaps, writes P&L narrative, exports close packet. Accepts optional month and save-to arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / content-strategy
```yaml
name: content-strategy
description: >
  Analyzes sales data from PayPal and QuickBooks to find top performers and
  slow movers, layers in seasonality, and produces a prioritized 30-day
  content brief: what to push, what offers to run, what to hold. Strategic
  output only — no calendars or assets. Use when the user asks what to post,
  wants a content plan, asks what's selling, or what to promote this month.
```

### small-business / contract-review
```yaml
name: contract-review
description: >
  Lightweight NDA, MSA, and vendor contract review for SMBs without legal on
  staff. Reads contracts from local files, Gmail attachments, or DocuSign
  envelopes; flags non-standard terms; explains risks in plain English; and
  outputs a marked-up redline as a separate DOCX. Use when the user says
  "review this contract," "what am I signing," "red flags," "flag any concerns,"
  "check the payment terms," or uploads/forwards a contract or legal agreement.
```

### small-business / crm-cleanup
```yaml
name: crm-cleanup
description: Scans HubSpot for stale deals, duplicate contacts, and missing fields, then fixes what the owner approves. Accepts optional scope argument for deals, contacts, or all.
allowed-tools: Read, WebFetch, Bash
```

### small-business / crm-maintenance
```yaml
name: crm-maintenance
description: >
  Keeps HubSpot current without the owner opening it: creates and updates
  contacts and deals from email and calendar context, logs notes and calls,
  and flags stale records. The "stop doing data entry" skill. Use when the
  user asks to update the CRM, log a call, clean up HubSpot, or add context
  to a deal.
```

### small-business / customer-pulse
```yaml
name: customer-pulse
version: 0.2.0
description: >
  Aggregates PayPal disputes, HubSpot feedback and tickets, and email
  sentiment (plus pasted or exported Google/Yelp reviews) into a themes
  report with verbatim evidence and a "do these three things this week"
  list. Use when the user asks how customers are feeling, for review
  analysis, what people are saying, or about disputes.
```

### small-business / customer-pulse-check
```yaml
name: customer-pulse-check
description: Synthesizes themes from PayPal disputes, HubSpot tickets, and review exports into a top-3 fixable issues list with drafted response templates. Accepts optional since-date argument.
allowed-tools: Read, WebFetch, Bash
```

### small-business / friday-brief
```yaml
name: friday-brief
description: Delivers the Friday end-of-week pulse — revenue vs prior week, top sellers, wins and watches. Accepts optional lookback window of 7 or 14 days.
allowed-tools: Read, WebFetch, Bash
```

### small-business / handle-complaint
```yaml
name: handle-complaint
description: Handles an incoming customer complaint end-to-end — pulls context, drafts a response, and suggests an operational fix. Accepts optional email or ticket ID argument.
allowed-tools: Read, WebFetch, Bash
```

### small-business / invoice-chase
```yaml
name: invoice-chase
version: 0.2.0
description: >
  Drafts overdue-invoice reminder emails from QuickBooks and PayPal data,
  matched to each customer's payment history and tone (gentle for good customers,
  firm for repeat late payers). Sends via PayPal with owner approval;
  non-PayPal invoices queue as mail drafts. Use when the user asks
  "who owes me money," mentions overdue invoices, or wants to follow up
  on unpaid invoices.
```

### small-business / job-post-builder
```yaml
name: job-post-builder
description: >
  Builds end-to-end hiring packets — job post, structured interview guide with
  scoring rubric, and offer letter template — from a hiring brief. Triggers on:
  "help me hire", "we're hiring for", "write a job post", "job description",
  "JD", "open role", "create a job ad", "interview questions", "scoring rubric",
  "draft an offer letter", "send an offer", "make a hiring packet", or any
  request to recruit for a position. When in doubt, trigger — covers the full
  hiring workflow from job post through DocuSign envelope creation via browser.
  Does NOT screen or rank applicants.
```

### small-business / lead-triage
```yaml
name: lead-triage
version: 0.1.1
description: >
  Scores inbound HubSpot leads by engagement signals, company fit, and urgency
  markers to produce a "call these 5 today" list with talking points, drafts
  the follow-ups, and blocks Calendar time. Use when the user asks to
  prioritize leads, who to call first, or about their pipeline.
```

### small-business / margin-analyzer
```yaml
name: margin-analyzer
description: >
  Analyzes unit economics by product or service using PayPal merchant
  insights and QuickBooks cost data, benchmarks against inflation and cost
  changes, and shows pricing-scenario data (e.g. "a 5% increase historically
  correlates with ~3% volume drop"). Surfaces analysis only — does not
  recommend a price. Use when the user asks about raising prices, pricing,
  margin analysis, what to charge, whether costs are eating into profit, or
  how a price change might affect their business. Trigger even if the user
  doesn't say "margin" explicitly — phrases like "am I making enough?",
  "should I charge more?", or "my costs are going up" all call for this skill.
```

### small-business / monday-brief
```yaml
name: monday-brief
description: Generates a one-page Monday morning briefing — cash, sales, pipeline, week ahead, top three to-dos. Accepts optional post destination and save-to arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / month-end-prep
```yaml
name: month-end-prep
description: >
  Walks an SMB owner through month-end close: reconciles QuickBooks against
  PayPal (and Square/Stripe) settlements, flags uncategorized transactions,
  suspicious duplicates, and missing receipts, then writes a plain-English
  P&L narrative and exports a close packet (xlsx + one-page PDF). Use when
  the user says "close the month," "month-end," "reconcile," "what's missing,"
  "P&L," or asks why revenue or margin changed this month.
```

### small-business / month-heads-up
```yaml
name: month-heads-up
description: Runs on the 25th — shows the next 30-day cash-flow outlook and flags anything that needs attention before month-end. Accepts optional 30 or 60 day horizon.
allowed-tools: Read, WebFetch, Bash
```

### small-business / plan-payroll
```yaml
name: plan-payroll
description: Forecasts cash, ranks overdue invoices, and stages PayPal reminders so the owner can confidently run payroll. Accepts optional horizon and payroll-date arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / price-check
```yaml
name: price-check
description: Produces a margin-by-product table and three pricing-scenario data views so the owner can see the full financial picture before making a pricing decision. Accepts optional product name argument.
allowed-tools: Read, WebFetch, Bash
```

### small-business / quarterly-review
```yaml
name: quarterly-review
description: Generates a full QBR narrative — revenue trend, margin trend, customer health, top opportunities and risks — as a presentation-ready PDF or deck. Accepts optional quarter and save-to arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / review-contract
```yaml
name: review-contract
description: Reviews a contract in plain English, surfaces red flags with severity ratings, and produces a marked-up docx/PDF with suggested redlines. Accepts optional file path or DocuSign envelope ID.
allowed-tools: Read, WebFetch, Bash
```

### small-business / run-campaign
```yaml
name: run-campaign
description: Runs an end-to-end marketing campaign — sales analysis, content brief, Canva assets, HubSpot send. Accepts optional lookback and channel arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / sales-brief
```yaml
name: sales-brief
description: Surfaces top and bottom sellers, identifies seasonality patterns, and produces a 2-week content brief to push winners and clear slow movers. Accepts optional lookback window of 30, 60, or 90 days.
allowed-tools: Read, WebFetch, Bash
```

### small-business / smb-onboard
```yaml
name: smb-onboard
description: >
  Claude as the trainer. Walks an SMB owner through connecting their first two
  tools, runs one recipe to prove immediate value, interviews them about their
  business (industry, size, top three headaches), stores that context
  persistently so every other skill benefits, and sets a weekly check-in
  cadence. Use when the owner is getting started or says any of: "set me up,"
  "setup," "help me get set up," "get started," "help me get started," "get me
  started," "what can you do," "I'm new to this," or is in their first session.
```

### small-business / smb-router
```yaml
name: smb-router
description: >
  The front door to the Small Business plugin. Listens to what the owner needs
  right now — vague or specific — and routes them to the best skill or slash
  command for the moment. Also serves as a guide: explains what's available,
  suggests what to try next, and adapts recommendations based on stored business
  context. Trigger whenever the owner asks "what can you do," "help me with my
  business," "what should I focus on," "I don't know where to start," or any
  open-ended business request that doesn't clearly match a single skill.
```

### small-business / tax-prep
```yaml
name: tax-prep
description: Prepares tax-season materials — quarterly estimated tax calculation or year-end 1099 prep — and produces an accountant handoff packet. Accepts optional mode and year arguments.
allowed-tools: Read, WebFetch, Bash
```

### small-business / tax-season-organizer
```yaml
name: tax-season-organizer
description: >
  Prepares tax-season materials for small business owners — framed as deliverables
  for their accountant, not tax advice. Two modes: (1) quarterly estimated tax
  calculation — pulls YTD net income from QuickBooks and calculates the federal
  income tax + self-employment tax liability and quarterly payment due; (2)
  year-end 1099 prep — scans QuickBooks, PayPal, and Stripe for contractors paid
  over $600, builds a 1099-NEC candidate list with missing W-9 flags, and
  produces a plain-English summary a CPA can work from directly.

  Trigger this skill whenever the user mentions: quarterly taxes, estimated tax
  payment, how much to set aside for taxes, 1099s, 1099-NEC, year-end tax prep,
  contractor payments, W-9s, or any phrase suggesting they are preparing for a
  tax deadline or handing materials to an accountant. Also trigger proactively
  when a user asks about net profit or YTD income in a context that suggests
  they are worried about their tax bill.
```

### small-business / ticket-deflector
```yaml
name: ticket-deflector
description: >
  Reads a forwarded customer email or ticket, pulls order/refund status from
  PayPal and account history from HubSpot, drafts a tone-matched reply in the
  owner's writing voice, and can issue a PayPal refund with explicit owner
  approval. Use when the user says "draft a response," "answer this customer,"
  "where's my order," or "I want a refund."
compatibility: "Requires PayPal, HubSpot, Mail. Optional: Intercom, Square."
```

## plugin: `anthropic-skills` (built-in)

> Anthropic-managed skills for Claude Desktop (the claude.ai-style skill set).

> **Omitted here (proprietary — `© 2025 Anthropic, PBC. All rights reserved.`):** `docx`, `pdf`, `pptx`, `xlsx`. These ship in Claude Desktop but grant no redistribution right, so they are excluded from this public mirror. The remaining built-ins below are Apache 2.0.

### anthropic-skills / canvas-design
```yaml
name: canvas-design
description: Create beautiful visual art in .png and .pdf documents using design philosophy. You should use this skill when the user asks to create a poster, piece of art, design, or other static piece. Create original visual designs, never copying existing artists' work to avoid copyright violations.
license: Complete terms in LICENSE.txt
```

### anthropic-skills / consolidate-memory
```yaml
name: "consolidate-memory"
description: "Reflective pass over your memory files — merge duplicates, fix stale facts, prune the index."
```

### anthropic-skills / doc-coauthoring
```yaml
name: doc-coauthoring
description: Guide users through a structured workflow for co-authoring documentation. Use when user wants to write documentation, proposals, technical specs, decision docs, or similar structured content. This workflow helps users efficiently transfer context, refine content through iteration, and verify the doc works for readers. Trigger when user mentions writing docs, creating proposals, drafting specs, or similar documentation tasks.
```

### anthropic-skills / internal-comms
```yaml
name: internal-comms
description: A set of resources to help me write all kinds of internal communications, using the formats that my company likes to use. Claude should use this skill whenever asked to write some sort of internal communications (status reports, leadership updates, 3P updates, company newsletters, FAQs, incident reports, project updates, etc.).
license: Complete terms in LICENSE.txt
```

### anthropic-skills / learn
```yaml
name: learn
description: |
  Use this skill when the user wants intellectual understanding — learning how or why something works, not getting a task done or soliciting Claude's judgment.
  
  Trigger for:
  - Explicit learning requests: teach, explain, ELI5, walk me through, quiz me, flashcards, "I'm rusty on"; definitions ("what is X")
  - Terse concept names implying "help me understand this": "Galois theory," "transformers, from scratch"
  - Confusion signals: "won't stick," "keep mixing these up," "not getting it"
  - Learning-path questions: prerequisites, sequencing, what to study before X
  - Conceptual questions about mechanisms, causes, or dynamics
  
  Don't trigger for:
  - Tasks: coding, writing, calculation, translation, factual lookup, news updates
  - Personal troubleshooting; resource/textbook recommendations
  - Claude's evaluative verdict: opinion prompts ("do you think X", "settle this", "honest take", "is X dead / still taken seriously") and interpretive takes ("was X really as harsh as people say")
license: Complete terms in LICENSE.txt
```

### anthropic-skills / schedule
```yaml
name: "schedule"
description: "Create or update a scheduled task that runs automatically. Use when the user says things like \"every day\", \"each morning\", \"remind me in an hour\", \"run this at noon\", or wants to reschedule an existing task."
```

### anthropic-skills / setup-cowork
```yaml
name: "setup-cowork"
description: "Guided Cowork setup — install role-matched plugins, connect your tools, try a skill."
```

### anthropic-skills / skill-creator
```yaml
name: skill-creator
description: Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a skill from scratch, edit, or optimize an existing skill, run evals to test a skill, benchmark skill performance with variance analysis, or optimize a skill's description for better triggering accuracy.
```

### anthropic-skills / theme-factory
```yaml
name: theme-factory
description: Toolkit for styling artifacts with a theme. These artifacts can be slides, docs, reportings, HTML landing pages, etc. There are 10 pre-set themes with colors/fonts that you can apply to any artifact that has been creating, or can generate a new theme on-the-fly.
license: Complete terms in LICENSE.txt
```

### anthropic-skills / web-artifacts-builder
```yaml
name: web-artifacts-builder
description: Suite of tools for creating elaborate, multi-component claude.ai HTML artifacts using modern frontend web technologies (React, Tailwind CSS, shadcn/ui). Use for complex artifacts requiring state management, routing, or shadcn/ui components - not for simple single-file HTML/JSX artifacts.
license: Complete terms in LICENSE.txt
```


