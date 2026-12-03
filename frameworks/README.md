# Frameworks

Shared vocabularies and methods used across all projects: AI deployment tiers, the Problem Board, the project and agent hierarchy, lifecycle, tool selection rules and the skill library.

## AI Deployment Tiers

AI is used to build or deploy tools across one of the following four tiers. Both the author and the AI agents apply them in every review.

| Tier | Approach | Typical use | Example in this repo |
|---|---|---|---|
| L1 | Deterministic script | Parsing, arithmetic, lookups, filtering, date handling | Books reconciliation checks; Compass option pricing and Monte Carlo engines |
| L2 | AI identifies high-probability matches that a purely deterministic script would not handle well | Rules cover the bulk; AI resolves near-misses | Email triage agent: rules classify known patterns, the model handles ambiguous messages |
| L3 | AI inference and analysis, combined with deterministic validation | Judgment tasks checked by code | Compass copilot: the model selects an engine, the engine computes every figure |
| L4 | AI-native solution | Where no lower tier is sufficient | None in this repo |

**Review rule.** Flag any L3 or L4 proposal where L1 or L2 would suffice. Structured data that a script can process is never passed to a language model.

**Example.** The [email triage agent](../platform/executive-agent/README.md) runs at L2. Replayed over 1,386 live threads (July to November 2026), its current rules resolve 47% of mail without a model call, up from 29% with the pre-overhaul rules.

## Problem Board

Screening board applied to every idea before build. One board and one decision log, with two lanes: a fast lane for personal tools and a scored screen for products aimed at external businesses. Developed from feedback by an experienced investor and operator.

```mermaid
flowchart TD
  I["Idea"] --> Q{"Personal tool or<br/>external product?"}
  Q -->|"Personal"| A["Lane A: Artifact scoper<br/>seven fields"]
  A --> BR["Build brief<br/>fixed template"]
  BR --> DA{"Decide"}
  DA --> A1["Build artifact"]
  DA --> A2["Write full PRD<br/>if over one week or a<br/>product codebase change"]
  DA --> A3["Park or kill"]
  Q -->|"External businesses"| B["Lane B: Product scoper<br/>six-step problem chain"]
  B --> G{"Three gates"}
  G -->|"Any fail"| S["Stop"]
  G -->|"All pass"| C["Five weighted criteria"]
  C --> V["Verdict: Go, Hold or Stop<br/>plus weakest criterion"]
```

| Lane | Scope | Steps | Outcome |
|---|---|---|---|
| A. Artifact scoper | Personal problems | Moment, problem statement, last occurrence and a build brief assembled from seven fields | Build artifact, park or kill. More than one week of work, or a change to a product's codebase, requires a full PRD |
| B. Product scoper | Products for external businesses | Full six-step problem chain, then a screen before Build can be recorded | Go, Hold or Stop, with the weakest criterion named |

| Observation | Outcome |
|---|---|
| A single, rigorous process discouraged use for small personal tools | Separate fast lane for personal tools, producing a build brief in one sitting |
| Personal tools grew into product-scale work without a specification | A tick-box for more than one week of work, or a product codebase change, routes the idea to a full PRD |

## Project and Agent Hierarchy

```mermaid
flowchart TD
  K(("Kian<br/>decisions and approvals")) --> EA["Executive Agent<br/>coordination, backlog, frameworks"]
  EA --> CPO["CPO<br/>product specs, Problem Board"]
  EA --> CTO["CTO<br/>technical strategy and review"]
  EA --> DP["Domain projects<br/>personal, isolated"]
  CPO -->|"specs"| CTO
  CTO -->|"single-scope prompts"| CC["Claude Code<br/>repository execution"]
  CC --> AG["Agent team<br/>CTO reviewer, Engineer, Quality Gate,<br/>Infra, TPM, Quant, Ops"]
  AG -->|"evidence reports"| CTO
```

| Layer | Surface | Role | Hand-off |
|---|---|---|---|
| Executive Agent | Claude.ai project | Single collection point for ideas; owns frameworks, priority rules and the issues register; coordinates CPO and CTO | Dated hand-off prompts referencing the register |
| CPO | Claude.ai project | Product specs and the Problem Board | Specs routed to the CTO for validation |
| CTO | Claude.ai project | Technical strategy, design review, validation of specs against code | Single-scope Claude Code prompts; results verified against success criteria |
| Domain projects | Claude.ai projects | Self-contained personal workflows | None |
| Agent team | Claude Code | Build, test, review and deploy under shared working agreements | Reports with evidence, graded Verified, Corroborated or Claimed |

Several personal single-purpose tools, isolated from product work.

## Lifecycle

```mermaid
flowchart LR
  A["Discover"] --> B["Decide"]
  B --> C["Build"]
  C --> D["Verify"]
  D --> E["Run"]
  E --> F["Review"]
  F --> A
```

| Stage | Method | Reference |
|---|---|---|
| Discover | Problem Board: personal tool lane and product lane | [Problem Board](#problem-board) |
| Decide | AI deployment tiers | [AI deployment tiers](#ai-deployment-tiers) |
| Build | Seven agent roles with review gates | [multi-agent process](../platform/multi-agent-sdlc/README.md) |
| Verify | Benchmarks against pre-agreed success criteria | [Notion MCP server](../platform/notion-custom-mcp/README.md) |
| Run | Scheduled jobs, operations dashboard, human approval of high-risk changes | [email agent](../platform/executive-agent/README.md), [multi-agent process](../platform/multi-agent-sdlc/README.md) |
| Review | Keep, change or retire; lessons recorded | [Compass](../investing/compass/README.md), [Momentum](../personal-finance/momentum/README.md) |

## Tool Selection

| Requirement | Tool | Example |
|---|---|---|
| One-off question | Chat | Option comparison |
| Fixed rules, no judgment | Script or spreadsheet formula (L1) | Option pricing, tax set-asides, payment ordering |
| Repeated task with rules and some judgment | Skill | Receipt booking, quarterly model update |
| Timed execution | Scheduled cloud job | Email triage agent |
| Frequently viewed information | Claude artifact | Compass and Momentum replacements |
| Multi-user or long-lived product | Full application, only after passing the Problem Board | Compass (retired) |

## Skill Library

A skill is a reusable instruction set an AI assistant loads for one task type, so the task is performed the same way each time.

| Area | Skill | Function |
|---|---|---|
| Investing | Equity research intake | Coverage initiation or thesis write-up in a fixed structure |
| Investing | Equity model update | Rolls a valuation model forward after earnings |
| Investing | Forecast retrospective | Scores past model versions and calls against reported results |
| Investing | Pre-trade check | Two-minute risk check on a proposed trade, logged |
| Personal finance | Budget update | Converts statements and receipts to workbook entries; refreshes the dashboard |
| Personal finance | Cash-flow optimizer | Schedules card payments and transfers around paydays |
| Business | Transactions | Files and books receipts and invoices |
| Business | Reconciliation | Ties the books to bank and card accounts; runs checks |
| Business | Taxes | Sales-tax returns, corporate tax estimates, deadlines |
| Business | Workbook design | Preserves workbook structure, formulas and checks during edits |
| Business | File naming | Single naming convention across all folders |
| Building | Project context | Instruction files for a coding assistant |
| Building | Prompt writing | Converts a task into a hand-off document |
| Building | Dashboard design | Design rules for data-heavy pages |
