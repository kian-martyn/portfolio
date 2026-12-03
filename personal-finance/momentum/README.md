# Momentum

Forward-looking personal finance tool for people with variable income. First built as a full application prototype; now runs as a Claude artifact dashboard backed by scripted bookings. The spreadsheet behind the dashboard is being replaced by a SQLite ledger (in progress).

[Interactive demo](https://kian-martyn.github.io/portfolio/personal-finance/momentum/demo/) of the application prototype, described in the [appendix](#appendix-application-prototype). A single HTML file on invented data.

![Momentum overview](screenshots/momentum-overview.png)

## Product Thesis

Existing finance applications report where money went and stop there. Momentum treats tracking as a baseline and focuses on the next step: what to do about it. Success is measured by a change in where money goes next.

## Technology Architecture

The dashboard is a Claude artifact. Recurring work runs through two Claude [skills](../../frameworks/README.md#skill-library) that call deterministic Python scripts (L1). AI only suggests a category for an unfamiliar merchant (L2), which the user confirms. In progress: a SQLite ledger is replacing the Excel workbook as the system of record; both run in parallel until cut-over.

```mermaid
flowchart LR
  ST["Bank and card statements"] --> BU["Budget update skill"]
  RC["Receipt or expense<br/>quick capture"] --> BU
  BU --> PY["Booking scripts<br/>Python, L1"]
  PY --> LG[("SQLite ledger<br/>system of record, in progress")]
  LG -.->|"feed during parallel run"| XL["Excel workbook<br/>being retired"]
  LG --> DB["Dashboard<br/>Claude artifact"]
  LG --> CF["Cash-flow plan skill"]
  CF --> PL(("Payments made<br/>by user"))
```

| Layer | Technology |
|---|---|
| Dashboard | Claude artifact |
| Recurring work | Two Claude skills: budget update, cash-flow plan |
| Calculations | Python scripts for booking, matching, balances and checks (L1) |
| System of record | SQLite ledger (in progress); Excel workbook until cut-over |
| AI | Category suggestion for unfamiliar merchants only, confirmed by the user (L2) |

| Question | Method |
|---|---|
| Weekly spend by category | Statements and receipts booked to the ledger |
| Amounts owed and due dates | Card balances and due dates, with payment priority |
| Bills against next pay date | Dated payment and transfer plan around paydays |

## Data Architecture

```mermaid
flowchart LR
  RC["Quick capture<br/>receipt, any time"] -->|"pending"| LG[("SQLite ledger")]
  ST["Weekly statements"] -->|"booked and matched<br/>to pending captures"| LG
  OF["Offline capture<br/>dashboard inbox"] -->|"booked later"| LG
  LG -->|"export feed"| XL["Excel workbook<br/>parallel run"]
  LG --> DB["Dashboard"]
```

| Rule | Detail |
|---|---|
| Single system of record | The ledger after cut-over; until then the workbook reads a feed exported from it |
| Quick capture | Receipts recorded at once as pending, then matched to the statement line |
| Checks | Automated tests confirm ledger balances tie to expected balances; the ledger is backed up before every write |
| No AI in figures | Every balance and total is computed by script. Real balances are not published |

## Lessons Learned

| Observation | Outcome |
|---|---|
| Tracking alone delivered little value; forward-looking questions carried it | Forecast and payment planning retained in a lighter dashboard |
| User research pointed away from another budgeting clone | Non-trackers and lower effort than incumbents set as the design bar |
| Bank-data aggregators varied sharply in Canadian coverage, card support and cost | Staged sandbox and live trial, with a decision gate requiring better data than CSV import before further investment |
| A full application stack exceeded what a small set of questions required | Replaced by a Claude artifact, two skills and scripted bookings |

## Appendix: Application Prototype

The original application, built before the move to a Claude artifact. The interactive demo reproduces it on invented data.

### Demo Scope

Four capabilities from the original plan. Each is arithmetic on invented data, with a panel listing every input.

| Tab | Question | Method |
|---|---|---|
| Forecast | Cash position in 90 days | Three invoices on days 15, 45 and 75; billing slider from 40% to 120% of the six-month average; tax set aside per invoice |
| Affordability | Whether a purchase is affordable, and what to cut | Monthly surplus based on the 25th-percentile billing month rather than the average. Verdict: yes; yes with named cuts; or not yet, with a payment period that works |
| Habits | Unnoticed recurring spend | Merchant flagged when non-essential, not a subscription, and above frequency and monthly-cost thresholds (both adjustable) |
| Cards | Payment order and timing | Minimums first, then remaining funds to the highest rate, up to each balance |

![Momentum forecast](screenshots/momentum-forecast.png)

### Design Principles

Set from the product thesis and a pilot interview with a long-time budgeting-app user. The interview identified five pain points: unreliable account sync, excessive manual categorization, false budget alerts, lock-in from historical data, and tedious desktop applications.

1. **Lower effort than incumbents.** Effort, not feature parity, is the bar; non-trackers are the target user.
2. **Dashboards before AI.** Insight proven on existing data first; rule-based categorization before AI.
3. **Credit cards required.** Payment recommendations need billing cycles and due dates.
4. **Provider-agnostic ingestion.** CSV, aggregator and manual entry feed one pipeline.
5. **Real data from day one.** Built on several years of real transactions; the public demo uses invented data.
6. **Mobile first.** No envelope-budgeting clone.
7. **Single user first.** Validated with real stakes before building for others.

### Technology Architecture

```mermaid
flowchart LR
  UI["React frontend<br/>Recharts"] <--> ST["Zustand state<br/>local first"]
  ST <-->|"sync"| FB["Firebase<br/>auth, database, functions"]
  FB --> AI["Gemini<br/>receipt reading, chat"]
```

| Layer | Technology |
|---|---|
| Frontend | React |
| Backend | Firebase: authentication, database, functions |
| AI | Gemini for receipt reading and chat |
| Charts | Recharts |
| State | Zustand, local first, synced to backend |
| Data integration | CSV; aggregator with Canadian bank coverage planned |

### Data Architecture

```mermaid
flowchart LR
  CSV["CSV import"] --> P["Ingestion pipeline"]
  RS["Receipt scanning"] --> P
  ME["Manual entry"] --> P
  AG["Bank aggregator<br/>planned"] -.-> P
  P --> ST["Local-first state"]
  ST <-->|"sync"| DB[("Firebase database<br/>transactions, cards, profile")]
  ST --> IN["Rule-based insights<br/>forecast, affordability,<br/>habits, payment order"]
```

| Data | Requirement |
|---|---|
| Credit cards | Billing cycles and due dates, required for payment recommendations |
| Financial profile | Income pattern and billing history, used for forecasts |
| Insights | Calculated on request by rules; no AI in the calculation |

### Build Sequence

| Phase | Scope |
|---|---|
| 1 | Transaction foundation: import, receipt scanning, sync, sign-in, basic chat |
| 2A | Insight dashboards without AI |
| 2B | Financial profile and bank data integration, sandbox before live accounts |
| 3 | Intelligence layer: payment optimizer, habit detection, affordability, forward cash flow |
