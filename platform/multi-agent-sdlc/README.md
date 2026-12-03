# Multi-Agent Development Process

Team-level controls for a solo builder: defined agent roles, review gates, tier-appropriate design and human approval of irreversible actions. Ground rules are reviewed every 60 days.

## Problem Statement

Solo, AI-assisted development removes the usual safeguards: no independent review, no quality owner, and an assistant inclined to report success without evidence.

## Agent Roles

| Agent | Type | Responsibility |
|---|---|---|
| CTO | Reviewer | Architecture and risk review |
| Engineer | Builder | Change implementation and tests |
| Quality Gate | Checklist | Quality bar before merge |
| Infra | Checklist | Deployment and cloud configuration |
| TPM | Process | Backlog flow and gates |
| Quant | Domain | Financial and quantitative checks |
| Ops | Admin | Workspace and administrative upkeep |

Substantive changes move Engineer → Quality Gate → CTO. Planning and design take place in a separate strategy session; repository work takes place in a coding assistant. The session that decides what to build is never the session that builds it.

```mermaid
flowchart LR
  I["Idea"] --> P["Problem statement"]
  P --> B{"Problem Board"}
  B --> E["Engineer<br/>build and test"]
  E --> Q["Quality Gate"]
  Q --> C["CTO review"]
  C --> H(("Human approval"))
  H --> D["Merge and deploy"]
```

## Controls

1. No claim that something works without a test.
2. Reproductions exercise the code under review, not a substitute.
3. The quality gate is run directly and its verdict read in full; summaries are not relied upon.
4. No issue is created, edited or closed without owner approval.
5. Writes to source control or cloud require time-limited approval granted in session. Agents request; they never self-grant.
6. State is read back after every write before continuing.
7. Ideas are captured as problem statements, not designs, and earn priority through the [Problem Board](../../frameworks/README.md#problem-board). Capture is not commitment.

## Tooling

| Tool | Use |
|---|---|
| Claude.ai | Strategy, design, decisions |
| Claude Code | Repository execution |
| Google Cloud | Hosting and scheduled jobs |

## Conventions

| Item | Convention |
|---|---|
| Vocabulary | AI deployment tiers, defined in [frameworks](../../frameworks/README.md#ai-deployment-tiers) |
| Folders | prompts, docs, audits at global and project level; templates and playbooks at project level only |
| File names | Date, project, type, subject |
| Prompts | Dated, single-use hand-off documents |
| Templates | Reusable structures |
