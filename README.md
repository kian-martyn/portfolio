# Kian Martyn: Building with AI

Disclaimer: All data presented is invented for demonstration purposes. See [Disclaimer and Reuse](#disclaimer-and-reuse).

[LinkedIn](https://www.linkedin.com/in/kian-martyn/)

## Featured Work

| Tool | Description |
|---|---|
| [Email triage agent](platform/executive-agent/README.md) | Scheduled agent classifying email across three inboxes; rules now resolve 47% of mail without a model call, up from 29%, reducing classification model costs to about $2 a month |
| [Multi-agent development process](platform/multi-agent-sdlc/README.md) | [Project and agent hierarchy](frameworks/README.md#project-and-agent-hierarchy) with seven agent roles and review gates for AI-assisted development |
| [Compass](investing/compass/README.md) ([live demo](https://kian-martyn.github.io/portfolio/investing/compass/demo/)) | Investing application built, then retired when a full application stack proved more than daily use required; replaced by a Claude artifact that reads the brokerage account live, with a pre-trade check skill |
| [Momentum](personal-finance/momentum/README.md) ([live demo](https://kian-martyn.github.io/portfolio/personal-finance/momentum/demo/)) | Variable-income cash planner. The application prototype was retired when its core questions needed no full application; it now runs as a Claude artifact dashboard, with the spreadsheet behind it being replaced by a SQLite ledger and scripted bookings (in progress) |
| [Notion MCP server](platform/notion-custom-mcp/README.md) | Custom tool server enforcing documentation rules for multiple AI agents; benchmarked and redesigned, then retired once the standard Notion connector closed the capability gap |

Live demos run in the browser on invented data; no sign-in or install required.

![Investing dashboard demo](investing/compass/screenshots/compass-home.png)

## Structure

```mermaid
flowchart LR
  D["Product discovery"] --> B["Build"]
  B --> I["Investing"]
  B --> P["Personal finance"]
  B --> O["Business operations"]
  I --> R["Platform"]
  P --> R
  O --> R
  R --> L["Lessons learned"]
  L --> D
```

## Other Work

| Project | Summary | Status |
|---|---|---|
| [Business operations](business-operations/README.md) | Bookkeeping and tax workflows for a small company | Live |
| [Frameworks](frameworks/README.md) | AI deployment tiers, Problem Board, project hierarchy, lifecycle, tool selection and skill library | Reference |
| Equity research system | Driver-based valuation models with scripted data loads; forecast backtest | In progress |
| Infrastructure platform | Shared release checks and operations view, extending the multi-agent process | In progress |

## AI Deployment Approach

Every tool is built at the lowest of four tiers that does the job, from a deterministic script (L1) to an AI-native solution (L4). AI is not used for work another tool can do. See [AI deployment tiers](frameworks/README.md#ai-deployment-tiers).

## Exclusions

Source code for full products, real portfolio data, client work and credentials. Available to discuss on request.

## Disclaimer and Reuse

The content in this repository, including documentation, interactive tools, diagrams and screenshots, is provided for demonstration purposes only. All data is invented and does not represent any real person, portfolio or company. Nothing in this repository constitutes investment, financial, tax or legal advice.

All content is the property of Kian Martyn. Copying, modification, distribution or reuse of any part of this repository, in whole or in part, is prohibited without explicit written permission from the author.

© 2026 Kian Martyn. All rights reserved.
