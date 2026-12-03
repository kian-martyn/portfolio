# Business Operations

Bookkeeping, reconciliation and tax tracking for a small company, run through AI-assisted workflows with fixed controls.

## Process

```mermaid
flowchart LR
  A["Receipts, invoices,<br/>statements"] --> B["Booking"]
  B --> C["Reconciliation<br/>bank and cards"]
  C --> D{"Checks pass?"}
  D -->|"No"| B
  D -->|"Yes"| E["Tax<br/>returns, estimates, deadlines"]
  D -->|"Yes"| F["Dashboard refresh"]
```

| Step | Activity | Tier |
|---|---|---|
| Booking | Documents filed under a naming convention and entered in the workbook | L2: rules for most entries, AI to read documents |
| Reconciliation | Workbook tied to each bank, card and savings account; built-in checks must pass | L1 |
| Tax | Sales-tax returns, corporate tax estimate, annual package and deadline list | L3: rules, with AI assembling the package |
| Dashboard | Overview refreshed from the reconciled workbook | L1 |

## Controls

1. **Fixed workbook structure.** Tabs, formulas, checks and caps are fixed; a skill keeps every edit within them.
2. **Reconciliation gate.** A failed tie-out stops the process.
3. **Single source per data item.** External systems are read live, not copied.

## Books Overview (Planned)


One-page books overview on invented figures: planned.

Skills used at each step: [skill library](../frameworks/README.md#skill-library).
