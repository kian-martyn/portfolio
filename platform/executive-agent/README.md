# Email Triage Agent

Scheduled agent that classifies and labels incoming email. Measurement of the model's decisions moved most classification to rules.

## Problem Statement

Email across several personal and business accounts required daily manual triage: sorting, labelling and identifying what needed action. Governed email agents, with defined rules over what is classified and how, were not widely available, and general-purpose assistants offered little control over treatment or data handling.

| Requirement | Approach |
|---|---|
| Work within the existing setup | Classification applied as native Gmail labels by automating existing conventions and organizing standard emails for simple tracking |
| User-defined treatment | Categories, rules and corrections owned and customized by the user |
| Minimize data sent to a model | Rules handle known patterns locally; only messages the rules can't settle go to the language model for classification, an accepted and documented trade-off. The model also summarizes terms-of-service change notices in the morning digest |
| Predictable cost and behaviour | Before rule expansion, 64.6% of messages went to the model and 74% of those calls returned "Skip"; those decisions moved to rules |

## Technology Architecture

Scheduled cloud jobs classify new email across three accounts every four hours, apply a label to each message and send a digest each morning. A separate job reads replies to its suggestions, feeding corrections back into classification.

```mermaid
flowchart LR
  M["New email"] --> R{"Known pattern?"}
  R -->|"Yes"| L["Rules label it"]
  R -->|"No"| A["Language model classifies"]
  L --> G["Label applied"]
  A --> G
  G --> F["User corrections"]
  F --> R
```

## Data Architecture

```mermaid
flowchart LR
  MB["Mail accounts"] -->|"read in place"| AG["Agent"]
  RL["Classification rules"] --> AG
  AG -->|"labels written back"| MB
  UR["User replies"] --> CH["Classification history"]
  CH -->|"new patterns"| RL
```

| Item | Detail |
|---|---|
| Email content | Read in place; not copied |
| Rules | Applied before any model call |

## Results

Measured 27 November 2026 by replaying both rule sets over 1,386 live threads (July to November 2026), plus production logs from 11 to 27 November 2026.

| Measure | Value | Basis |
|---|---|---|
| Mail resolved by rules, pre-overhaul rules | 29% | 1,386 live threads, Jul–Nov 2026 |
| Mail resolved by rules, current rules | 47% | Same threads |
| Mail resolved by rules in production | 35% | Production logs, 11–27 Nov 2026 |
| New threads handled | About 42 per day | Production logs, Nov 2026 |
| Classification model cost | About $2 per month | Classifier calls only, 11–27 Nov 2026; computed from published Vertex AI pricing, not a billed figure |

The overhaul followed an audit on 3 September 2026 of 10,429 classified threads: 74% of model calls (4,989 of 6,738) returned only "Skip". Senders whose decisions were "Skip" at least 95% of the time were moved to rules.

The model is retained for ambiguous messages. See [AI deployment tiers](../../frameworks/README.md#ai-deployment-tiers).

## Controls

1. Scheduled cloud jobs, with human review of proposed changes.
2. Changes pass build, check and review before release, using the roles in the [multi-agent process](../multi-agent-sdlc/README.md).
3. High-risk operations, such as bulk mailbox relabelling, run as a dry run by default and change labels only when explicitly told to apply.

## Lessons Learned

| Observation | Outcome |
|---|---|
| 74% of model calls returned only "Skip", a decision a sender rule makes for free | Model decisions measured before a model is assumed necessary |
| The agent learns from its own labelling history | Bulk changes treated as data-quality events, not routine edits |
| Bulk mailbox relabelling carried irreversible risk | Bulk relabelling scripts run as a dry run by default and apply only when explicitly told to |
