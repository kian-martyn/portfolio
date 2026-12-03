# Notion MCP Server

Custom Model Context Protocol (MCP) server giving AI assistants rule-based read and write access to a structured Notion workspace. Redesign reduced token overhead per model request by 41%. Retired once the standard Notion connector closed the capability gap.

## Problem Statement

Multiple AI agents wrote requirements, backlog items, test logs and ideas into Notion across several product workspaces. The standard tooling enforced no structure: items could land in the wrong database or without required properties and relations, and documentation quality depended on each agent. The first server version solved this with 22 workflow-specific tools, which created a second problem: token cost.

Tool definitions are sent to the model with every model request, used or not, so the cost grew linearly with each tool added.

The server acted as a rules layer over Maia Ventures' product documentation, shared by multiple AI agents across product workspaces. At the time, the standard Notion connector offered generic page and database operations without rule-based routing across separate workspaces.

The standard connector later closed the capability gap. A structured local folder architecture also covered most of the system-of-record need, reducing the value of Notion itself. The server and the Notion workspace were retired on that basis.

## Results

The redesign cut the tool count from 22 to 15. Measured over a 31-step developer session (idea capture, backlog, requirements, linking, conflict review, test logging) run against both versions:

| Measure | Change |
|---|---|
| Tool-definition overhead per model request | −41% |
| Tokens per tool call | +4% |
| Session total | −39% |

The small per-call increase is outweighed by the lower fixed cost per model request in any session longer than about three requests.

## Lessons Learned

| Observation | Outcome |
|---|---|
| Encoding workspace rules in configuration made assistant behaviour predictable | Rules held in a file the tools read, not in the tools themselves |
| Workflow-specific tools carried a fixed token cost on every model request | Consolidated into fewer, rules-driven tools, cutting session cost by 39% |
| Benchmarks ran in isolated sandboxes, with read-back checks and success criteria agreed in advance | Results accepted only against criteria set before testing |
| A 236% cost increase in one benchmark phase was data contamination between test runs | Each version re-run in a fresh sandbox; true overhead per tool call was 4% |
| Token counts are tokenizer estimates and compare against the first version only; tool-selection accuracy was not measured | Findings stated as ratios, with no claim against the standard Notion connector |
| The standard connector caught up, and local folders covered the system-of-record need | Server and workspace retired; the rules-in-configuration pattern retained |
