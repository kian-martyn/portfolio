# Compass

Portfolio intelligence platform for self-directed investors covering equities, ETFs and options. Dashboard-first, with an AI copilot. Retired in favour of a Claude artifact connected to a brokerage MCP ([Current Solution](#current-solution)).

[Interactive demo](https://kian-martyn.github.io/portfolio/investing/compass/demo/). A single HTML file reproducing the final build (navigation, menus, visual design) on invented data.

![Compass home view](screenshots/compass-home.png)

## Product Thesis

Existing investing tools either present raw data or place a chat interface in front of it. Chat is poorly suited to monitoring because the user must know what to ask. Compass leads with the dashboard, which answers "is the portfolio on track?" without a prompt, and adds a copilot for "why?" and "what next?".

Design principles:

1. **Dashboard first.** The portfolio is the shell; chat is one interaction mode among several.
2. **Functional without AI.** All dashboards and analytical engines operate if the copilot is unavailable.
3. **No execution layer.** Analysis only; no brokerage connection or order placement.

## Demo Scope

All calculations run in the page with no AI and no network calls. Prices and holdings are invented.

| Area | Purpose | Functionality |
|---|---|---|
| Home | Portfolio status | Portfolio value and 1D–ALL chart, day change, return versus market, earnings and rate-decision alerts, health check against user-set limits with suggested fixes and rebalance assistant, upcoming events |
| Positions | Holdings detail | Allocation treemap by sector, asset type, currency or ticker; sortable holdings table with sparklines; expandable fundamentals and open options; edit and remove; CSV export; CAD/USD display |
| Copilot | Analysis | Prompt library across Analyze, Optimize, Compare and Explain, each tagged to its engine. Outputs include Monte Carlo fan chart, covered-call payoff with strike slider, stress tests, option Greeks and side-by-side comparisons |
| Shell | Navigation | Market ticker, Quick Ask, import portfolio, log trade, settings |

![Positions view](screenshots/compass-positions.png)
![Copilot view](screenshots/compass-copilot.png)

The demo copilot is scripted: fixed rules select the response and figures come from on-page data. In production, a language model selected which engine to call. The engines (Black-Scholes pricing, Monte Carlo simulation, scenario analysis) are deterministic code in both.

## Design Decisions

Decisions were logged with stable IDs and never edited; reversals are recorded as new superseding entries.

| ID | Decision |
|---|---|
| DD-001 | Dashboard first, not chat first |
| DD-002 | Fixed layout with opinionated defaults; no widget customization in version one |
| DD-003 | Copilot as a persistent drawer (superseded by DD-006) |
| DD-004 | Core tier delivers full value without AI |
| DD-005 | Five-tab information architecture (superseded by DD-006) |
| DD-006 | Three-area architecture: Home, Positions, Copilot, with Quick Ask available on every screen |

## Technology Architecture

```mermaid
flowchart LR
  U["Investor"] --> FE["React dashboard"]
  FE --> CP["Copilot"]
  CP --> API
  FE --> API["Python API"]
  API --> MD["Market data<br/>delayed quotes, fundamentals, options chains"]
  API --> ED["Economic data"]
  API --> ENG["Analytical engines<br/>portfolio math, Greeks, Monte Carlo, scenarios"]
  API --> DB[("Firestore<br/>portfolio, transactions, conversations")]
  API --> LLM["Language model<br/>behind a provider abstraction"]
  LLM -. "calls engines as tools" .-> ENG
```

| Layer | Technology | Rationale |
|---|---|---|
| Frontend | React, Vite, Tailwind CSS | Single-page dashboard with a shared design token set |
| Backend | Python API | Hosts all analytical engines |
| Database | Firestore | Portfolio data, transactions, conversation history |
| Language model | Provider abstraction | Swappable model backend, assessed on tool-calling stability and cost |
| Market data | Free delayed sources, paid upgrade path | Product validation before data spend |

## Data Architecture

```mermaid
flowchart LR
  MD["Market data<br/>delayed providers"] --> API["Python API<br/>cache"]
  ED["Economic data"] --> API
  PI["Portfolio import<br/>and trade log"] --> API
  API <-->|"read / write"| FS[("Firestore<br/>portfolio, transactions,<br/>conversations")]
  API --> ENG["Analytical engines<br/>Greeks, simulations, scenarios"]
  ENG --> OUT["Dashboard and copilot"]
```

| Rule | Detail |
|---|---|
| Single access path | All reads and writes pass through the Python API |
| No direct model access | The language model reaches data only by calling an engine |
| Derived data | Greeks, simulations and scenarios calculated on request, not stored |

## Build Sequence

| Phase | Scope |
|---|---|
| 1 | Data foundation: market data service, portfolio calculations, caching |
| 2 | Dashboard frontend: views, charts, research surfaces |
| 3 | Analytical engines: Monte Carlo, financial analysis, technicals, options |
| 4 | AI copilot: context-aware, with each engine exposed as a callable tool |
| 5 (planned) | Proactive monitoring, advanced quantitative tools, multi-user support |

## Current Solution

Compass was replaced by a Claude artifact connected to the brokerage through an MCP server. The artifact reads the account live, holds no copy of the data and places no orders.

| Component | Function |
|---|---|
| Market regime | Current market environment classification |
| Sizing | Position size relative to risk limits |
| Order cards | Proposed trade documented before execution |
| Pre-trade check | Two-minute risk check run as a [skill](../../frameworks/README.md#skill-library) on every proposed trade and logged to the artifact |
| Shadow ledger | Outcome had the plan been followed exactly |

```mermaid
flowchart LR
  B["Brokerage account<br/>read live via MCP"] --> R["Market regime"]
  R --> S["Sizing<br/>against risk limits"]
  S --> O["Order card<br/>trade written before execution"]
  O --> C["Pre-trade check<br/>skill"]
  C --> U(("Trade placed<br/>by user"))
  U --> L["Shadow ledger<br/>plan vs. outcome"]
  L --> R
```

Compass validated the analytics and design. The daily requirement was a live view and a decision record, which one artifact meets without a frontend, API, database or hosting to maintain. Real positions and balances are not published.

## Lessons Learned

| Observation | Outcome |
|---|---|
| A full application stack (frontend, API, database, hosting) exceeded what the problem required | Replaced by a single Claude artifact that reads the brokerage account live ([Current Solution](#current-solution)) |
| Analytical engines (option pricing, Greeks, simulation) carried most of the product's value | Engines built separately from the application, so they outlive it |
| Broader user requirements (e.g., multi-broker importer) were beyond the scope of what could reasonably be delivered and maintained | Requirements documented, then descoped |
| Retired products leave running services and credentials behind | Shutdown planned in advance, with cost saved and capability lost quantified |
| Delivery governance (traceable requirements, testing and decision logs) kept every change auditable | Scope cuts, supersessions and the retirement itself were decided on evidence, with rationale preserved |
